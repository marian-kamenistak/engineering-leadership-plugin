# engineering-leadership

Your team and your org. Why is the team slow, is the org top-heavy, how do I grow a new team lead,
are we ready to start a local leadership meetup. Four skills and two open MCP servers, from the
[Engineering Leaders Community](https://www.engineeringleaders.io/). Author: Marian Kamenistak.

## Install

```
/plugin marketplace add marian-kamenistak/engineering-leadership-plugin
/plugin install engineering-leadership@marian-coach
```

## Components

- `skills/to-high-performing-team-in-6-sprints`: five delivery KPIs from your Jira CSV exports, the feedback loops behind them, a 6-sprint improvement plan and an HTML report. Needs Python 3 and pandas (`requirements.txt`)
- `skills/leadership-ratio-benchmark`: your manager-to-senior-IC split and the one structural question it should prompt
- `skills/new-team-lead-growth-program`: a 12-week program for a newly promoted team lead, with dated pages, prep for the weekly hour, reviews in weeks 4, 8 and 12, and an EM and PM duo check. Source repo with a Word version: https://github.com/marian-kamenistak/new-team-lead-growth-program
- `skills/community-launch-readiness`: five questions from the playbook used to open new cities, a verdict, the gap to close first
- `.mcp.json`: `elc-toolkit` (`https://www.engineeringleaders.io/mcp`) and
  `eng-leadership-toolkit` (`https://mcp.marian.coach/engineering-leadership-toolkit`)

Both servers are authless streamable HTTP. Installing the plugin connects them; there is no key
to paste and no account to make.

The 6-sprint skill ships with empty CSV templates in `data/templates/`. The demo data lives in
its source repo, kept out of this plugin for size:
https://github.com/marian-kamenistak/ai-skill-to-high-performing-team-in-6-sprints

## Ask Claude

"Here are our Jira exports. Why is the team slow?" · "Is my engineering org too top-heavy?" ·
"I'm promoting a developer to team lead. Build the program." ·
"Should I start a leadership meetup in my city?"

Moved: `team-lead-readiness` and `engineering-salary-calculator` now live in the `marian-coach`
plugin, in the same marketplace.

Privacy: https://www.engineeringleaders.io/privacy/ for `elc-toolkit`,
https://www.marian.coach/privacy-policy/ for `eng-leadership-toolkit`.

Full documentation: https://github.com/marian-kamenistak/engineering-leadership-plugin

MIT. The ratio benchmark and the readiness check also run in the browser, in the
[ELC Toolkit](https://www.engineeringleaders.io/toolkit/).
