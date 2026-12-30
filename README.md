# Support Desk Demo — built with AI Connect

**Live demo (Netlify):** https://tensorpass-aiconnect-support-demo.netlify.app/

**Live demo (GitHub Pages):** https://aymuhammad.github.io/tensorpass-aiconnect-support-demo/

A minimal help-centre page using TensorPass AI Connect Web Components.
Visitors ask support questions in the popup chat; answers run on each
visitor's own ChatGPT / Claude / Gemini / OpenRouter account via AI Wallet.
The site holds no provider API key and pays nothing per answer.

## Run it
1. Get a site key: `npx @tensorpass/aiconnect site-key your-domain.example`
2. Replace the public site keys in `index.html` with your own for your domain
   (this demo has one key per host: Netlify and GitHub Pages, chosen by hostname).
3. Serve over HTTPS or localhost, e.g. `npx serve .`

## Tested (30 Dec 2026)
- Netlify: imported this repo (no build command, publish root), made the site
  public; https://tensorpass-aiconnect-support-demo.netlify.app/ loads and
  auto-redeploys on push to `main`.
- Asked "How do I reach a human agent?" on the Netlify site without AI Wallet:
  answered "Tell me what you need help with, and I'll let you know if a human
  agent is needed." with "2 free answers left on this site". No errors.
  Note: the free-plan "Powered by Netlify" badge overlaps the chat launcher
  corner; the launcher is still reachable by keyboard (Tab, then Enter).
- GitHub Pages deployed from `main` (root); live page loads over HTTPS.
- AI Connect popup chat button appears; dialog is labelled "Ask AI" with a
  labelled "Ask a question" textbox.
- Asked "How do I reset my password?" on GitHub Pages without AI Wallet:
  the chat showed "Thinking…", then answered with password-reset steps and
  escalation to a human agent, using a free answer. No errors.
- Site keys created at plan.tensorpass.app/sites for
  `tensorpass-aiconnect-support-demo.netlify.app` and `aymuhammad.github.io`.
  Note: TensorPass Explore does not list sites on shared hosts such as
  `github.io` / `netlify.app`, but the keys work for AI Connect.

## Why
Built while applying for TensorPass Support Specialist, to test AI Connect
from a support perspective: first-run setup, visitor experience without
AI Wallet, and how clearly failures/escalation are explained.

Author: Auwal Yahaya (@aymuhammad)
