# Good Morning, Money ☀️

**Status:** prototype · **Works with:** Claude (skill or scheduled task), ChatGPT/Gemini (paste as instructions) · **Needs:** Tiller connector · **Optional:** Google Sheets connector (reads your Context tab)

Similar to Tiller's "Hello Money", "Good Morning, Money" 😉 is an AI-driven version that you can fully customize. 

This skill creates a short daily brief from your Tiller spreadsheet: a plain-English summary first, then big charges, new payees, things worth a look (from the [Unusual Activity](../unusual-activity/) skill: possible card testing, duplicates, price jumps and more), subscriptions, upcoming bills, receipts and checks waiting to match (placeholders from [Receipt & Check Capture](../receipt-check-capture/) that look ready to merge, uncashed checks, receipts that never matched; [Match & Reconcile](../match-reconcile/) does the merging), balances and bank connections that need attention.

Tell Claude if/how you'd like the content delivered. 

## Works with your Context tab

If your sheet has a **Context** tab (from the [AI Context Interview](../ai-context-interview/) skill) and the Google Sheets connector is connected, this skill reads it first. Your brief uses your tone, names who's who ("Jordan's paycheck landed"), and stops flagging payments and one-offs you've already explained. What you say in the chat still wins, and the Context tab can make the skill more careful but never less. The skill only reads the tab; it never changes it.

## Try It

1. Connect the Tiller connector (MCP: `https://ai-tools.tillermoney.com/mcp`).
2. Add the skill. In Claude, paste this one line and click Save on the card that appears. Check that the card shows the full instructions, not a summary:
   ```
   Install the Good Morning, Money skill exactly as written from https://raw.githubusercontent.com/TillerHQ/ai-skills/main/skills/good-morning-money/SKILL.md
   ```
   Or upload this folder to Claude's skills, or paste [SKILL.md](SKILL.md) into a Project, custom GPT or Gem.
3. Ask: "Give me my Good Morning, Money brief."

### Optional:  Automated Delivery 

Make this skill a daily scheduled task for delivery by push notification, email or Slack.

I have found Claude's internal email delivery is unreliable so I am using a [Resend](https://resend.com) free/personal account myself. Resend allows up to 100 emails/day on free accounts. Alternatively, you could try the Gmail connector.

## Make It Yours

Edit the Settings table at the top of SKILL.md: large-charge threshold, which balances to show, accounts to ignore, tone ("plain" drops the emoji).

## Remove it

Switch the skill off or delete it in Claude's skills settings (or remove the instructions from your Project, GPT or Gem). Your connectors stay connected; disconnect them separately if nothing else uses them.

- **Delete its scheduled task too.** Removing the skill doesn't stop a daily brief you scheduled; delete it under Scheduled tasks.
- **If you set up email,** revoke the API key in your Resend account.

## Privacy

Read-only: it never edits your transactions. Keep API keys and account numbers out of the skill and out of anything you share.

## Feedback

What worked, what broke, what you changed: open an issue or post in the [Tiller Community](https://community.tiller.com/c/ai-workflows/52).
