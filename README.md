# Qrumb

Take a bite, get an answer.

A QR code that hands a prompt to the AI assistant you choose.

Someone scans a code. A page opens with the prompt written out. They read it, tap ChatGPT, Claude, Grok,
DeepSeek, Gemini or Perplexity, and the prompt is copied to their clipboard and, where the assistant
allows it, filled into the message box. Anyone can make their own code on the same page and download it
as a PNG.

One file, `index.html`. No backend, no build step, no keys, no tracking. Everything happens in the browser.

## Use it

| Link | What opens |
|---|---|
| `index.html` | A short intro, three presets and a "Create a QR link" button |
| `?id=hardware`, `?id=business`, `?id=brand` | The selector with a built-in preset: hardware setup, business overview, personal brand bio |
| `?t=Title&p=The%20prompt` | The selector with your own title (`t`) and prompt (`p`), both URL-encoded |
| `?create=1` | The generator: type a title and prompt, get a link, a QR code on screen and a PNG download |
| `?create=1&t=...&p=...` | The generator, already filled in |

The selector never redirects on its own. The person reads the prompt first and chooses the assistant
(see [Safety](#safety)).

## Host it free

It is a single static file, so any static host works. Pick one.

**GitHub Pages**
1. Put `index.html` at the root of a repository.
2. Settings, Pages, deploy from the `main` branch, root folder.
3. Your link is `https://<you>.github.io/<repo>/`. (Pages on a private repository needs a paid GitHub
   plan. A public repository is free.)

**Cloudflare Pages**
1. Workers and Pages, Create, Pages, Connect to Git (or Upload assets and drop in `index.html`).
2. Build command: none. Output directory: `/`.
3. Your link is `https://<project>.pages.dev/`.

**Vercel**
1. Add New, Project, import the repository (or run `npx vercel` in the folder).
2. Framework preset: Other. No build command.
3. Your link is `https://<project>.vercel.app/`.

All three give you HTTPS, which the clipboard needs on phones. A page opened straight from a file will not
copy reliably and a link to it will not open on someone else's phone.

Before you print any codes, turn on your page at `maielamin.github.io/qrumb`, since that address is inside every code.

Make QR codes only after you know the final address, because the address is inside the code. A short
domain makes a smaller, easier-to-scan code. See [Domain ideas](#domain-ideas).

## Assistants and what they support

Checked on 7 December 2026. Apart from Claude Desktop's own `claude://` link, none of these is a documented
provider API. They can change without notice, so test them again every few months.

| Assistant | Link the page opens | What happens |
|---|---|---|
| ChatGPT | `https://chatgpt.com/?q=<prompt>` | Fills the message box. Signed out on the web, it can send straight away. |
| Claude | `https://claude.ai/new?q=<prompt>` | Fills the message box. You press send. |
| Grok | `https://grok.com/?q=<prompt>` | Sends straight away. |
| Perplexity | `https://www.perplexity.ai/search?q=<prompt>` | Runs the prompt straight away. |
| DeepSeek | `https://chat.deepseek.com/` | No prefill. The prompt is copied and you paste it. (A community report of a `?q=` link exists, but I could not confirm it from a source I trust, so it is not used.) |
| Gemini | `https://gemini.google.com/app` | No prefill. The prompt is copied and you paste it. |

Sources: a tested write-up of ChatGPT, Claude, Perplexity and Mistral links (Nov 2026,
https://dev.to/davidgomezdev/how-to-open-chatgpt-claude-gemini-perplexity-and-mistral-with-a-prompt-from-a-link-tested-5db),
Anthropic's help article on Claude Desktop links (`claude://claude.ai/new?q=`), and a table of Grok, Claude
and ChatGPT behaviour (https://codelife.cafe/entry/ai-prompt-url-parameter).

Prompts that are longer than about 1,800 URL-encoded characters are copied only, and the page says so. That
keeps the link short enough for phones and for scanning.

## Safety

- The full prompt is shown before anything opens. Some assistants send a prefilled message at once, so
  only open codes from people you trust. Anyone can put anything in a prompt.
- Never put a password, key or personal detail in a prompt. It ends up in the link, in browser history, in
  the assistant's history and, for a QR code, in print.
- The page writes the prompt with `textContent`, never as HTML, so a crafted link cannot run script.
- The only thing stored is which assistant you used last, in your own browser (`localStorage`).

## QR library

[qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) 2.0.4 by Kazuhiko Arase, MIT licence,
loaded from jsDelivr and pinned with a subresource integrity hash. If you change the version, regenerate the
hash:

```
curl -s https://cdn.jsdelivr.net/npm/qrcode-generator@<version>/dist/qrcode.js | openssl dgst -sha384 -binary | openssl base64 -A
```

The generator tries error-correction level M and falls back to L for long prompts. UTF-8 is switched on so
emoji and non-Latin text scan correctly. The PNG has the 4-module quiet zone the QR standard asks for.

## Remix spec

Qrumb was first called PromptQR, and the spec below keeps that working name.

Hand this to an AI coding assistant to rebuild, customise or expand the project, or use it as the brief for
others to remix:

> Build a lightweight, zero-backend web app called **PromptQR** that turns any QR code into a universal AI
> prompt router. When a user scans a QR code on their phone, the page reads URL parameters (`?t=` for title,
> `?p=` for prompt, or `?id=` for built-in presets like hardware firmware setup, business overviews, and
> personal brand bios). On tap, it automatically copies the prompt to the mobile clipboard as a fallback and
> redirects to the user's chosen AI assistant (**ChatGPT**, **Claude**, **Grok**, or **DeepSeek**) with URL
> query pre-filling where supported. Include a toggleable client-side **QR Code Generator** view
> (`?create=1`) that lets anyone enter a custom title and prompt, encodes them into a shareable URL, renders
> a scannable QR code on screen, and lets them download the QR code as a PNG. Keep the entire app in a
> single self-contained HTML file with responsive mobile-first dark UI so anyone can host it for free on
> GitHub Pages, Cloudflare Pages, or Vercel.

Optional next steps from the original notes:

- A short-URL backend (for example a free Cloudflare Worker with KV) so long hardware prompts stay tiny
  inside the QR code. Not built here: this version has no backend on purpose.
- Branding the UI around a domain you choose.

## Domain ideas

Every extra character in the domain adds modules to the QR code, so short domains give cleaner codes,
especially on hardware stickers and business cards.

- Short and functional: `askqr.ai`, `askqr.io`, `scanai.link`, `scan2ai.com`, `qr2ai.com`, `tapai.link`,
  `ctx.ai`, `handoff.ai`
- Brandable (written for the old working name PromptQR; check a Qrumb domain before you buy): `promptqr.com`, `promptqr.io`, `linkprompt.ai`, `airoute.me`, `pickai.io`
  (the original list also had `openprompt.qr`, but `.qr` is not a real top-level domain)
- Free and instant: deploy `index.html` to Cloudflare Pages (`yourname.pages.dev`) or Vercel
  (`yourname.vercel.app`). HTTPS is automatic.

Availability and prices change. Check a registrar before you print anything.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole app |
| `README.md` | This file |

## Licence

No licence chosen yet. Add one before the repository is shared publicly. (The QR library it loads is MIT.)
