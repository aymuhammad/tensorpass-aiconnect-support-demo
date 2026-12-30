# Support Desk Demo — built with AI Connect

**Live demo (Netlify):** https://tensorpass-aiconnect-support-demo.netlify.app/

**Live demo (GitHub Pages):** https://aymuhammad.github.io/tensorpass-aiconnect-support-demo/

A minimal help-centre page using TensorPass AI Connect Web Components.
Visitors ask support questions in the inline chat on the page; answers run
on each visitor's own ChatGPT / Claude / Gemini / OpenRouter account via
AI Wallet. The site holds no provider API key and pays nothing per answer.

The chat uses `variant="inline"` (in a visible "Ask support" card) rather
than the popup launcher, so the free-plan "Powered by Netlify" badge in the
corner cannot block it.

## Run it
1. Get a site key: `npx @tensorpass/aiconnect site-key your-domain.example`
2. Replace the public site keys in `index.html` with your own for your domain
   (this demo has one key per host: Netlify and GitHub Pages, chosen by hostname).
3. Serve over HTTPS or localhost, e.g. `npx serve .`

## Tested (30 Dec 2026)
- Netlify: imported this repo (no build command, publish root), made the site
  public; https://tensorpass-aiconnect-support-demo.netlify.app/ loads and
  auto-redeploys on push to `main`.
- Inline chat verified live on Netlify: "Ask support" card with labelled
  textbox is visible in the page flow (not the corner). Asked "How do I reset
  my password?" without AI Wallet: answered with Forgot password steps,
  check inbox/spam, and escalation to a human agent; "1 free answer left on
  this site" afterwards. No errors.
- Earlier popup test on Netlify also answered, but the "Powered by Netlify"
  badge overlapped the popup launcher — hence the inline variant.
- GitHub Pages deployed from `main` (root); live page loads over HTTPS.
- Asked "How do I reset my password?" on GitHub Pages without AI Wallet:
  answered with password-reset steps using a free answer. No errors.
- Site keys created at plan.tensorpass.app/sites for
  `tensorpass-aiconnect-support-demo.netlify.app` and `aymuhammad.github.io`.
  Note: TensorPass Explore does not list sites on shared hosts such as
  `github.io` / `netlify.app`, but the keys work for AI Connect.

## Why
Built while applying for TensorPass Support Specialist, to test AI Connect
from a support perspective: first-run setup, visitor experience without
AI Wallet, and how clearly failures/escalation are explained.

Author: Auwal Yahaya (@aymuhammad)


## Finding: TensorPass unreachable on a Nigerian mobile network

On a Nigerian mobile network (Android Chrome), the Netlify demo loads and
the inline chat is visible, but asking a question gives "TensorPass could
not be reached. Check your internet connection, then try again." On the
same network, github.com and netlify.app open, while tensorpass.app and
aymuhammad.github.io are unreachable. The same demo answers with free
answers from another network, so the demo and site key work; the visitor
gets no guidance or fallback contact when the TensorPass service itself
cannot be reached. Filed as
https://github.com/tensorpass/aiconnect/issues/2234
