---
name: match-reconcile
description: "Find placeholder rows in a Tiller spreadsheet (Transaction ID starting with match:, e.g. from Receipt & Check Capture) whose bank transaction has posted, and merge each pair into one row so there are no duplicates. Careful, gated matching with a preview; can run daily as a scheduled task. Use when the user asks to reconcile receipts or checks, merge placeholders, clean up duplicates from captured receipts, or set up daily reconciling."
---

# Match & Reconcile

Merges **placeholder rows** with the bank transactions they stand for. A placeholder is any Transactions row whose Transaction ID starts with `match:`. Receipt & Check Capture adds them for charges and checks that haven't posted yet, and anyone can type one by hand. When the bank's row arrives, there are two rows for one purchase; this skill finds the pair and keeps one.

Tiller's own matcher does this during a fill for some accounts. This skill covers everyone else, and also catches pairs the fill missed. If Tiller already merged a pair, the placeholder no longer has a `match:` ID and this skill never sees it.

**A wrong merge loses a real transaction's details**, so this skill would rather miss a match than make a bad one. Every rule below that says "skip" or "ask" is on purpose.

## Needs

- **Tiller connector** (MCP): `query_transactions`, `update_transactions` (text cells), `delete_transactions` (removes the placeholder).
- **Google Sheets connector:** read cells as entered (`get_spreadsheet` with `userEnteredValue` and `hyperlink`) and copy formula cells such as a 🧾 `=HYPERLINK(...)` (`update_formulas`). Without it, run in **report-only** mode and say why.

## Context tab

If the spreadsheet has a tab named **Context**, read `Context!A:D` with the Google Sheets connector at the start of every run (never from memory). Rows are **Key · Question · Answer · Updated**; skip blank answers and the `note.YYYY-MM-DD` placeholder row.

