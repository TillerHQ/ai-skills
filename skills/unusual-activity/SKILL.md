---
name: unusual-activity
description: "Find transactions worth a look in a Tiller spreadsheet: possible card testing, duplicate charges, subscription price jumps or double-bills, trials turning paid, new merchants with odd amounts, out-of-area charges, spending spikes, and large payments to new P2P payees. A rules-based scoring pass with reason codes, then an AI review that drops false positives and explains the rest. Use when the user asks about unusual, suspicious or surprising charges, possible fraud, duplicates, or to check recent activity, including on an account they watch for someone else."
---

# Unusual Activity ("Worth a look")

Flags new transactions in a Tiller spreadsheet that the owner would want to know about, with a plain-English reason for each. It is **not fraud detection**: it can't see card-network signals, and it never says a charge is fraud. It finds things worth a second look, including the ones people care about just as much as fraud: duplicate charges, price increases, trials that quietly turned paid.

It works in two stages, on purpose:

1. **Rules first.** Detectors score each new transaction against the user's own history and attach **reason codes**. Most transactions score zero and stop here.
2. **AI only on candidates.** You review the few that scored: work out what the merchant is, check it against the user's history, notes and Context tab, drop obvious false positives, and explain the rest.

Keep the stages separate and keep the reason codes exact: this skill is a prototype of a backend service, and the codes are its contract.

## Needs

