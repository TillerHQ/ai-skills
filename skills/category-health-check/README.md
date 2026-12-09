# Category Health Check 🩺

**Status:** prototype · **Works with:** Claude, ChatGPT/Gemini (paste as instructions) · **Needs:** [Tiller MCP connector](https://community.tiller.com/t/ai-for-personal-finance-starts-with-a-spreadsheet-you-own-introducing-tillers-claude-connector/35195) · **Optional:** Google Sheets connector (reads your Context tab)

A read-only checkup of your Tiller categories over the last few years: unused and catch-all categories, misfiled payees, money in the wrong place, hidden spending, unbalanced transfers and budget drift. It also shows how your transactions get categorized (rules vs. AI) and suggests AutoCat rules to add, with sample transactions so you can spot-check every finding.

## Try It

1. Connect the Tiller connector (MCP: `https://ai-tools.tillermoney.com/mcp`).
2. Add the skill. In Claude, paste this one line and click Save on the card that appears. Check that the card shows the full instructions, not a summary:
   ```
   Install the Category Health Check skill exactly as written from https://raw.githubusercontent.com/TillerHQ/ai-skills/main/skills/category-health-check/SKILL.md
   ```
   Or upload this folder to Claude's skills, or paste [SKILL.md](SKILL.md) into a Project, custom GPT or Gem.
3. Ask: "Run a Category Health Check on my sheet." It starts with up to four quick questions about your goals, or fewer if your Context tab already answers them.

## Notes

- The Tiller MCP (alone) cannot read the AutoCat rules sheet at this time. If you'd like your AI to cross-reference your rules, reading it through a Google Drive or Sheets connector.

## Works with your Context tab

If your sheet has a **Context** tab (from the [AI Context Interview](../ai-context-interview/) skill) and the Google Sheets connector is connected, this skill reads it first. It skips questions your Context tab already answers, reviews your categories against your own goals, and leaves known one-offs out of trends. What you say in the chat still wins, and the Context tab can make the skill more careful but never less. The skill only reads the tab; it never changes it.

## Make It Yours

Edit the Settings table in SKILL.md: review window, what counts as underused or too broad.

## Remove it

Switch the skill off or delete it in Claude's skills settings (or remove the instructions from your Project, GPT or Gem). Your connectors stay connected; disconnect them separately if nothing else uses them. Nothing stays behind: this skill never changes your sheet.

## Privacy

Read-only: it recommends changes but never makes them. Your sheet stays exactly as it was.

## Use at Your Own Risk

Experimental and provided as-is. AI can make mistakes: double-check anything important against your sheet and your bank. Back up your spreadsheet before using skills that edit data. Not financial advice. See the [full disclaimer](../../README.md#use-at-your-own-risk).

## Feedback

Open an issue or post in the [Tiller Community](https://community.tiller.com/c/ai-workflows/52).
