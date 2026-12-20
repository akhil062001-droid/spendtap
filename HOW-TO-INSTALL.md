# SpendTap web app: install on your iPhone (free, no Mac)

You can do everything on your iPhone. It takes about 15 minutes, once.

The idea: you put the app's files on **GitHub Pages**, which is a free website. Then you add
that website to your Home Screen. **Your money data never goes to GitHub.** It stays only
on your iPhone. GitHub only holds the app's code.

---

## Step 1: Get the files ready (1 minute)
1. Save **SpendTap-Web.zip** to your iPhone (tap the file › Share › **Save to Files**).
2. Open the **Files** app and tap the zip. It opens into a folder called **SpendTap-Web**
   with 7 files: `index.html`, `manifest.json`, `sw.js`, `icon-180.png`, `icon-192.png`,
   `icon-512.png`, plus this guide.

## Step 2: Make a free GitHub account (3 minutes)
1. In Safari, go to **github.com** › **Sign up**. Use your email and choose a username,
   for example `rahul-k`.
   Your app link will be: `https://rahul-k.github.io/spendtap/`

## Step 3: Upload the app (5 minutes)
1. On github.com tap the **+** (top right) › **New repository**.
2. Repository name: **spendtap** · choose **Public** · tick **Add a README file** ›
   **Create repository**.
3. In the new repository, tap **Add file** › **Upload files** › **choose your files**.
   Open the SpendTap-Web folder, tap **Select**, select all the files › **Open**.
4. Scroll down › **Commit changes**.

## Step 4: Turn on the website (2 minutes)
1. In the repository, tap **Settings** (tap ⋯ if you don't see it) › **Pages** (left menu).
2. Under **Branch** choose **main** and **/ (root)** › **Save**.
3. Wait 1–2 minutes, then refresh. GitHub shows **"Your site is live at
   https://YOUR-NAME.github.io/spendtap/"**.

## Step 5: Put it on your Home Screen (1 minute)
1. Open that link in **Safari**.
2. Tap **Share** › **Add to Home Screen**.
3. **Important: turn OFF "Open as Web App"** if you see that switch, then tap **Add**.

> **Why turn it off?** With it off, the icon opens SpendTap in Safari. Siri, Back Tap and
> the bank SMS shortcut also open links in Safari, so everything saves into the same data.
> With it on, the Home Screen app keeps its own separate data, and your Siri and SMS entries
> would be saved somewhere you can't see.

## Step 6: Set up quick logging (5 minutes)
Open SpendTap › **More** › **Quick logging setup**. It shows the exact steps and has **Copy**
buttons for the links:
- **"Hey Siri, add expense"**: Siri asks the amount and the category, then it's saved.
- **Back Tap**: double-tap the back of your phone to open the Add screen.
- **Bank SMS**: when a "debited" SMS arrives, SpendTap saves it with the amount, shop,
  category and account. It shows an **Undo** button.
- **Nightly reminder** using the Reminders app.

Tap **🧪 Try it with a sample SMS** on that screen to see it work.

---

## Keep your data safe
- **Back up every week:** More › Backup & Restore › **Email / share backup** › choose
  **Gmail** and send it to yourself. SpendTap also reminds you on the Daily screen.
- **Don't clear Safari's "History and Website Data".** That deletes SpendTap's data too.
- **New phone?** Open your link, go to More › Backup & Restore › **Restore**, and pick the
  backup file. In Gmail: open the attachment › Share › Save to Files.

## Updating the app later
If I send you a new `index.html`: in your GitHub repository tap `index.html` › ✏️ (edit), or
use **Add file › Upload files** to replace it › **Commit**. Your data on the phone is not
touched. If the change doesn't show, open the file `sw.js` and change `spendtap-v1` to
`spendtap-v2`.

## What works
| Feature | Works? |
|---|---|
| Add / edit / delete expense, income, transfer | ✅ |
| Your own categories (emoji, colour, order, SMS words) | ✅ |
| Accounts: Cash, Bank, Card, UPI, Savings, Loan + net worth | ✅ |
| Budgets per category, with a warning at 80% and 100% | ✅ |
| Pie chart, 6-month bars, monthly report (save as PDF) | ✅ |
| Calendar view, search, filters | ✅ |
| Scan bill → reads the total (needs internet) | ✅ |
| Hey Siri / Back Tap / bank SMS (via the Shortcuts app) | ✅ |
| Backup to Gmail / Google Drive / Files, CSV for Excel, restore | ✅ |
| Works offline | ✅ (after the first visit) |
| Home Screen widget, automatic iCloud sync | ❌ (only the real App Store app can do these) |
