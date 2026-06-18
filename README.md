# Nory Ultimate Assistant

SC automation for Mateusz Kapciak at Nory. Runs every weekday at 18:00 to process call transcripts, schedule follow-up tasks, update Notion docs, and post Slack summaries.

---

## What it does

Each evening it works through a fixed sequence:

- **Step 0** — Applies previously-approved Slack proposals (playbook updates, Linear tickets, HubSpot notes)
- **Steps 1–3** — Ingests transcripts from Granola (+ Gmail fallback), extracts and classifies Mat's action items
- **Step 4** — Enriches actions with HubSpot deal context; auto-updates SC attribution fields
- **Steps 5–7** — Deduplicates and schedules task blocks on Google Calendar
- **Step 8** — Updates the Mat × Luc Weekly Sync doc in Notion
- **Step 9** — Posts the EOD summary to Slack; queues Linear and HubSpot items for approval
- **Step 10** — Extracts demo learnings and proposes playbook updates (Slack approval required)
- **Step 11** — Updates the Performance Review doc with Work Log entries and Evidence Log signals

---

## Tools used

| Tool | Purpose |
|---|---|
| Granola | Primary transcript source |
| Gmail | Fallback transcript source (Gemini Notes) |
| Google Calendar | Reading schedule; creating task blocks |
| Slack | Summary posts; approval workflow |
| HubSpot | Deal enrichment; SC attribution; activity logging |
| Notion | 1:1 doc; demo playbook; performance review |
| Linear | Product feedback tickets (approval-gated) |

---

## Using with Cowork (team install)

1. Download the latest `nory-ultimate-assistant.plugin` from [Releases](https://github.com/iMKapciak/nory-ultimate-assistant/releases)
2. Open Cowork → drag the `.plugin` file into the app
3. Accept the install prompt
4. Set up a scheduled task pointing to the `nory-ultimate-assistant` skill at 18:00 weekdays

To get updates: download the new release `.plugin` and reinstall — Cowork will replace the existing version.

---

## Using with Claude Code (scheduled task)

The scheduled task runs via `claude` CLI + cron. To set up or update:

```bash
# Clone (first time)
git clone https://github.com/iMKapciak/nory-ultimate-assistant.git ~/nory-ultimate-assistant

# Or pull latest changes before the scheduled run
cd ~/nory-ultimate-assistant && git pull origin main
```

Add to crontab (`crontab -e`):

```cron
0 18 * * 1-5 cd ~/nory-ultimate-assistant && git pull origin main && claude --print "Run the nory-ultimate-assistant skill" --mcp-config .mcp.json
```

This pulls the latest skill definition from GitHub before every run — so updates to `main` are live at the next scheduled execution.

---

## Repo structure

```
nory-ultimate-assistant/
├── .claude-plugin/
│   └── plugin.json                    # Plugin manifest (name, version, author)
├── skills/
│   └── nory-ultimate-assistant/
│       └── SKILL.md                   # Full agent workflow definition
├── .mcp.json                          # MCP server config (Granola, Slack, HubSpot, etc.)
├── .github/
│   └── workflows/
│       └── package-plugin.yml         # Auto-packages .plugin on push to main / release
└── README.md
```

---

## Releasing a new version

1. Update `SKILL.md` with your changes
2. Bump the version in `.claude-plugin/plugin.json`
3. Push to `main` — GitHub Actions will package the `.plugin` automatically
4. Create a GitHub Release to attach the `.plugin` as a downloadable asset for the team

---

## Key references (Mat's config)

> These are embedded directly in `SKILL.md` and only need updating there.

- Slack channel: `C0B6FF1757S`
- Notion 1:1 doc: `336750f7c9ea8062aa64dc300bcd1fd6`
- Performance review doc: `37b750f7c9ea81138d19f93fd98505e2`
- Timezone: `Europe/London`
- Schedule: weekdays at 18:00
