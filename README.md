# Rostera for Claude

Rostera connects Claude to your Rostera account so you can discover women's
football talent worldwide. Search athletes by position, passport, availability,
playing experience, language and destination preferences. Explore aggregate
market availability, compare player profiles and read dated background on
leagues.

## Requirements

A verified Rostera club or scout account, or Rostera administrator access.
Athlete and agent accounts cannot use the recruiting tools. Rostera only
returns information your account is authorized to see.

## What this plugin contains

- **`.mcp.json`**: one remote MCP server, `rostera-recruiting`, at
  `https://mcp-claude.rosterahq.com/mcp` (streamable HTTP). There is no local
  code, no install step and no bundled binaries.
- **`skills/rostera-recruiting`**: guidance that helps Claude choose the right
  Rostera tool, use valid filter values, paginate correctly and present
  profile-reported evidence honestly. It runs no commands.

## Tools

All seven tools only retrieve recruiting data. None edits profiles, sends
messages or makes payments.

| Tool | Purpose |
| --- | --- |
| `get_recruiting_account` | Check the connected account's role and recruiting access |
| `get_filter_options` | Valid positions, countries, languages, leagues and statuses |
| `search_athletes` | Find individual players with filters and pagination |
| `market_summary` | Aggregate counts and availability overview |
| `get_athlete_dossier` | One athlete's full authorized profile |
| `get_athlete_dossiers` | Compare up to five athlete profiles in one request |
| `get_league_context` | Curated, dated league background |

## Authentication and data handling

You sign in with your Rostera account through OAuth 2.0 (authorization code
with PKCE). Claude never sees your password. Requests go only to the Rostera
MCP server named above, which reads from Rostera's own database. The plugin
does not send data anywhere else.

Rostera excludes athlete email addresses, phone numbers and direct media links
from tool results. Each request is logged for security and auditing. Athlete
information is profile-reported. Passport records do not establish work
eligibility.

## Example prompts

- Find available center midfielders with EU passports.
- How many strikers are available on Rostera?
- Find players interested in competing in Sweden, and give me brief background
  on Elitettan.

## Support

- Email: support@rosterahq.com
- Privacy and terms: https://www.rosterahq.com/privacy-terms
