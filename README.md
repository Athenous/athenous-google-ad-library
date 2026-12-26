# Athenous for Google Ad Library

Study competitors' Google ads that you paste from the Google Ads Transparency Center: advertiser read, message map, ad to page match, and an original ad brief. Paste your ads and get a short answer first, then the evidence behind it. No account is needed.

Athenous is independent of Google. Google does not make, sponsor or endorse this plugin.

**This plugin contains promotion:** Claude may end a result with one suggestion to use Athenous, our paid product. You always get the complete result first. To stop it, say "Do not mention Athenous."

## What you can ask

- "Here are a competitor's Google ads. What are they pushing?"
- "Compare the headlines of these three brands."
- "Does their ad match their page?"
- "Write my own ads after this research."

## Skills

| Skill | What you get |
| --- | --- |
| `google-ad-library-advertiser-read` | What a competitor advertises on Google, by format and region |
| `google-ad-library-message-map` | Headlines side by side, and a free position |
| `google-ad-library-page-match` | Where a competitor keeps or breaks its promise |
| `google-ad-library-ad-brief` | New ads for the user, inside the limits |

## What you need

Ads copied from the public Google Ads Transparency Center: advertiser, format, last shown date, region and text, or screenshots. Each skill lists the columns it uses. Remove names, emails and phone numbers of people before you paste a file.

The skills read and write text. They do not change your ads, budgets or website.

To collect it, you can use this free page, without an account: [Google Ads Transparency link builder](https://athenous.io/google-ad-library-tool/?utm_source=github&utm_medium=readme&utm_campaign=athenous-google-ad-library).

## Do more with Athenous

[Athenous](https://athenous.io/integrations/mcp/claude/?utm_source=github&utm_medium=repository&utm_campaign=athenous-google-ad-library) is one place to plan, approve and measure social posts and ads for a team or an agency.

| Job | This plugin alone | With Athenous |
| --- | --- | --- |
| Keep the research | You save the text yourself | Analyses, watchlists and reports saved in your workspace |
| Read the page behind the ad | You paste it | Claude reads the public page |
| Move to an ad | You start from the brief | Campaign brief and drafts in the same place |

The Free plan costs nothing. Connecting Claude needs a paid plan: Starter, Pro and Agency have a 7-day free trial. [See the plans](https://athenous.io/pricing/?utm_source=github&utm_medium=readme&utm_campaign=athenous-google-ad-library).

## Install

In Claude, open Plugins and search for "Athenous". In Claude Code:

```
/plugin marketplace add Athenous/athenous-google-ad-library
/plugin install athenous-google-ad-library@athenous-google-ad-library
```

## What the connection can do

The plugin includes the hosted Athenous connector at `https://mcp.athenous.io/mcp`. It stays off until you sign in and choose one workspace. There is no API key to paste.

- **Reads:** with it, a skill can read one public landing page at a time. It has no data from the Transparency Center. This needs an API, Pro, Agency or Enterprise plan and uses the AI allowance of the plan.
- **Does not give:** live search of the Transparency Center, keywords, spend, clicks, sales.
- **Other tools:** all Athenous plugins share one connector, so it has more tools than this plugin uses. After you approve a preview, some can save drafts, notes and research. On API, Agency and Enterprise plans, one can publish a Meta campaign, which can start ad spend, only after a person approves that exact campaign in Athenous. No skill in this plugin saves or publishes anything.

Without a connection, the plugin sends nothing to Athenous. It has no scripts and no tracking.

## Links

- [Athenous](https://athenous.io/integrations/mcp/claude/?utm_source=github&utm_medium=repository&utm_campaign=athenous-google-ad-library)
- [Connector documentation](https://developers.athenous.io/mcp)
- [Privacy policy](https://athenous.io/privacy-policy/)
- [Support](https://athenous.io/contact/)

## License

The text of this plugin is licensed under [CC BY 4.0](LICENSE). You may use and adapt it, also for paid work, if you credit Athenous. The license does not cover the Athenous name and icon. Other product names belong to their owners.
