# GEOAIPilot

GEOAIPilot.com is a free Generative Engine Optimization (GEO) check from Secular Labs. It shows how readable a public website is to AI assistants such as ChatGPT, Claude, Gemini and Perplexity, and to search crawlers.

- Website: https://geoaipilot.com
- MCP server: `https://mcp.geoaipilot.com/mcp` (Streamable HTTP, no sign-in)
- Browser add-ons, WordPress plugin and Wix app: https://geoaipilot.com/connector

## Tools

| Tool | What it does |
|---|---|
| `audit_website(url)` | AI-readiness score, the evidence behind the top fixes and a report link |
| `score_other_pages(url)` | Scores up to 25 pages of the website, weakest first, with the number of things to fix on each |
| `check_ai_crawlers(url)` | What robots.txt says to AI and search crawlers, and how the page answers requests sent under AI crawler names |

All tools are read-only. No sign-in or API key.

## Claude Code plugin

Audit a website, fix the home page and site files in your code, then check again. See [claude-plugin](claude-plugin/README.md).

    /plugin marketplace add Secular-Labs/geoaipilot-mcp
    /plugin install geoaipilot@geoaipilot

## Antigravity

    agy plugin install https://github.com/Secular-Labs/geoaipilot-mcp

## Try it

- Audit example.com with GEOAIPilot and tell me the three fixes to do first.
- Use GEOAIPilot to check whether AI crawlers can reach example.com.

## Limits

It checks readability and access; it does not measure how often AI assistants mention a website.
Only public websites can be checked, rate limits apply and a result may be reused for up to ten minutes.

## Licence

The files in this repository are under the [MIT licence](LICENSE). It does not cover the hosted service or the GEOAIPilot name and logo. Use of the service is under its [terms](https://geoaipilot.com/terms).

## Links

[About](https://geoaipilot.com/connector) · [Privacy](https://geoaipilot.com/privacy#connector) · [Terms](https://geoaipilot.com/terms) · [Support](https://geoaipilot.com/contact#support)
