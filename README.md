# MoneyWise — Pocket Money & Savings Tracker

MoneyWise is a responsive, browser-based personal finance tracker for students. It helps users record pocket money received and expenses, understand spending categories, and work towards a dated savings goal.

## Live demo

After enabling GitHub Pages, add your published URL here:

**Live app:** `https://YOUR-USERNAME.github.io/YOUR-REPOSITORY/`

## Features

### F1 — Add an entry
Record the date, whether money was received or spent, category, positive amount in rupees, and an optional note. Required fields, impossible dates, future transaction dates, zero/negative amounts, and out-of-range values are rejected.

### F2 — Saved history
All saved records appear newest first. Transactions and goal settings are stored in browser `localStorage`, so they remain after refresh or reopening the same browser.

### F3 — Edit and delete
Edit or delete any transaction. Dashboard totals, category chart, savings progress, and smart alerts recalculate immediately.

### F4 — Filter or search
Filter by category and date range, and search transaction notes/categories.

### F5 — Goal and dashboard
The dashboard shows total money received, total money spent, current balance, spending by category, and progress towards a savings target with a chosen date.

### F6 — Smart alerts
- Calculates the daily amount still needed to reach the savings goal by the target date.
- Calculates the percentage of total spending used by the highest-spend category.

## Optional future improvements

Monthly budget, no-spend streak, savings milestones, CSV export, and a student-friendly money coach.

## Run locally

1. Download or clone this repository.
2. Open `index.html` in a modern browser.
3. No build step, account, server, package installation, or API key is needed.

## Publish with GitHub Pages

1. Create a **public** GitHub repository (for example, `MoneyWise`).
2. Upload `index.html`, `README.md`, and `.nojekyll` to the repository root.
3. Open the repository's **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then click **Save**.
6. Wait for GitHub Pages to finish deploying. The URL will look like:
   `https://YOUR-USERNAME.github.io/MoneyWise/`
7. Open the URL in a private/incognito browser window and test it on a phone.

If your repository has a different name, use that name in the URL.

## Data and privacy

- The app has no login, backend, analytics, or external API.
- Entries are stored in `localStorage` on the current browser and device.
- Data does not sync between devices or browsers.
- Clearing browser site data can delete locally saved records.
- The initial transactions are fictional demo data. They are not anyone's real financial details.

## Tools, libraries, and AI disclosure

List every tool actually used in your final submission. This project currently uses:

- **AI tool:** ChatGPT by OpenAI — assistance with planning, code generation, and documentation.
- **Languages:** HTML5, CSS3, vanilla JavaScript.
- **Browser feature:** Web Storage API (`localStorage`).
- **Libraries/frameworks:** None. No third-party JavaScript or CSS libraries are required.
- **App builder:** None.
- **Hosting:** GitHub Pages (when published).
- **Development tools:** Add the exact code editor and browser you personally use.

Update this section if you use any additional AI tools, app builders, libraries, editors, or services.

## Screenshots

Before submission, create a `screenshots` folder and add your own screenshots:
- `screenshots/dashboard.png`
- `screenshots/transactions.png`
- `screenshots/savings-goal.png`

Then add them to this README, for example:

```md
![MoneyWise dashboard](screenshots/dashboard.png)
```

## Final submission checklist

- [ ] Public GitHub repository
- [ ] README completed and screenshots added
- [ ] GitHub Pages URL is public and works without login
- [ ] Tested in an incognito/private window
- [ ] Tested on a small phone screen
- [ ] Add, edit, delete, filter, goal, and both smart alerts tested
- [ ] 2–3 minute explanation video recorded (maximum 3 minutes)
- [ ] Video link accessible to anyone with the link
- [ ] All tools, libraries, and AI tools accurately disclosed
- [ ] Submit the repository, live app, and video links before the official deadline
