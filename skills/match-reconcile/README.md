# Match & Reconcile 🔗

**Status:** prototype · **Works with:** Claude (skill or scheduled task) · **Needs:** Tiller and Google Sheets connectors

Merges placeholder rows with the bank transactions they stand for, so a captured receipt or check and its posted charge end up as one row instead of two.

A **placeholder** is any row on your Transactions sheet whose Transaction ID starts with `match:`. [Receipt & Check Capture](../receipt-check-capture/) adds them when you snap a receipt or check before it posts, and you can type one yourself for anything you want to record early. Tiller's own matcher merges these during a fill for some accounts (it's experimental); this skill does it for everyone, on demand or once a day.

## Works with Receipt & Check Capture

The two skills are designed as a pair but each works alone:

- **Receipt & Check Capture** records the purchase now: the image, the payee, the memo, the category. If the bank row is already there, it annotates it directly and no placeholder is needed.
- **Match & Reconcile** cleans up later: once the charge posts or the check clears, it moves your details onto the bank's row and removes the placeholder.

Without this skill, placeholders still merge wherever Tiller's matcher is on; otherwise they sit next to the bank row as a duplicate until you merge them by hand.

## How it works

1. Finds every `match:` row in your sheet.
2. Looks for the bank transaction each one stands for, using strict rules (below).
3. Shows you a preview: **Sure** pairs, **Maybe** pairs that need your call, and **Stale** placeholders that never matched (with near misses, like a charge that's a little higher because the tip changed).
4. After you approve, copies your description, category, note, receipt link, tags and check number onto the **bank's row**, checks they landed, then deletes the placeholder. Your category wins: if AutoCat or someone else already categorized the bank row differently, the merge replaces it with yours and the preview shows the change.

The bank's row is the one kept: its date, amount, Transaction ID and other Tiller columns stay as Tiller filled them, so future fills still recognize it. If anything fails partway, you're left with a duplicate, never a lost transaction. Every merge is listed in the report with the placeholder's original values, so you can undo it by hand, or roll back with File > Version history.

## Tuning

Matching is deliberately strict: a missed match costs one duplicate row, but a wrong merge overwrites a real transaction. A bank row must pass **every** gate:

| Gate | Rule |
| --- | --- |
| Account | Same account (Account ID, or last 4 and account name) |
| Amount | Exactly equal, to the cent |
| Posted | Pending rows never match; banks replace them when they post, and pending restaurant charges leave out the tip |
| Date window | **Receipts:** 2 days before to 10 days after the receipt date. **Checks:** 1 day before to 45 days after the date written on the check |
| Check number | If both rows have one and they differ, no match. A missing number is fine; many banks never send one |
| Not taken | The bank row doesn't already have its own receipt link |

Then it must be **unique both ways**: one bank row for the placeholder, and no other placeholder wanting that bank row (two $6.75 coffees and one posted $6.75 charge is a question for you, not a guess).

**Receipts vs. checks.** Receipts usually post within days, so a Sure receipt match also needs the bank date within 5 days or a merchant name that clearly matches. Checks can sit for weeks, so the date barely counts; instead a Sure check match needs a matching check number or a bank description that looks like a check ("CHECK 1042"). Checks cashed more than 45 days later are left for you to reconcile by hand.

Anything that passes the gates but isn't clear-cut (several candidates, a note on the bank row that differs from yours, a weak name match) is a **Maybe**, and the skill asks.

## Run it daily

It works well as a daily scheduled task. Ask "Set up Match & Reconcile to run every morning" and it will help you create one, in one of two modes:

- **Report-only (recommended):** a daily list of what's ready to merge; nothing changes until you say so.
- **Auto-merge Sure matches:** merges only Sure pairs (at most 10 a day) and reports everything else.

> ⚠️ **Auto-merge deletes rows without asking.** If it pairs a placeholder with the wrong transaction, that transaction gets the wrong description, category and note, and the placeholder is gone. The rules are strict and each merge is reported with what it replaced, but mistakes are possible. Make a copy of your spreadsheet first and read the daily report. If your Context tab says to ask before edits or deletes, auto-merge stays off.

[Good Morning, Money](../good-morning-money/) also mentions placeholders that look ready to merge, uncashed checks and stale receipts, so you'll know when to run this skill even without its own scheduled task.

## Connectors

| Connector | Why |
| --- | --- |
| **Tiller** (MCP: `https://ai-tools.tillermoney.com/mcp`) | Find placeholders and bank rows, copy text fields, delete the placeholder |
| **Google Sheets** | Copy 🧾 receipt links and other formulas exactly, and re-read rows right before changing them. Without it, the skill only reports |

## Try it

1. Connect the Tiller and Google Sheets connectors.
2. Add the skill. In Claude, paste this one line and click Save on the card that appears. Check that the card shows the full instructions, not a summary:
   ```
   Install the Match & Reconcile skill exactly as written from https://raw.githubusercontent.com/TillerHQ/ai-skills/main/skills/match-reconcile/SKILL.md
   ```
   Or upload this folder to Claude's skills.
3. Say "Reconcile my receipts and checks."

## Make it yours

Edit the Settings table in SKILL.md: the receipt and check windows, the close-date rule, the stale and uncashed ages, and the auto-merge cap. Loosening the gates makes wrong merges more likely.

## Remove it

Switch the skill off or delete it in Claude's skills settings. Your connectors stay connected; disconnect them separately if nothing else uses them.

- **Delete its scheduled task too.** Removing the skill doesn't stop a daily run you scheduled; delete it under Scheduled tasks.
- **Unmerged placeholders stay** in Transactions, with a Transaction ID starting with `match:`.

## Privacy

It reads your Transactions sheet and changes only the bank rows it merges into (description, category, note, link, tags, check number) and the placeholders it removes. Only the last 4 digits of an account number appear in reports.

## Use at your own risk

Experimental and provided as-is. This skill edits and deletes rows in your spreadsheet: back it up first (File > Make a copy) and read the preview before saying yes. Not financial advice. See the [full disclaimer](../../README.md#use-at-your-own-risk).

## Feedback

Open an issue or post in the [Tiller Community](https://community.tiller.com/c/ai-workflows/52).
