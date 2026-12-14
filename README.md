# Rostera for Claude

Rostera connects Claude to your Rostera account so you can discover women's
football talent worldwide. Search athletes by position, passport, availability,
playing experience, language and destination preferences. Explore aggregate
market availability, compare player profiles and read dated background on
leagues.

## Requirements

A verified Rostera club or scout account, or Rostera administrator access.
Athlete and representative accounts cannot use the recruiting tools. Rostera only
returns information your account is authorized to see.

## What this plugin contains

- **Remote connection:** a connection to Rostera's hosted recruiting service.
  The plugin contains no local code.
- **Skill guidance:** helps Claude choose the right Rostera tool, use valid
  filter values, paginate correctly and present profile-reported evidence
  honestly.

## Tools

All seven tools only retrieve recruiting data. None edits profiles, sends
messages or makes payments.

| Tool | Title | Purpose |
| --- | --- | --- |
| `get_recruiting_account` | View Recruiting Account | Check the connected account's role and recruiting access |
| `get_filter_options` | Get Filter Options | Valid positions, countries, languages, leagues and statuses |
| `search_athletes` | Search Athletes | Find individual players with filters and pagination |
| `market_summary` | Market Summary | Aggregate counts and availability overview |
| `get_athlete_dossier` | View Athlete Profile | One athlete's full authorized profile |
| `get_athlete_dossiers` | Compare Athlete Profiles | Compare up to five athlete profiles in one request |
| `get_league_context` | Get League Context | Curated, dated league background |

## Authentication and data handling

You sign in with your Rostera account through OAuth 2.0 (authorization code
with PKCE). Claude never sees your password. Requests go only to the Rostera
server, which reads from Rostera's own database. The plugin
does not send data anywhere else.

Rostera excludes athlete email addresses, phone numbers and direct media links
from tool results. Each request is logged for security and auditing. Athlete
information is profile-reported. Passport records do not establish work
eligibility.

## What Rostera does not do

- It does not edit athlete profiles, send messages, contact athletes or make
  payments.
- It does not return athlete email addresses, phone numbers or direct media
  links.
- It does not show data your Rostera account is not authorized to see.
- It does not provide work-eligibility, visa or transfer-rule determinations.

## Troubleshooting

- **Access denied or no recruiting access:** Your account must be a verified
  club, verified scout or administrator account. Athlete and representative
  accounts are not supported.
- **Sign-in problems or expired session:** Sign out of Rostera in your
  browser and sign in again.
- **Missing or outdated athlete details:** Information is profile-reported
  and may be incomplete. Check the athlete's Rostera profile link.

## Example prompts

- Find available center midfielders with EU passports.
- How many strikers are available on Rostera?
- Find players interested in competing in Sweden, and give me brief background
  on Elitettan.

## Support

Contact details, the privacy policy and the terms of service are listed in
this plugin's directory listing.
