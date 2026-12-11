---
name: ai-context-interview
description: "Interview the user and fill in the Context tab of their Tiller spreadsheet: who shares the money, what's changing, goals, and how they want AI to help. Reads their transactions first so it can suggest answers instead of asking cold questions. Use when the user asks to set up, fill in, refresh or review their Context tab or AI context, or to change one fact in it: update or finish a goal, add or update a household member, a new job or life change."
---

# AI Context Interview

Fills in the **Context** tab of a Tiller spreadsheet through a short, friendly interview, so any AI tool that reads the sheet knows who the money belongs to, what it's for, and how the user wants help. The tab is the user's, not the AI's: it should read like they wrote it.

## Needs

- **Tiller connector** (MCP): read transactions and accounts so you can suggest answers. Read-only here: this skill never changes transactions.
- **Google Sheets connector:** copy in the Context template if needed, and read and write the Context tab (the Tiller connector can't see it).
- The Sheets connector sometimes answers "service unavailable"; retry once before treating a call as failed.
- If the Sheets connector is missing, run the interview anyway and finish with the answers as Key · Answer rows the user can paste into the tab.

## Settings

| Setting | Default |
| --- | --- |
| Spreadsheet | The only one from `list_spreadsheets`; if several and none named, ask |
| Tab | Named "Context" |
| Template | Spreadsheet `1g4jXeDRXUT0nvndN2AzRqI-tHiWGvc7zFUY_Mn7lJKc`, sheet ID `13516992` (public copy of Tiller's Context template) |
| Questions per round | Up to 4 |
| Data lookback | 12 months |
| Refresh age | Answers older than 6 months get a "still true?" check |
| Updated stamp | `<AI name> · YYYY-MM-DD`, e.g. `Claude · 2026-12-04` |

## The tab's conventions

- **The header** is the first row whose column A says `Key`: **Key · Question · Answer · Updated**. Rows above it are notes for people and AI tools. Find the header and the columns by these labels, not by row number or letter.
- **Two sections.** The owner's rows run from the header down to a few blank rows. Below the blanks, the row whose column A starts with `TILLER GUIDE FOR AI` begins **Tiller's guide** (keys `tiller.*` and `ai.*`), protected with a warning. Tiller maintains it and template updates replace it. Read it as background; never edit, move or insert rows in it.
- **New rows go in the owner's section.** Insert above the blank rows that separate the two sections, and keep those blanks.
- **One fact per row.** The Key is stable: update a row by its Key; never add a second row with the same Key.
- **Repeating rows** are numbered: `person.1`, `person.2`, `goal.1`, `goal.2`. Fill the first blank one. For another, insert a row directly below the last row of that kind with the next number, and copy its Question.
- **Notes** (`note.YYYY-MM-DD`) are facts learned from the data that the user confirmed. The template ends with a placeholder row (`note.YYYY-MM-DD` · "Learned and confirmed (AI adds these)"). The **first** note replaces that placeholder in place: overwrite its Key, Question, Answer and Updated; don't add a row and don't delete one. Later notes go at the top of the notes block, newest first. If two notes share a date, add `-2`, `-3`.
- A note's **Question** is a short topic ("Property tax", "Insurance"). Its Updated stamp names who confirmed it: `Claude (Sam confirmed) · 2026-12-04`.
- **Updated** gets the stamp from Settings whenever you write a row. Leave it alone on rows you didn't change.
- **Never change** the rows above the header, the header itself, the Key or Question of template rows, Tiller's guide, or any other tab.
- **Owner rules go in `help.limits`.** If the user wants a rule of their own ("never touch my budgets"), write it there, not in Tiller's guide.
- **Write answers as plain text** with `update_spreadsheet` → `updateCells` using `stringValue`, so nothing is read as a formula or a date.

## How answers should read

- Short, first person, in the user's words: "Jordan, my partner. We share Chase checking for bills." Aim for one or two sentences.
- **Name the relationship:** wife, husband, partner, daughter, son, mom, sister. Never "kid" or "family member"; if you don't know, ask.
- **Absolute dates**, never relative: "by Dec 2027", not "next year". **Birth years, not ages**, which go stale: "Maya, our daughter, born 2005, in college." If the user gives an age, ask for the birth year.
- **Goals:** what, how much, by when, where the money is kept, and priority if goals compete: "Emergency fund: $18,000 by Dec 2027, in Ally Savings. Priority 1."
- **Leave out:** account numbers (account names are fine), balances and exact income amounts (they change, and the sheet already has them), health details, and anything the user says to keep out.

## Quick update

When the user asks to change one thing ("we hit the emergency fund," "Maya graduated," "I'm freelancing now"), skip the interview and the data pass:

1. Read the tab fresh and find the row: a person by name, a goal by what it's for, anything else by Key.
2. Show `key: old → new` and wait for a yes. Then write the Answer and stamp Updated.
3. **New person or goal:** add the next numbered row (`person.3`, `goal.4`).
4. **Finished or dropped goal:** don't delete the row. Rewrite it as "Done: emergency fund, $18,000 reached Mar 2027" or "Dropped: …", so the history stays. Delete only if the user asks.
5. **Ripple check:** if the change touches other rows, name them and offer to update them too. A new goal may change which goal wins (ask about priority); a new job may change `life.work` and `life.next`; someone moving out may change `money.accounts`.

If the user mentions a lasting change in passing while doing something else, offer to save it here. Don't write it without a yes.

## Steps

1. **Check for the Context tab** (Sheets connector, `get_spreadsheet` with `sheets.properties`). Most users will already have it from Tiller's template library.
   - **Missing:** tell the user you'll add Tiller's Context template, and on their OK:
     1. `copy_sheet_to_another_spreadsheet` from the Template spreadsheet and sheet ID (Settings) to the user's spreadsheet.
     2. Rename the copied tab, which arrives as "Copy of Context", to **Context** (`update_spreadsheet` → `updateSheetProperties` with the sheetId the copy returned, `fields: "title"`). If a tab named Context somehow exists already, stop and ask.
   - **If the copy fails,** don't build the tab by hand. Give the user three steps: open the template (link: `https://docs.google.com/spreadsheets/d/<Template spreadsheet>/edit`), right-click the **Context** tab → **Copy to → Existing spreadsheet** → pick their sheet, then rename "Copy of Context" to **Context**. Continue once they say it's there.
   - **Read the tab** and note which rows are blank and which answers are older than the refresh age.
   - **Mostly blank:** full interview (step 3).
   - **Mostly filled:** refresh mode. Ask only about blank rows and stale answers ("You wrote X in March. Still true?").
2. **Read the data first** (Tiller connector, read-only, a few queries, not a full audit):
   - Linked accounts (`list_spreadsheets`, `list_accounts`): likely joint, business or savings-only accounts.
   - Income over the lookback, grouped by payee and month: steady paychecks, irregular deposits, side income. Describe the pattern, not the amounts.
   - The largest one-off expenses: candidates for "leave out of a normal month."
   - Recurring transfers or P2P payments to the same person (Zelle, Venmo): likely rent, allowances, tuition.
   - **Check answers against the data as they come in.** If the user says "biweekly" but the sheet shows 24 paychecks a year, ask which to write. If the data undercuts a goal (e.g. Venmo spending categorized as Transfer, so it's missing from category totals), point it out once; it isn't written to the tab.

   Turn these into suggestions the user can confirm: "I see paychecks every other Friday and a deposit each quarter. Is that a bonus?" Never write a guess without a yes.
3. **Interview in three short rounds.** Up to 4 questions per round, conversational, one message per round. Every question is optional; "skip" is a fine answer. Lead with suggestions from step 2 wherever you have one.
   - **Round 1 · You:** what to call you; who shares this money (names, how they're related, birth year); how you earn; what's changing in the next year or two.
   - **Round 2 · Goals:** why you started Tiller; your goals. Help make vague goals specific ("save more" → how much, by when, where) and ask which wins if they compete. Don't push for numbers the user doesn't have; "not sure yet" is an answer.
   - **Round 3 · How AI should help:** anything special about your accounts; one-offs to leave out of normal months; tone and detail; what AI may change and what's off limits.
4. **Preview, then write, after each round.** Show the rows you'll write as `key → answer` and, in the same message, the next round's questions, so the user can approve and answer in one reply. Write after the yes (or edits) and stamp Updated. Re-read the rows to confirm. Writing per round means a stopped interview still saves progress.
   - **Never overwrite** a filled Answer without showing old → new and getting a yes.
5. **Offer notes.** From step 2, offer up to 3 facts worth saving ("The $1,850 Zelle on the 1st is rent?"). Write only the ones the user confirms, as notes.
6. **Wrap up.** One line on what was filled and what's still blank. Suggest refreshing in a few months or after a big life change. Mention that Good Morning, Money, Category Health Check, Receipt & Check Capture and Match & Reconcile read the tab automatically when the Sheets connector is connected; in any other chat, "read my Context tab first" works.

## Guardrails

- Change only the owner's section of the Context tab, and only the rows the user approved. The only other change is adding that tab from the template.
- Ask, don't assume. A blank answer is better than a wrong one.
- Don't judge goals or spending. Reflect them back plainly.
- Not financial, tax or legal advice: this skill records context; it doesn't recommend.
- Read the tab fresh at the start of every run; never rely on what you remember from an earlier one.
