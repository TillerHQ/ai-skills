# Unusual Activity 🚨

**Status:** prototype · **Works with:** Claude (skill or scheduled task) · **Needs:** Tiller connector · **Optional:** Google Sheets connector (reads your Context tab)

Finds new transactions in your Tiller sheet that are **worth a look**, and tells you why in plain English: possible card testing, duplicate charges, a subscription that jumped in price or billed twice, a free trial that turned paid, a big first payment to a new Zelle or Venmo payee, a charge somewhere you've never been.

It's deliberately not called fraud detection. It can't see what your bank sees, and it never says a charge is fraud. But it catches the things people care about just as much, and it learns from your history, notes and feedback.

## How it works

1. **Rules first.** Each new transaction is scored against your own history by a set of detectors. Most score zero and stop there.
2. **AI on the few that scored.** The AI works out what the merchant is, checks it against your categories, notes, travel and Context tab, drops the false positives ("a local landscaper; you've paid for yard work before") and explains the rest.
3. **You close the loop.** Say "this was me" or "not me" and it tags the transaction, so it isn't flagged again and the detectors can be tuned.

Your history is summarized the robust way, with medians rather than averages, so one big purchase doesn't make everything else look normal (or abnormal).

## What it looks for

| Code | What it means |
| --- | --- |
| `CARD_TEST` | A charge under $2 from a merchant you've never used, especially several in a few days |
| `DUPLICATE` | Same merchant and amount on the same account within 3 days (unless that's normal for you, like two coffees) |
| `RECURRING_DOUBLE` | A subscription billed twice in one cycle |
| `RECURRING_DRIFT_UP` | A subscription that's usually $15.99 posts at $24.99 |
| `TRIAL_CONVERTED` | A $0–$1.99 trial that turned into a paid plan |
| `NEW_MERCHANT_ODD_AMOUNT` | A first-time merchant with an amount far outside your normal range for that category |
| `GEO_NEW` | An in-person-looking charge from a state or country you've never transacted in |
| `VELOCITY` | A day with far more charges or spending on one account than usual |
| `NEW_P2P_PAYEE` | $200+ by Zelle, Venmo, PayPal, wire or ACH to someone you've never paid (more so for round numbers) |
| `NEW_MONEY_IN` | $1,000+ arriving from a source you've never seen |
| `NEW_MERCHANT`, `RARE_ACCOUNT` | Small bumps that only matter alongside another signal |

Each code adds points. Three or more after the AI review is **Worth a look**; two is an **FYI** line.

## Feedback lives in your sheet

"This was me" adds the tag `unusual:ok` (plus the reason codes, like `unusual:card_test`) to the transaction's Tags. "Not me" adds `unusual:not-me` and reminds you to call your bank. Nothing else changes, and it asks before tagging.

Tags is an optional column. If your sheet doesn't have one, it writes "✓ This was me" or "✗ Not me" in the transaction's Note instead, but only when the Note is blank, and it suggests adding a **Tags** column for cleaner tracking. It never adds columns itself. Ask "how is unusual activity doing?" for a scorecard of which detectors are useful and which are noisy.

To stop flags for a whole merchant or payee ("Rosa's Venmo payments are the dog walker"), save it in your Context tab with [AI Context Interview](../ai-context-interview/).

## Works with

- **[Good Morning, Money](../good-morning-money/):** the daily brief's 🚨 Check these section comes entirely from this skill (it reads this skill's instructions from GitHub if it isn't installed), so you get these checks every morning without a separate task.
- **Your Context tab:** known one-offs, expected payments and whose card is whose come from there. What you say in the chat still wins, and the tab can only make it more careful.
- **Watching over someone:** if a college student's or parent's accounts are in your sheet, the same rules apply, and the report says whose account it is.

## Try it

1. Connect the Tiller connector (MCP: `https://ai-tools.tillermoney.com/mcp`), and Google Sheets if you have a Context tab.
2. Add the skill: install the **tiller-ai-skills** plugin (see the [main README](../../README.md)), or paste this one line into Claude and click Save on the card that appears:
   ```
   Install the Unusual Activity skill exactly as written from https://raw.githubusercontent.com/TillerHQ/ai-skills/main/skills/unusual-activity/SKILL.md
   ```
3. Ask "Anything unusual in my transactions?" or "Check this week for anything worth a look."

## Make it yours

Edit the Settings table and the detector table in SKILL.md: the look-back window, the card-test amount, the duplicate window, the P2P and money-in thresholds, the points.

## From skill to service

This skill is a prototype of a backend service Tiller might build, so it's written to port cleanly:

- **Per-user profile**, kept incrementally rather than rebuilt each run: merchants (first seen, median and MAD of amounts), recurring series by amount band (cadence, expected amount), geographies from Full Description, and daily count and spend per account.
- **Detectors** that score only new transactions and return **reason codes**, combined into one score. The codes above are the contract.
- **LLM only on candidates**, to resolve merchants, dismiss false positives and write the explanation.
- **Feedback** as Tags on the transaction (`unusual:ok`, `unusual:not-me`, plus reason codes), readable by any tool, giving a per-detector precision measure.

The skill rebuilds the parts of the profile it needs on each run with targeted queries; a service would keep it current as transactions arrive and expose the results through the Tiller connector.

## Remove it

Switch the skill off or delete it in Claude's skills settings (or uninstall the plugin). If you scheduled it, delete the scheduled task too. Tags it added stay on your transactions; search Tags for `unusual:` to find them.

## Privacy

Read-only except feedback (a tag, or a Note if you have no Tags column), which it writes only after you say yes. It never contacts your bank or a merchant, and never puts account numbers or amounts into a web search.

## Use at your own risk

Experimental and provided as-is. It will miss things and flag things that are fine. It is not a substitute for your bank's fraud alerts. Not financial advice. See the [full disclaimer](../../README.md#use-at-your-own-risk).

## Feedback

Tell us which flags were useful and which were noise: open an issue or post in the [Tiller Community](https://community.tiller.com/c/ai-workflows/52).
