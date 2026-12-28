# Mining Data API

Structured facts from the public filings of listed mining companies, inside
Claude: drill results with every hole and interval, financial statements with
cash, expenses, runway, options and warrants, financings with status, gross
proceeds, tranches and closings, and technical reports with study economics
and every printed resource and reserve estimate. Claude cites the record each
fact comes from and says whether it has been reviewed against its filing.

## What you can ask

- Show me ABRA.TO's latest drill results with holes, intervals and grades.
- What does ABRA.TO's latest financial statement show: cash, expenses, runway, options and warrants?
- Build a briefing on ABRA.TO: drilling, cash and runway, options and warrants.
- How much cash does ABRA.TO have, and what has it raised since its last statement?
- What does ABRA.TO's latest technical report say: NPV, IRR, capex and the resource estimates?
- Which drill results came out this week, and what was the best intercept in each?
- How much of my Mining Data API quota have I used this month?

## What the plugin contains

- A remote MCP server at `https://api.miningdataapi.com/mcp`. Every tool is
  read-only.
- The `mining-data` skill, which teaches Claude the dataset's filters, what a
  result says about your plan, and how to cite records.
- Two commands for Claude Code: `/miningdataapi:company-brief <ticker>` and
  `/miningdataapi:screen-drills <commodity> [days]`.

It contains no hooks, agents, scripts or credentials.

## Sign in

You sign in with your Mining Data API account in the browser, through OAuth.
No API key is needed. In Claude Code, run `/mcp`, choose `miningdataapi` and
sign in; `claude mcp logout miningdataapi` forgets the token.

Every plan can connect and reads every company. The plan decides how many
records Claude can fetch and whether a record carries the link to its filing.
On the free plan the records are given once and a list shows its first rows
with a count of the rest. When something needs a different plan, the result
says so.

## What it sends and keeps

The plugin runs nothing on your machine. Claude sends the server only the tool
requests it composes: search filters, record ids and tickers. Your
conversations, prompts and files are not sent.

The server does not store the requests themselves. It keeps a usage record of
each call: the account, the tool, the time and the rows returned, for limits,
billing and misuse detection. Where a plan has a monthly company limit, it
also notes which companies your organization opens each month. The
[privacy policy](https://miningdataapi.com/privacy) describes what is kept and
for how long.

## Troubleshooting

- **The tools are missing, or the server answers 401.** In Claude Code, run
  `/mcp`, choose `miningdataapi` and sign in again.
- **`dataset_not_in_plan`.** Your account does not include that dataset.
  Datasets in early access open on request through support@miningdataapi.com.
- **A count instead of rows (`beyond.unreviewed`).** Financings before the
  served date and technical reports outside the served set are counted, not
  returned, on every plan.
- **`plan_required`.** The request needs a different plan, and the error names
  it.
- **`budget_exhausted`, `company_cap_reached` or `daily_records_cap`.** A limit
  of your plan is reached. Ask how much of your quota you have used to see what
  is left and when it resets. The free plan's records are given once and do
  not reset.
- **`free_plan_full_today`.** The free plan opens for a limited number of new
  organizations a day. Nothing was used; it opens at 00:00 UTC.
- **To revoke access**, use the AI plugins section of the Mining Data API
  portal, or remove the plugin.

## Support

- [Support](https://miningdataapi.com/support): support@miningdataapi.com, for
  help and for security reports. Please do not post exploitable details
  publicly.
- [Privacy policy](https://miningdataapi.com/privacy)
- [Terms of service](https://miningdataapi.com/terms)

## License

MIT for the files in this plugin. The Mining Data API service and its data are
governed by the [terms of service](https://miningdataapi.com/terms).
