# OLOVO Support

A single-page, branded customer support site for **OLOVO Energy**, embedding an **ElevenLabs ConvAI** voice agent ("Olive") and a vanilla-JS FAQ. Pure HTML/CSS/JS — no build step, no bundlers, no backend, no `package.json`. Open `index.html` and it runs.

The visual style mirrors olovoenergy.com: pure black surfaces, white type, Raleway/Montserrat, white pill CTAs, and the live-site footer layout.

---

## Project structure

```
olovo-support/
├── index.html              # Page markup + ElevenLabs widget embed
├── styles.css              # All styling (black/white, responsive)
├── script.js               # Mobile nav toggle, smooth scroll
├── assets/                 # Local image overrides if you choose to download CDN images
├── agent/
│   ├── system_prompt.md    # ElevenLabs ConvAI system prompt for "Olive"
│   ├── greeting.md         # First-message line + alternates
│   ├── rag.md              # Knowledge base — upload as agent KB doc
│   └── intake_and_transfer.md # Intake fields + phone transfer setup notes
├── README.md
└── .gitignore
```

---

## Setup

1. **Clone the repo** (or download the folder).
2. **Open `index.html`** in any modern browser to preview locally — that's it. There is nothing to install or build.
3. **Optional: change the voice agent.** The current ElevenLabs agent ID `agent_0401kqrmr6x2fzcsdhx4frzmxwws` is already wired into `index.html`. To use a different agent, search for that string in `index.html` and replace it with your own agent ID.

---

## ElevenLabs setup

The page embeds a ConvAI agent via:

```html
<elevenlabs-convai agent-id="agent_0401kqrmr6x2fzcsdhx4frzmxwws"></elevenlabs-convai>
<script src="https://unpkg.com/@elevenlabs/convai-widget-embed" async type="text/javascript"></script>
```

To configure the agent itself in ElevenLabs:

1. Sign in at [elevenlabs.io](https://elevenlabs.io) and open **Conversational AI** → **Agents**.
2. Create or open the agent that will own this page.
3. **System prompt** — paste the contents of [`agent/system_prompt.md`](agent/system_prompt.md) into the agent's system-prompt field.
4. **First message / greeting** — paste the primary line from [`agent/greeting.md`](agent/greeting.md) into the agent's first-message field. Use one of the alternates if you want a different opener.
5. **Knowledge base** — upload [`agent/rag.md`](agent/rag.md) as a knowledge document on the agent so Olive answers from canonical OLOVO facts instead of guessing.
6. **Intake and transfer** — use [`agent/intake_and_transfer.md`](agent/intake_and_transfer.md) to configure data collection fields and phone-transfer behavior.
7. **Agent ID** — copy the agent's ID and paste it into `index.html` (replacing the current ID) if you want to swap agents.

### Intake and phone transfer

Olive is now prompt-ready to collect intake information before escalation:

- Caller name
- Company or organization
- Role/title
- Phone and email
- Project location
- Application type
- Site or power need
- Timeline
- Preferred next step

The default transfer destination is **+1 877-520-5554**, OLOVO Energy's main line.

Important: the web widget can collect intake and guide users to call OLOVO, but live phone transfer requires a telephony-enabled ElevenLabs setup, such as an ElevenLabs phone agent, SIP trunk, Twilio, Genesys, or another supported telephony/contact-center path. Use `agent/intake_and_transfer.md` as the implementation checklist.

---

## Deployment

This is a static site. Pick whichever host you like — there is **no backend, no Railway, no environment variables** required.

### GitHub Pages

1. Push the repo to GitHub.
2. **Settings → Pages → Build and deployment → Source: Deploy from a branch**.
3. Select `main` and `/ (root)`. Save.
4. Your site is live at `https://<user>.github.io/<repo>/`.

### Netlify (drag-and-drop)

1. Open [app.netlify.com/drop](https://app.netlify.com/drop).
2. Drag the project folder onto the page.
3. Netlify gives you a public URL immediately.

### Vercel

```bash
vercel --prod
```

Run from the repo root. Or connect the GitHub repo via the Vercel dashboard — framework preset **Other**, no build command, output directory `.`.

### Cloudflare Pages

Connect the repo in the Cloudflare dashboard with:

- Framework preset: **None**
- Build command: *(empty)*
- Build output directory: `.`

---

## Notes

- No backend. No Railway. No environment variables. The ElevenLabs widget loads directly from `unpkg.com` and talks to ElevenLabs over HTTPS.
- Images in the page hotlink the OLOVO Squarespace CDN. If hotlinking is blocked at deploy time, download the images into `assets/` and update the `src` attributes in `index.html`.
- Fonts (Raleway, Montserrat) load from Google Fonts at runtime.
- The site is responsive down to ~360px and includes a skip link, focus styles, ARIA roles, and `<details>`-based FAQs for accessibility.
