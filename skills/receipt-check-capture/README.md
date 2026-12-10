# Receipt & Check Capture 🧾✏️

**Status:** prototype · **Works with:** Claude (tested) · **Needs:** Tiller, Google Sheets and Google Drive connectors

Snap a photo of a receipt and file it into your Tiller sheet. The AI reads the receipt, matches the card to your Tiller account, saves the image to Google Drive, and adds a 🧾 Receipt link to the matching transaction. If the charge hasn't posted yet, it adds a placeholder row that merges with the bank transaction once it arrives, so you don't get duplicates. Merging is done by Tiller's matcher during a fill (experimental, on for some accounts) or by the companion [Match & Reconcile](../match-reconcile/) skill.

## What it does

- **Reads the receipt:** merchant, date, total, tax, tip, card last 4 and line items. Line items go in the Drive file's description, so your sheet doesn't need new columns.
- **Asks about tips:** at restaurants, salons, rideshare and other places where people tip, it asks "Was there a tip? If so, what was the final charge?" if the tip isn't clear. Matching needs the exact charged amount, so a percentage won't do.
- **Finds the transaction first:** searches the matching account for a posted charge of exactly that amount, from 2 days before to 10 days after the receipt date. One clear match gets the link. Several possible matches: it asks. Pending charges don't count.
- **Adds a placeholder** when nothing has posted: a row placed by date among your transactions (newest-first sheets get it at the top of its day), formatted like its neighbors, which merges with the bank charge once it posts (see below).
- **Handles checks too** (see below).
- **Shows a preview** and waits for your "yes" before writing anything.

## Checks

Your bank usually reports a check as just "Check." Snap the check before you hand it over and the skill fills in what the bank leaves out:

- **Reads it:** payee, amount (and checks the written-out amount agrees), date, memo and check number. It matches your checking account by the last 4 digits of the account number.
- **Waits for it to clear:** checks can take weeks, so it adds a placeholder row that merges with the bank's row when the check clears (within 45 days), keeping your payee, category and note.
- **Names it clearly:** Description becomes `Check #1042 · Lakeside Builders`, the memo goes in Note, and the **Check Number** column (if your sheet has one) gets the digits. Many banks never send check numbers, so the Description is the marker other skills rely on. If the check already cleared, it updates that bank row instead of adding one: a generic description like "CHECK 1042" gets the payee, and a blank Note gets the memo linked to the check image.
- **Flags uncashed checks:** [Good Morning, Money](../good-morning-money/) mentions checks still pending after 30 days.
- **Saves a redacted image:** it blacks out the account number (all but the last 4 digits) and your signature, strips the photo's metadata, and shows you the redacted copy before uploading. Say no to skip it. Redaction needs an AI tool that can run code, like Claude; otherwise it records the details and skips the image.
- **Checks you receive** work the same way as deposits.

The original photo still lives in your chat and on your phone; the skill only controls what goes into Drive and your sheet.

## Connectors

| Connector | Why |
| --- | --- |
| **Tiller** (MCP: `https://ai-tools.tillermoney.com/mcp`) | Find transactions and accounts, set categories |
| **Google Sheets** | Write the 🧾 Receipt link (the Tiller connector writes plain text only, so links need Sheets) and add placeholder rows |
| **Google Drive** | Store the receipt images |

**The first run sets things up.** The skill offers to create a private "Tiller Receipts" folder in your Google Drive, and waits for your OK. Claude's Google Drive connector can only save into folders it created, so let the skill make the folder rather than making it yourself. The folder stays usable even if you remove and reinstall the skill. The first run also suggests optional columns (below) if your sheet has none of them.

Excel isn't supported.

## Merging placeholders: the Match & Reconcile helper

A placeholder is meant to become one row with the bank's transaction. Two things can do that:

- **Tiller's matcher**, during a fill. It's experimental and on for some accounts only.
- **[Match & Reconcile](../match-reconcile/)**, a companion skill you run on request ("reconcile my receipts") or daily as a scheduled task. It uses strict rules (same account, exact amount, posted, a window that's short for receipts and up to 45 days for checks) and shows you each merge before making it.

This skill works without either, but then a placeholder sits next to the posted charge as a duplicate until you merge it. If you capture receipts before they post, install Match & Reconcile too. [Good Morning, Money](../good-morning-money/) tells you when placeholders look ready to merge.

## Optional columns

The skill never adds columns, but on the first run it suggests the two most useful ones (Receipt and Source) if you have none. It uses these if your sheet has them:

| Column | What it gets |
| --- | --- |
| **Link**, **Receipt** or **Attachment** | The 🧾 Receipt link, with a short description in Note (e.g. "Latte, scone + $2 tip"). Without one of these columns, the link goes in Note by itself. |
| **Month** | Formula: the first of the month, from Date |
| **Week** | Formula: the Sunday starting the week, from Date |
| **Source** | "Receipt & Check Capture" |

Placeholder rows also fill Full Description, Date Added, Categorized By ("Receipt & Check Capture") and Categorized Date when those columns exist.

## Works with your Context tab

If your sheet has a **Context** tab (from the [AI Context Interview](../ai-context-interview/) skill) and the Google Sheets connector is connected, this skill reads it first. It uses it to say whose card a receipt is on ("on the kids' card") and to pick categories you've already explained. The card is still matched by its last 4 digits, and you still approve every write. What you say in the chat still wins, and the Context tab can make the skill more careful but never less. The skill only reads the tab; it never changes it.

## Try it

1. Connect the Tiller, Google Sheets and Google Drive connectors.
2. Add the skill. In Claude, paste this one line and click Save on the card that appears. Check that the card shows the full instructions, not a summary:
   ```
   Install the Receipt & Check Capture skill exactly as written from https://raw.githubusercontent.com/TillerHQ/ai-skills/main/skills/receipt-check-capture/SKILL.md
   ```
   Or upload this folder to Claude's skills.
3. Share a receipt or check photo and say "File this receipt" or "Record this check."

## Make it yours

Edit the Settings table in SKILL.md: Drive folder name, match windows, link label.

## Remove it

Switch the skill off or delete it in Claude's skills settings (or remove the instructions from your Project, GPT or Gem). Your connectors stay connected; disconnect them separately if nothing else uses them.

- **Your images stay** in the "Tiller Receipts" folder in Google Drive, and the 🧾 links in your sheet keep pointing to them.
- **Placeholder rows that never merged stay** in Transactions (Match & Reconcile can still merge them). Find them by a Transaction ID starting with `match:`; uncashed checks also have a Description starting with `Check #`.

## Privacy

Receipt images stay private in your own Drive and are never shared by link. Only the last 4 digits of a card or check account number are used, and check images are saved only after redaction and your OK. It never changes the amount, date or description of a bank transaction. It writes only the link, Note, and (with your OK) the category.

## Use at your own risk

Experimental and provided as-is. This skill edits your spreadsheet: back it up first (File > Make a copy). AI can misread receipts, so check the preview before saying yes. Not financial advice. See the [full disclaimer](../../README.md#use-at-your-own-risk).

## Feedback

Open an issue or post in the [Tiller Community](https://community.tiller.com/c/ai-workflows/52).
