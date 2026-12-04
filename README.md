# Scryvorn

AI-powered scam-message and suspicious-link forensics scanner, built with Kiro for Kiroween 2026 (Costume Contest).

**Live app:** https://scryvon.netlify.app

Paste a suspicious WhatsApp or Telegram message, job offer, payment request, or link. Scryvorn runs rule-based checks first, then an AI interpretation, and shows a 0–100 risk score, a severity tier, itemized evidence, and next steps. Every finding quotes the text or address part that triggered it, and rule-based evidence is shown separately from AI interpretation.

> Scryvorn is advisory guidance, not financial, legal, or law-enforcement advice. A low score never means a message is safe; always verify independently.

## Features

- **Rule-based checks (`lib/checks/`)**: scam-trigger phrases in 11 categories, link structure (raw IP hosts, text hidden before "@", punycode, `.com` placed before the real domain, digits standing in for letters, sensitive words in the address, many hyphens, unusual ports), URL shorteners, and elevated-attention TLDs. Links are parsed, never opened.
- **AI interpretation (`lib/ai/`)**: runs after the rule-based checks, with a 30-second timeout, strict JSON validation, and a full rule-based result if the AI is unavailable.
- **Risk score and tiers**: 0–39 "Low risk — still verify independently", 40–69 "Caution — verify before acting", 70–100 "TRAP DETECTED".
- **Evidence Report**: formatted in the app, with Copy, Download PDF, and Download .txt.
- **Saved Investigations**: completed scans are saved only in your browser (localStorage, up to 25), with a visible disclosure, open, delete, and clear all.
- **Three synthetic samples**: Fake Remote Job DM, Phishing Payment Link, Legitimate Bank Alert.
- **Haunted forensic-laboratory interface**: decorations are hidden from screen readers, ignore the mouse, never cover controls, and respect reduced motion.

## Run it locally

Requirements: Node.js 24 (pinned in `.nvmrc`) and npm.

```bash
git clone https://github.com/sitet975-ship-it/Scryvorn.git
cd Scryvorn
npm install
cp .env.example .env.local   # then fill in your own AI values
npm run dev                  # http://localhost:3000
```

The app works without an AI key: the rule-based checks, score, report, and saved investigations still run, and the AI section shows that it is unavailable.

### Environment variables

| Variable | Purpose |
| --- | --- |
| `AI_API_KEY` | API key for an OpenAI-compatible chat-completions provider |
| `AI_API_BASE_URL` | Provider base URL (HTTPS) |
| `AI_MODEL` | Model name |

`.env.example` contains placeholders only. Never commit real keys.

## Test and build

```bash
npm run test:run        # Vitest unit, component, integration, and compliance tests
npx tsc --noEmit        # type check
npm run build           # production build
```

## Deploy (Netlify)

Scryvorn uses Netlify's built-in Next.js support. The scan API route runs on the standard Node.js runtime, not the Edge Runtime.

- Set `AI_API_KEY`, `AI_API_BASE_URL`, and `AI_MODEL` as Netlify environment variables available to functions. Do not put them in `netlify.toml`. Redeploy after changing them.
- Netlify synchronous functions have a 60-second limit; the AI request times out after 30 seconds.

## How Kiro was used

The `.kiro/` folder is part of the project:

- `.kiro/steering/` — `product.md` (scope, "No Evidence, No Verdict" definition of done, trust and safety rules, UI direction) and `tech.md` (stack, folder rules, report and compliance rules), both always included.
- `.kiro/specs/scryvorn/` — requirements, design, and the task list used to build the app.
- `.kiro/hooks/` — `secret-guard.json` blocks file writes that contain real-looking API keys; `evidence-rules-on-save.json` reminds the agent to run the rule tests and keep the evidence wording rules whenever a check, scoring, or rule-data file is saved.

## License

MIT — see [LICENSE](LICENSE).