- Rows from `TILLER GUIDE FOR AI` down are Tiller's general guide: background only. This skill's rules are more specific and win.
- What the user says in this conversation (or a scheduled task's prompt) beats the tab; the tab beats these defaults. **It can narrow, never widen.**
- `help.limits`: if it says not to edit or delete without approval (or anything similar), **auto-merge is off**, even in a scheduled task that asks for it. Say so in the report.
- `person.*`, `money.accounts`: whose account a row is on, for the preview only.
- No tab or no Sheets connector: skip silently. Read-only: never write to the Context tab.

## Settings

| Setting | Default |
| --- | --- |
| Spreadsheet | The only one from `list_spreadsheets`; if several and none named, ask (unattended: report and stop) |
| Receipt window | Bank date from 2 days before to 10 days after the placeholder's date |
| Check window | Bank date from 1 day before to 45 days after the date written on the check |
| Close date (receipts) | Bank date 0–5 days after the receipt date |
| Uncashed check age | 30 days (report it) |
| Stale receipt age | 10 days with no match (report it) |
| Mode | Interactive: preview, then approve. Scheduled tasks: report-only unless auto-merge is turned on (see Scheduled) |
| Auto-merge cap | 10 merges per run; more Sure matches than that means something is off, so merge none and report |

## Kind: receipt or check

A placeholder is a **check** if its Description starts with `Check #`, `Check ·` or `Deposit · Check`, or its Check Number cell has digits. Everything else is a **receipt** (card charges, cash-back, anything typed by hand).

Checks get a long window because people cash them late; a check past 45 days is left for the user to reconcile by hand. Receipts post within days, so their window is short and date closeness counts.

## Hard gates

A bank row is a **candidate** for a placeholder only if **all** of these hold. No scoring makes up for a failed gate.

1. **It's a bank row:** Transaction ID doesn't start with `match:` or `manual:`.
2. **Posted, not pending:** Status isn't Pending (banks replace pending rows when they post, and pending restaurant charges leave out the tip).
3. **Same account:** same Account ID. If the placeholder has no Account ID, the same Account # (last 4) **and** Account name. Neither: the placeholder can't be matched; report it.
4. **Exact amount:** same sign, equal to the cent.
5. **Inside the window** for its kind (Settings), with both dates read as real dates (see Steps).
6. **Check numbers don't conflict:** if both rows have a Check Number and they differ, it's not a candidate. A missing number on either side is fine.
7. **Not already claimed:** the bank row has no receipt link of its own (link column empty, Note not a `=HYPERLINK`).

A bank row whose **Note** already differs from the placeholder's still passes the gates, but it's a **conflict**: the pair can only be Maybe.

**Category never conflicts.** The placeholder was made on purpose by a person (or the capture skill on their behalf), so its Category wins. The bank row's Category was usually set later by AutoCat or by someone categorizing without knowing a placeholder was waiting, often long before this skill runs. When both are set and differ, the merge overwrites the bank row's Category with the placeholder's, and the preview and report show it (`Shopping → Restaurants`). If the placeholder's Category is blank, the bank row keeps its own.

## Tiers

After the gates, sort each placeholder:

- **Sure:** exactly one candidate, **and** that bank row is a candidate for no other placeholder (unique both ways), **and**:
  - **Receipt:** the bank date is within the close date, or the bank description shares a clear word with the placeholder's merchant (ignore case, punctuation, store numbers and words like "SQ *", "TST*", "POS").
  - **Check:** the Check Numbers match, or the bank row looks like a check (description contains "check", "chk", "draft" or the check's number; for a check received, "deposit").
  - And there's no Note conflict (the bank row's Note is blank or the same as the placeholder's). A differing Category doesn't block Sure.
- **Maybe:** passes the gates but isn't Sure: several candidates, a bank row two placeholders both want, a weak signal (receipt posted 6–10 days later with an unrelated name; check with a non-check description), or a Note conflict. Ask about each one; never auto-merge.
- **Waiting:** no candidate yet, still inside its window. Say nothing unless asked, except a check older than the uncashed check age.
- **Stale:** no candidate and past its window (receipts after the stale age, checks after 45 days). Report it with any **near misses**: posted rows on the same account in the window whose amount is within 25% (a tip that changed, a split charge, a currency conversion). Near misses are hints for the user, never merged.

## Steps

1. **Pick the spreadsheet; read the Context tab.**
2. **Find placeholders:** `query_transactions` with `transactionId` `$regex: "^match:"`. None: say "Nothing to reconcile" and stop.
3. **Read dates safely.** The connector returns dates as the sheet displays them. Learn the format from one row; if a date can't be read unambiguously (e.g. `3/4` with no year, or a locale you can't tell), that placeholder goes to Maybe.
4. **Find candidates** per placeholder: `query_transactions` on its account, exact amount, dated from the earliest to the latest day of its window. Apply the gates, then the tiers, across all placeholders together (so two $6.75 coffees can't both claim one bank row).
5. **Preview** (format below) and wait for approval. Sure pairs can be approved as a batch; Maybe pairs one at a time, with the choices side by side.
6. **Merge** each approved pair (Merge).
7. **Report** in one short block: merged, waiting on the user, stale, and the undo details for each merge.

## Merge

**Keep the bank row; move the user's details onto it; then delete the placeholder.** The bank row keeps its Transaction ID, Date, Amount and every Tiller-filled column, so future fills still recognize it. If anything fails halfway, the worst case is a leftover duplicate, never a lost transaction.

1. **Re-read both rows** right before writing (Sheets `get_spreadsheet` on each row, found by Transaction ID with `userEnteredValue` and `hyperlink`). If either changed since the preview, or the bank row now has a Note or link it didn't have at preview, stop that pair and ask. A bank-row Category that changed since the preview is fine to overwrite only if the preview showed the overwrite; otherwise stop and ask.
2. **Copy from the placeholder onto the bank row**, only for columns the sheet has, only where the placeholder has a value:
   - **Description** (the user's or the capture skill's name for it). Full Description keeps the bank's original.
   - **Category** (it replaces the bank row's, even if that one is set), and if the sheet has them, Categorized By (`Match & Reconcile`), Categorized Date (now, as a date value via `update_formulas`) and **Categorization Notes**: `From placeholder (<the placeholder's Categorized By, or "manual" if blank>)`. Always overwrite Categorization Notes when the Category is written, even with a blank placeholder note, so a stale AutoCat note (e.g. `Stage 3: LLM`) never sits next to a category it didn't pick. If the placeholder's Category is blank, leave Category, Categorized By, Categorized Date and Categorization Notes as the bank row has them.
   - **Note**, **Tags**, and the **link column** (Link, Receipt or Attachment). Copy formulas exactly as entered with `update_formulas`; copy plain text with `update_transactions`.
   - **Check Number**, only if the bank's is blank.
   - Never copy Date, Amount, Transaction ID, Account fields, Institution, Status, Source, Date Added or Full Description.
3. **Verify** the bank row: re-read it and confirm each copied value (and that `hyperlink` came back as the link, not text). If anything is off, stop and report; don't delete.
4. **Delete the placeholder** with `delete_transactions` using its `match:` Transaction ID (unique, so nothing else can be hit). Re-query to confirm it's gone. If the delete fails, report that one duplicate remains and where.
5. **Keep undo details** for the report: the placeholder's Transaction ID, Date, Amount, Description, Category and Note, the bank row it merged into, and the bank row's Category, Categorized By and Categorization Notes before the merge if they were overwritten. Google Sheets' version history (File > Version history) can also restore it.

## Preview

```
Ready to merge (Sure)
🧾 Blue Door Café · Nov 20 · -$14.63 · Atmos Visa
   → posted Nov 21 "BLUE DOOR CAFE SEATTLE" -$14.63 · keeps your description, 🧾 link · Category Shopping → Eating Out
✏️ Check #1042 · Lakeside Builders · Dec 7 · -$1,097.00 · Joint Checking
   → cleared Dec 19 "CHECK 1042" -$1,097.00 · keeps payee, Home Improvement, memo link

Needs your call (Maybe)
🧾 Judah Street Coffee · Dec 3 · -$6.75 — two placeholders, one posted row (Dec 4). Which one?

Stale
🧾 Fog City Taqueria · Nov 18 · -$48.20 — nothing at that amount. Near miss: Nov 19 "FOG CITY TAQ" -$55.43 (tip?)
✏️ Check #1038 · Sam Rivera · Oct 20 · -$250 — uncashed 51 days, past the 45-day window
```

## Scheduled

This skill works well as a **daily scheduled task**, run after the bank fill. When the user asks to set one up:

1. **Explain the two modes and recommend report-only:**
   - **Report-only (recommended):** finds pairs and lists them; nothing changes until the user says so in a chat.
   - **Auto-merge Sure matches:** merges only Sure pairs, up to the cap; Maybe and Stale are always just reported.
2. **Before turning on auto-merge, warn plainly**, then wait for a clear yes:
   > Auto-merge deletes rows. If it pairs a placeholder with the wrong bank transaction, that transaction takes on the wrong description, category and note, and the placeholder is deleted. The rules are strict and a report lists every merge with what it replaced, but mistakes are possible. Make a copy of your spreadsheet first, and read the daily report.
3. Auto-merge stays off if the Context tab's `help.limits` asks for approval before edits or deletes, or the user hesitates.
4. **Create the scheduled task** with the scheduling tool your AI app has (in Claude, a scheduled task), daily at a time after the user's accounts usually update. Prompt, standalone:
   > Run the Match & Reconcile skill on spreadsheet "<name>" in **report-only** mode (or: **auto-merge Sure matches** — I accepted the risks). Send me the report; if there's nothing to reconcile, say so in one line.
5. Tell the user how to stop it: delete the scheduled task. Removing the skill doesn't stop it.

A scheduled run never asks questions; anything that would need an answer goes in the report.

## Guardrails

- Never merge across accounts, amounts, or a conflicting check number. Never match a pending row.
- Never change a bank row's Date, Amount, Transaction ID or Tiller-filled columns.
- Never delete anything except a `match:` placeholder whose details were just copied and verified. Never touch `manual:` rows.
- Delete only after approval, or in auto-merge mode for Sure pairs the user opted into.
- When unsure, ask (or, unattended, report). A missed match costs one duplicate row; a wrong merge costs a transaction's history.
- Account numbers beyond the last 4 never appear in reports.
