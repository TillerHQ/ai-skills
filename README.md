# Tiller AI Skills

Skills that put AI to work on your Tiller spreadsheet, the financial record you own.

| Skill | What it does | Status |
| --- | --- | --- |
| [Good Morning, Money](skills/good-morning-money/) | A short daily brief: big charges, new payees, possible fraud, subscriptions, balances and stale connections. Optional email delivery. | Prototype |
| [Category Health Check](skills/category-health-check/) | A read-only review of your categories over 1–3 years, with recommendations you can spot-check. | Prototype |
| [AI Context Interview](skills/ai-context-interview/) | A short interview that fills in the Context tab of your sheet (household, goals, what's changing, how you want help) so any AI knows you. | Prototype |
| [Receipt & Check Capture](skills/receipt-check-capture/) | Snap a receipt or check: it's linked to the matching transaction, or added as a placeholder until it posts or clears. Check images are redacted before saving. | Prototype |
| [Unusual Activity](skills/unusual-activity/) | Flags new transactions worth a look (card testing, duplicates, subscription jumps, trials turning paid, new P2P payees, out-of-area charges) with plain-English reasons, using rules first and AI review second. Read-only. | Prototype |
| [Match & Reconcile](skills/match-reconcile/) | Merges placeholder rows (from Receipt & Check Capture or typed by hand) with the bank transactions once they post, using strict matching and a preview. Can run daily. | Prototype |

## Use a skill

Each skill lives in its own folder:

```
skills/<skill-name>/
  README.md   what it does and how to try it (for people)
  SKILL.md    the instructions the AI follows (plain English, edit freely)
  examples/   sample output (optional)
```

You'll need the Tiller connector (MCP: `https://ai-tools.tillermoney.com/mcp`) in your AI tool. Some skills need other connectors too (Receipt & Check Capture, Match & Reconcile and AI Context Interview use Google Sheets); each skill's README lists them. With the Google Sheets connector, every skill also reads your [Context tab](#the-context-tab).

- **Claude, as a plugin (all skills, updates automatically):** in Claude, open Customize > Plugins > Add marketplace, enter `TillerHQ/ai-skills`, then install **tiller-ai-skills**. Click Update on the marketplace (or turn on Sync automatically) to get new versions. If you added any of these skills one at a time before, remove those copies first so you don't have two of each.
- **Claude, one line:** paste `Install the <Skill Name> skill exactly as written from https://raw.githubusercontent.com/TillerHQ/ai-skills/main/skills/<skill-name>/SKILL.md` and click Save on the card that appears. Each skill's README has its exact line. "Exactly as written" matters: some AI tools summarize web pages, so check that the card shows the full instructions. If it looks shortened, upload the zip instead.
- **Claude, by upload:** download the skill folder as a zip and upload it in Claude's skills settings.
- **ChatGPT, Gemini and others:** copy the SKILL.md text into a Project, custom GPT or Gem as instructions.

### Remove a skill

- **Claude:** switch the skill off or delete it in Claude's skills settings. If you installed the plugin, uninstall **tiller-ai-skills** under Customize > Plugins (or switch off just the skills you don't want), and remove the marketplace if you like.
- **ChatGPT, Gemini and others:** remove the instructions from the Project, GPT or Gem.
- **Connectors stay connected.** Disconnect the Tiller, Google Sheets or Drive connector separately if nothing else uses it.
- **Some skills leave things behind** (a scheduled task, a Drive folder, your Context tab). Each skill's README has a "Remove it" section.

## The Context tab

Your sheet can hold a **Context** tab: who's in your household, your goals, one-offs, and how you want AI to help. The [AI Context Interview](skills/ai-context-interview/) skill fills it in, or you can type into it yourself.

Every skill here reads it when it's there and the Google Sheets connector is connected, so you don't have to repeat yourself:

- **What wins:** what you say in the chat beats the Context tab, which beats each skill's defaults.
- **Narrow, never wider:** the Context tab can make a skill more careful, never less. A read-only skill stays read-only.
- **Read-only:** only AI Context Interview writes to it, and only with your OK.
- **Tiller's guide:** the bottom of the tab holds Tiller's guide for AI: how a Tiller spreadsheet works and the ground rules (never delete rows, never change bank-filled columns, ask before changing anything). Tiller maintains it and updates replace it, so put your own rules in "What may AI change?" above it. AI tools without our skills or connector, even in Excel, can still read it.

No Context tab or no Sheets connector? Skills work as before.

## Feedback and edits

These are early prototypes. Tell us what works, what breaks and what you changed: open an issue, suggest an edit with a pull request, or post in the [Tiller Community](https://community.tiller.com/c/ai-workflows/52).

## Use at your own risk

These skills are experimental prototypes, shared as-is with no warranty of any kind. They give an AI assistant instructions to read, and in some cases change, your Tiller spreadsheet and other connected data.

- **AI makes mistakes.** It can misread transactions, miscalculate, misclassify, or miss things entirely. Check anything important against your spreadsheet and your bank before acting on it.
- **Back up first.** Before using any skill that can edit your data, make a copy of your spreadsheet (File > Make a copy). Google Sheets also keeps version history (File > Version history) if you need to roll back.
- **Not financial, tax or legal advice.** The output is informational only.
- **You're responsible for what you connect and run.** That includes which AI tool you use, what data you share with it, any API keys you add, and any changes the AI makes at your direction.

Tiller is not liable for data loss, errors, or decisions made based on these skills' output.

## Privacy

Skills read your sheet through the Tiller connector. Category Health Check never changes anything. Unusual Activity only reads, except for a "this was me" / "not me" tag after you confirm. Receipt & Check Capture writes links, notes and placeholder rows after you confirm a preview, and keeps receipt images private in your own Drive. Match & Reconcile copies your details onto the bank's row and deletes the placeholder, after you approve (or daily, only if you turn on auto-merge). AI Context Interview writes only to the Context tab, after you approve each round. Never put API keys or account numbers in a skill or a shared prompt.

