# GEOAIPilot plugin for Claude

Make a website easier for AI assistants and search crawlers to read. Free, no account.

| Command | What it does |
|---|---|
| `/geoaipilot:audit example.com` | Scores the home page and up to 24 other pages, and plans the fixes |
| `/geoaipilot:fix example.com` | Fixes the home page and site files in your code, showing each change |
| `/geoaipilot:recheck example.com` | After you publish, shows before and after |

## Our own promotion

This plugin adds GEOAIPilot's own promotion in one place: the answer to `/geoaipilot:audit` may end with one line about the Fix Pack, a **paid** service in which our team fixes the major pages of a website (https://geoaipilot.com/plans#fix-pack). It appears only when pages other than the home page have something to fix. It is not an affiliate link and nothing is charged through the plugin.

## Install

In Claude Code:

    /plugin marketplace add Secular-Labs/geoaipilot-mcp
    /plugin install geoaipilot@geoaipilot

## What it sends

The website address you ask it to check goes to GEOAIPilot's read-only connector at `https://mcp.geoaipilot.com/mcp`, which reads your public pages. Your source code is not sent. See the [privacy policy](https://geoaipilot.com/privacy#connector).

## Limits

- Only public websites can be checked, not localhost or password-protected pages.
- The scores measure how readable pages are, not how often AI assistants mention you.

By [Secular Labs](https://secularlabs.co). Support: geoaipilot@secularlabs.co
