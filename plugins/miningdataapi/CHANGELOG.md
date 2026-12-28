# Changelog

## 1.5.0

- Every plan reads every company: a search across companies returns rows on every account, with every field. The skill no longer describes headlines, screens, the sample month or a monthly number of companies.
- Free plan: the records are given once, and a list is served as its first rows with the number that match (`beyond.rows`). Claude says how many rows exist and does not ask for another page; when the records are used (`budget_exhausted` with `refills: false`) it says so and stops calling data tools.
- The link to the filing (`source_url`) is on accounts that include it. Where `locked` names it, Claude cites the record id and says which plan carries the link.
- New error `free_plan_full_today`: a new free organization that has to wait until 00:00 UTC; nothing was used.

## 1.4.0

- Four datasets: the skill, the commands and the listing describe financings and technical reports beside drill results and financial statements, on every plan.
- Review status: drill results, financings and technical reports say per record whether a reading against the source document has confirmed or corrected it. The skill tells Claude to state it and never to call a `not_reviewed` record verified.
- Free plan: a question that names a company is answered with current data for five different companies a month; a question across companies is answered from the sample month, and Claude says which.
- `get_cash_position`: the company briefing reads the latest balance with its date and the financings announced since.
- `lookup_company` takes a ticker, a name or an ISIN and may return candidates; Claude asks rather than picks.

## 1.3.7

- The Claude Directory refused 1.3.6: organizations Anthropic has not verified may not pre-approve tools beyond Read, Grep, Glob and LS, or ship files other than Markdown, text, JSON, YAML and PNG, JPEG, GIF, WebP or ICO images. The skill and both commands no longer carry `allowed-tools`, so Claude Code asks before a Mining Data API tool's first use.
- The ChatGPT package's SVG icons moved out of the plugin folder to `openai/assets/`. The build script still packages them as `assets/`, so the ZIP carries the same icons; only the skill's frontmatter line and the version differ.

## 1.3.6

- The plugin README is the Claude Directory listing description: what you can ask, what the plugin contains, sign-in, what it sends and keeps, troubleshooting and support. The ChatGPT submission notes and the file layout moved to the repository README.
- `supportUrl` is https://miningdataapi.com/support, the support channel the Directory Policy asks for. The directory does not accept a mailto link there.

## 1.3.5

- Directory links name only pages that exist for what the field says: the homepage is miningdataapi.com, and `supportUrl` and `documentationUrl` are removed until there is a support page and plugin documentation.

## 1.3.4

- The Claude Directory listing reads its name and links from the Claude Code manifest: it now sets `displayName` (Mining Data API), `supportUrl`, `documentationUrl`, `termsOfServiceUrl` and `repository`, and the description names Claude rather than Claude Code, since the directory lists it in every Claude app.

## 1.3.3

- The Claude Code manifest declares `privacyPolicyUrl` (https://miningdataapi.com/privacy), which the Claude Directory requires of plugins that connect to a remote MCP server.

## 1.3.2

- The free sample serves records without `source_url` (the API names it in `locked`); the skill and `company-brief` cite the plain record id there and say that source links start at the next plan.

## 1.3.1

- The skill and `company-brief` no longer name financings, projects or technical reports: the server announces only the datasets on sale, and other datasets open on request.
- The OpenAI listing no longer names plans or pricing (review finding: no pricing or subscription offers in the description). The commerce note, the release notes and the screening test case describe behaviour without naming a plan.

## 1.3.0

- The listing, the skill and both commands describe what is sold at launch: drill
  results and financial statements. Financings, projects and technical reports
  are in early access on request; their tools answer `dataset_not_in_plan`.
- Plan-aware screening: `screen-drills` reads `beyond` before going on. Below
  Business the commodity filter is a screen (count only), so the command screens
  the headline flow by hand and says so; on the free plan it moves the window
  into the April 2026 sample.
- The skill names the error codes the server actually raises
  (`dataset_not_in_plan`, `plan_required`, `budget_exhausted`,
  `company_cap_reached`, `daily_records_cap`); `subscription_required` never was one.
- Citations link to `miningdataapi.com/source/...` pages, and the texts no longer
  name OreStocks. The OpenAI package carries the same scope, new default prompts
  and review test cases (the reviewer account should be on Business).
- The marketplace is now `miningdataapi`, so the plugin installs as `miningdataapi@miningdataapi`. If you added the old `orestocks` marketplace, remove it and add it again.
- The Claude Code listing names the datasets on sale and says every plan can connect.

## 1.2.3

- `screen-drills` sorts by release date and ranks on the reported intercepts: the API no longer serves a drill score.

## 1.2.2

- Citations link to the source: every record now carries `source_url`, the
  orestocks.com page of the filing or press release it was extracted from.
  The skill and both commands ask for the column and write record ids as
  links to it, so a reader can open the document (filings ask for a free
  orestocks.com sign-in) instead of trusting the summary.

## 1.2.1

- Listing text no longer mentions subscriptions or paid plans (OpenAI
  review finding); it leads with what the plugin does. `tools_triggered`
  in the review block is a string, as the Codex overlay requires.

## 1.2.0

- ChatGPT directory submission package: the portable manifest is now
  `miningdataapi` (shown as "Mining Data API"), declares OAuth with dynamic
  client registration in `mcp.json`, ships listing icons under `assets/`
  and carries the review block OpenAI imports (five positive and three
  negative test cases, release notes). `scripts/build-openai-package.sh`
  builds the ZIP to upload.
- Renamed from `miningdata` to `miningdataapi` everywhere: plugin id, MCP
  server key, tool prefix (`mcp__plugin_miningdataapi_miningdataapi__*`)
  and slash commands (`/miningdataapi:screen-drills`,
  `/miningdataapi:company-brief`). Existing installs: `/plugin uninstall
  miningdata@orestocks`, then install `miningdataapi@orestocks`.

## 1.1.0

- Portable Agent Plugins manifest for ChatGPT and Codex (`plugin.json`,
  `mcp.json`, `skills/mining-data/agents/openai.yaml`) alongside the Claude
  Code layout. Same server, same skill, no new capabilities.

## 1.0.0

- Initial release: remote MCP server over OAuth, `mining-data` skill,
  `/miningdata:screen-drills` and `/miningdata:company-brief`.
