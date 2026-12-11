# AI Context Interview 🧭

**Status:** prototype · **Works with:** Claude (tested) · **Needs:** Tiller and Google Sheets connectors

Every AI chat about your money starts from zero: who's Jordan, what are you saving for, is that Zelle rent? This skill interviews you once and saves the answers in a **Context** tab in your own Tiller spreadsheet, where you can see them, edit them, and point any AI tool at them.

## What it does

- **Reads your data first.** It looks at your accounts and transactions before asking anything, so it can say "I see a paycheck every other Friday and a deposit each quarter. Is that a bonus?" instead of asking cold questions.
- **Asks about 10 questions in three short rounds:** you and your household, your goals, and how you want AI to help. Skip anything you like.
- **Turns fuzzy goals into specific ones:** "save more" becomes how much, by when, and where.
- **Shows each round before writing it** and never overwrites an answer without asking.
- **Refreshes later:** run it again and it only asks about blank answers and ones that may be out of date.
- **Quick updates anytime:** "We hit our emergency fund," "Maya graduated," "I'm freelancing now." It finds the right row, shows the change, and offers to update related rows (like goal priorities). Finished goals are marked done, not deleted.

## Connectors

| Connector | Why |
| --- | --- |
| **Tiller** (MCP: `https://ai-tools.tillermoney.com/mcp`) | Read your transactions and accounts to suggest answers (read-only) |
| **Google Sheets** | Read and write the Context tab, which the Tiller connector can't see yet |

No Sheets connector? The skill still runs the interview and gives you rows to paste into the tab.

## The Context tab

One row per fact, four columns: **Key · Question · Answer · Updated**. Add it from Tiller's template library, copy it yourself from the [Context template](https://docs.google.com/spreadsheets/d/1g4jXeDRXUT0nvndN2AzRqI-tHiWGvc7zFUY_Mn7lJKc/edit) (right-click the **Context** tab → Copy to → Existing spreadsheet, then rename "Copy of Context" to **Context**), or let the skill copy it in for you.

- **Key** (e.g. `goal.1`, `person.2`) lets the skill update one answer without duplicating it. You can ignore it.
- **One row per person and per goal**, so your household and goals can grow.
- **Notes** at the bottom hold facts the AI learned from your data and you confirmed, like "the $1,850 Zelle on the 1st is rent."
- **Updated** shows who changed a row and when.
- **Tiller's guide for AI** sits at the bottom: how a Tiller spreadsheet works and the ground rules. Tiller maintains it, and the skill never changes it. Your own rules go in "What may AI change?"

## Try it

1. Connect the Tiller and Google Sheets connectors.
2. Add the skill. In Claude, paste this one line and click Save on the card that appears. Check that the card shows the full instructions, not a summary:
   ```
   Install the AI Context Interview skill exactly as written from https://raw.githubusercontent.com/TillerHQ/ai-skills/main/skills/ai-context-interview/SKILL.md
   ```
   Or upload this folder to Claude's skills.
3. Ask: "Set up my AI Context."

Afterward, [Good Morning, Money](../good-morning-money/), [Category Health Check](../category-health-check/) and [Receipt & Check Capture](../receipt-check-capture/) read your Context tab automatically when the Google Sheets connector is connected. In any other chat, start with "read my Context tab first."

## Remove it

Switch the skill off or delete it in Claude's skills settings (or remove the instructions from your Project, GPT or Gem). Your connectors stay connected; disconnect them separately if nothing else uses them.

- **Your Context tab stays.** It's your data, and other skills and AI tools can still read it. Delete the tab yourself if you don't want it.

## Privacy

It writes only to the Context tab, and only what you approve. It never saves account numbers, balances or exact income, and you can leave anything out. The answers live in your spreadsheet, not in an AI company's memory, so they go wherever your sheet goes. Keep that in mind if you share the sheet.

## Use at your own risk

Experimental and provided as-is. AI can make mistakes: review each round before you approve it. Not financial advice. See the [full disclaimer](../../README.md#use-at-your-own-risk).

## Feedback

Open an issue or post in the [Tiller Community](https://community.tiller.com/c/ai-workflows/52).