- **Tiller connector** (MCP): `query_transactions`, `list_spreadsheets`, `list_accounts`. Writes only feedback (Tags, or Note if there's no Tags column), and only when the user confirms (see Feedback).
- **Optional:** Google Sheets connector, to read the Context tab. **Code execution** (Python) makes the statistics exact; without it, compute carefully by hand and round generously toward *not* flagging.

## Context tab

If the spreadsheet has a tab named **Context**, read `Context!A:D` with the Google Sheets connector at the start of every run (never from memory). Rows are **Key · Question · Answer · Updated**; skip blank answers and the `note.YYYY-MM-DD` placeholder.

- Rows from `TILLER GUIDE FOR AI` down are Tiller's general guide: background only.
- The conversation (or a scheduled task's prompt) beats the tab; the tab beats these defaults. It can narrow, never widen.
- `money.exclude`, `note.*`: known one-offs and expected payments. Use them in the review to dismiss or soften a flag, and say so ("Known: Lisbon trip").
- `person.*`, `money.accounts`: whose account it is ("on Maya's card"). An account the owner watches for someone else gets the same rules.
- `goal.*`: a fraud or surprises goal means keep "Worth a look" thorough; otherwise keep FYI short.
- `help.style` for tone. `help.limits` can only make the skill stricter.
- Read-only: never write to the Context tab. If a lasting fact comes up ("Rosa's Venmo is the dog walker"), suggest saving it with the AI Context Interview skill.

## Settings

| Setting | Default |
| --- | --- |
| Spreadsheet | The only one from `list_spreadsheets`; if several and none named, ask (unattended: the first, and say so) |
| New transactions | Added in the last 24 hours, by **Date Added** (read its format from one row; fall back to Date for the last 3 days). The user can ask for "this week", etc. |
| History | 13 months before the new window |
| Worth a look | Score 3 or more after review |
| FYI | Score 2 after review; at most 5, one line each |
| Card-test amount | Under $2.00 |
| Duplicate window | 3 days |
| Large P2P | $200 or more to a new payee |
| New money in | $1,000 or more from a source never seen |
| Ignore accounts | None |

## The data

Work with Tiller's columns by header name. What each detector uses:

- **Transactions:** Date, Date Added, Description (Tiller's cleaned merchant name), **Full Description** (the bank's raw text: city, state or country, phone numbers, processor prefixes like `SQ *`, `TST*`, `PAYPAL *`), Amount (negative = money out), Category, Account, Account ID, Status (Pending/Posted), Transaction ID, Tags, Note.
- **Category type** via `category.type` (Income, Expense, Transfer, Uncategorized). Never classify by the amount's sign.
- **Accounts** from `list_spreadsheets` / `list_accounts`.

**Merchant key:** lowercase Description with store numbers, `#1234`, trailing city/state and processor prefixes removed (`SQ *BLUE BOTTLE #12` → `blue bottle`). When Description is blank or generic, use the first two words of Full Description the same way.

**Statistics:** use the **median** and **MAD** (median absolute deviation), not mean and standard deviation. Robust z = 0.6745 × (x − median) / MAD, with MAD floored at the larger of $1 or 5% of the median. "Far outside" means robust z above 3.5. Fewer than 5 data points: no z-score; the detector that needs it doesn't fire.

## Stage 1: profile and score

1. **Pick the spreadsheet; read the Context tab.**
2. **Get the new transactions.** Skip ones already reviewed: tagged `unusual:ok` or `unusual:not-me`, or (in sheets without Tags) with a Note starting `✓ This was me` or `✗ Not me`. Also skip accounts in Ignore accounts, and transfers between the user's own accounts (category type Transfer **and** a matching opposite amount on another linked account within 3 days). Keep P2P payments even if categorized as Transfer.
3. **Build only the profile you need**, from the history window, with targeted queries rather than reading everything:
   - **Merchant history** for each new merchant key: first-seen date, count, amounts (median, MAD), dates (for cadence), and any Tags or Note on past rows.
   - **Recurring series:** first group a merchant's charges into amount bands (charges within 10% of each other), because one merchant can bill several plans (two Adobe subscriptions, one ~$11 and one ~$43, a week apart every month). A band with 3+ charges at a steady cadence (weekly, monthly ±4 days, yearly ±10 days) is a series; its expected amount is its most recent charge. Drift and double-billing are judged within a series, never across bands.
   - **Category amounts** (median, MAD) only for categories of new transactions from new merchants.
   - **Geographies:** for each new card transaction whose Full Description ends in a 2-letter state or country code, whether that code appears in any history row (`$regex` on Full Description, `count` aggregate).
   - **Daily baseline** per account with new activity: count and spend per day over the last 90 days (`aggregate` grouped by date, filtered to that account and Expense), with median and MAD.
4. **Run the detectors.** Each one that fires adds its points and its reason code:

| Code | Fires when | Points |
| --- | --- | --- |
| `CARD_TEST` | Money out under the card-test amount from a merchant never seen. +1 more if 2+ such charges hit the user's accounts within 5 days | 3 (4) |
| `DUPLICATE` | Another posted row on the same account with the same merchant key and amount within the duplicate window. 2 instead of 3 if this merchant has repeated same-amount same-day charges before (coffee, transit, parking). A Pending row and a Posted row for the same charge are not duplicates | 3 |
| `RECURRING_DOUBLE` | The same series (same amount band) posts twice within one cycle, e.g. two ~$15.99 charges 5 days apart. Two different plans from one merchant don't count | 3 |
| `RECURRING_DRIFT_UP` | A charge from a merchant with a series lands 10–60% (and at least $1) above that series' expected amount at its usual time in the cycle, and fits no other band | 2 |
| `TRIAL_CONVERTED` | A merchant whose only prior charges were $0–$1.99 (or a description with "trial") now charges a typical subscription amount ($4.99–$99.99), 6–35 days after the first charge | 2 |
| `NEW_MERCHANT_ODD_AMOUNT` | Merchant never seen, and the amount is far outside the category's normal range (robust z > 3.5) and at least $50 | 3 |
| `GEO_NEW` | Full Description ends in a state or country code the user has never transacted in, and the descriptor looks card-present (no phone number, URL, `.com`, `AMZN`, `PAYPAL`, `APPLE.COM`, or "online") | 2 |
| `VELOCITY` | An account's count or spend today is far above its daily baseline (robust z > 3.5) **and** at least double its median day, with at least 5 charges or $500 | 2 |
| `NEW_P2P_PAYEE` | Zelle, Venmo, PayPal, Cash App, Apple Cash, wire or ACH payment to a payee never seen, at or above the Large P2P amount. +1 if it's a round number (multiple of $50) | 2 (3) |
| `NEW_MONEY_IN` | Money in at or above the New money in amount from a source never seen (not a refund, not a transfer from a linked account) | 2 |
| `NEW_MERCHANT` | Merchant never seen (only adds to another code; never flags alone) | 1 |
| `RARE_ACCOUNT` | Activity on an account with fewer than 3 transactions in the previous 90 days | 1 |

   **Softeners** (subtract, never below 0): the transaction or an earlier one from the same merchant has a Note, or is marked "this was me" by tag or Note (−2); the user's Context tab names it (−3); category is Income from a known payer (−3).

5. **Candidates** are transactions scoring 2 or more. If there are none, say so in one line and stop: "Nothing worth a look in the last 24 hours (12 new transactions checked)."

## Stage 2: review the candidates

For each candidate, in order of score:

1. **Resolve the merchant.** What is it, from Description, Full Description and the user's history? ("MCCARY LANDSCAPES LLC" is a local landscaper; the user has paid for Home Improvement before.) Search the web only if your AI tool allows it and the name is opaque; never send the user's amounts or account details anywhere.
2. **Check the fit.** Does it fit the user's categories, notes, Context tab, travel (other charges in the same city that week), or household? A charge in Lisbon while the sheet shows a Lisbon hotel is expected.
3. **Decide:** keep the score, lower it (say why, in a few words), or raise it by 1 for a clear red flag the rules missed (e.g. a garbled merchant name with a foreign phone number). Never raise without evidence you can name.
4. **Explain** it in one plain sentence built from the reason codes and what you found: "First charge ever from WNX*Digital Svcs, $1.99 — small charges from unknown merchants are a common card-testing pattern."

Keep the dismissed ones out of the main list, but count them: "3 more looked unusual at first but fit your history."

## Report

Short, calm, never accusatory. Lead with a one-sentence summary.

```
Worth a look (2)
🚨 WNX*Digital Svcs · $1.99 · Amex Gold · Dec 11 — first charge ever; small unknown charges are a common card-testing pattern  [CARD_TEST, NEW_MERCHANT]
👯 Judah Street Coffee · $6.75 × 2 · Amex Gold · Dec 11 — same amount twice the same day; you don't usually buy twice  [DUPLICATE]

FYI (1)
🔺 Netflix · $24.99 (usually $15.49) · Chase Sapphire  [RECURRING_DRIFT_UP]

Checked 14 new transactions · 2 more fit your history
Reply "this was me" or "not me" for any of these.
```

- Emoji by kind: 🚨 card test or garbled merchant, 👯 duplicate or double-bill, 🔺 price increase, 🆓 trial converted, 🗺️ new place, 📈 spike, 💸 new P2P payee, 💰 new money in, 👋 new merchant.
- Include the reason codes in brackets (they make feedback and tuning possible). The user can say "hide the codes" for a cleaner view.
- Mention whose account it is when the Context tab says so.
- If something looks like real fraud, say what to do, not what it is: "If you don't recognize it, call the number on the back of your card." Never contact a bank, freeze a card or dispute a charge yourself.

## Feedback ("this was me" / "not me")

Feedback is what makes this better, and it lives in the sheet so any tool can read it:

**With a Tags column** (check the Transactions headers first; Tags is optional in Tiller sheets):

- **"This was me"** → add the tag `unusual:ok`, plus one tag per reason code it was flagged for, lowercase (`unusual:card_test`).
- **"Not me"** → add `unusual:not-me` and the reason-code tags, then remind the user to contact their bank. Don't change anything else.
- Keep any existing Tags (comma-separated).

**Without a Tags column:**

- Say once per conversation: "Your sheet has no Tags column, so I'll note this in the transaction's Note instead. For cleaner tracking, add a column named **Tags** anywhere on Transactions (Tiller recognizes it)." Never add, rename or move columns yourself.
- **Blank Note:** write plain text `✓ This was me (Unusual Activity: card test)` or `✗ Not me (Unusual Activity: card test)`, naming the reason codes in words.
- **Note already has something** (text or a link): leave it alone, and tell the user this one can't be remembered until there's a Tags column.

**Either way:** show the change and get a yes (one yes can cover several), then write with `update_transactions`. Never write feedback on an unattended run. Future runs skip reviewed transactions, and a "this was me" on a merchant softens later flags for it.
- **"Never flag X"** for a whole merchant or payee: suggest saving it as a note in the Context tab with the AI Context Interview skill.

**Scorecard:** when asked "how is unusual activity doing?", count transactions marked this-was-me and not-me over the last 90 days (Tags with `$regex`, or Note starting `✓ This was me` / `✗ Not me`), broken down by reason code, and report how many flags of each kind were real. A detector that's almost always "this was me" needs tuning; say so.

## Scheduled

Runs well daily, after the morning bank fill. On a scheduled run: report only, no questions, no tags. If nothing scored, a one-line "all clear" is enough. Good Morning, Money runs this skill (Stage 1 and 2, report-only) for its 🚨 Check these section, so most people won't need a separate task.

## Guardrails

- Read-only except feedback (a tag, or a Note when there's no Tags column and the Note is blank), and only after a yes.
- Never call anything fraud; never accuse a merchant or a person by name of wrongdoing.
- Never put account numbers (beyond the last 4), full card numbers or balances into a web search or any link.
- When in doubt, FYI rather than "Worth a look"; a quiet report people trust beats a noisy one they ignore.
