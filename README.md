# The Whole Plan — A Lottery Windfall Blueprint

An interactive, single-page tool. Enter a jackpot's **cash option** and the entire
plan rebuilds around it: taxes, a one-time setup spend, an invested "engine," and the
annual income that engine throws off forever. Three controls (state tax, how much to
spend up front, and your annual draw rate) let anyone tailor it to their own situation.

It's a single static `index.html` — no build step, no dependencies, no framework.
Just open the file or drop it on any static host.

## Live demo

Once deployed (see below), it lives at `https://<your-username>.github.io/<repo-name>/`.

---

## Deploy to GitHub Pages

### Option A — Deploy from a branch (simplest, recommended)

No build, no Actions. Good for a single static file.

1. Create a new **public** repository on GitHub (e.g. `lottery-plan`).
2. Add `index.html` to the root of the repo and commit:
   ```bash
   git init
   git add index.html
   git commit -m "Add the plan"
   git branch -M main
   git remote add origin https://github.com/<your-username>/lottery-plan.git
   git push -u origin main
   ```
3. In the repo: **Settings → Pages**.
4. Under **Build and deployment → Source**, choose **Deploy from a branch**.
5. Set **Branch** to `main` and folder to `/ (root)`, then **Save**.
6. Wait ~1 minute. Your site is live at
   `https://<your-username>.github.io/lottery-plan/`.

### Option B — GitHub Actions (if you prefer automated deploys)

This repo includes `.github/workflows/deploy.yml`. To use it:

1. Push the repo with the `index.html` and the `.github/` folder included.
2. In the repo: **Settings → Pages → Build and deployment → Source → GitHub Actions**.
3. Every push to `main` will redeploy automatically. You can also trigger it manually
   from the **Actions** tab.

---

## Custom domain (optional)

In **Settings → Pages → Custom domain**, add your domain and create the matching DNS
records your registrar shows you. GitHub will provision HTTPS automatically.

## Editing

Everything lives in `index.html`:
- The `DAY` array — the one-time, day-one categories.
- The `ANN` array — the recurring annual categories.
- The `ALLOC` array — the engine's investment allocation.
- The constants near the top (`FED`, `WITHHOLD`, `REF_ENGINE`, `LIFE_RATE`) control the
  tax and scaling assumptions.

Category dollar amounts are derived as proportions, so they scale automatically with
whatever cash option is entered.

## A note

This is an illustrative planning sandbox, not financial, legal, or tax advice. Real
numbers depend on your state, filing status, and the advisors you'd actually hire.
