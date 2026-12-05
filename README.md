# GEOAIPilot

Check how readable a public website is to AI and search crawlers.

## Tools

| Tool | What it does |
|---|---|
| `audit_website(url)` | AI-readiness score, the evidence behind the top fixes and a report link |
| `check_ai_crawlers(url)` | What robots.txt says to AI and search crawlers, and how the page answers requests sent under AI crawler names |

Both tools are read-only. No sign-in or API key.

## Install

    agy plugin install https://github.com/Secular-Labs/geoaipilot-mcp

## Try it

- Audit example.com with GEOAIPilot and tell me the three fixes to do first.
- Use GEOAIPilot to check whether AI crawlers can reach example.com.

## Limits

It checks readability and access; it does not measure how often AI assistants mention a website.
Only public websites can be checked, rate limits apply and a result may be reused for up to ten minutes.

## Links

[About](https://geoaipilot.com/connector) · [Privacy](https://geoaipilot.com/privacy#connector) · [Terms](https://geoaipilot.com/terms) · [Support](https://geoaipilot.com/contact#support)
