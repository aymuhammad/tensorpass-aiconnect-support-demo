# Support Desk Demo — built with AI Connect

**Live demo:** https://aymuhammad.github.io/tensorpass-aiconnect-support-demo/

A minimal help-centre page using TensorPass AI Connect Web Components.
Visitors ask support questions in the popup chat; answers run on each
visitor's own ChatGPT / Claude / Gemini / OpenRouter account via AI Wallet.
The site holds no provider API key and pays nothing per answer.

## Run it
1. Get a site key: `npx @tensorpass/aiconnect site-key your-domain.example`
2. Replace the public site key in `index.html` with your own for your domain
   (this demo's key is for `aymuhammad.github.io`).
3. Serve over HTTPS or localhost, e.g. `npx serve .`

## Tested (30 Dec 2026)
- GitHub Pages deployed from `main` (root); live page loads over HTTPS.
- AI Connect popup chat button appears; dialog is labelled "Ask AI" with a
  labelled "Ask a question" textbox.
- Asked "How do I reset my password?" as a visitor without AI Wallet:
  the chat showed "Thinking…", then answered with password-reset steps and
  escalation to a human agent, using a free answer
  ("2 free answers left on this site" afterwards). No errors.
- Site key created at plan.tensorpass.app/sites for `aymuhammad.github.io`.
  Note: TensorPass Explore does not list sites on `github.io` (shared host),
  but the key works for AI Connect on this domain.

## Why
Built while applying for TensorPass Support Specialist, to test AI Connect
from a support perspective: first-run setup, visitor experience without
AI Wallet, and how clearly failures/escalation are explained.

Author: Auwal Yahaya (@aymuhammad)
