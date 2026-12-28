# HappyKeywords MCP server

[![HappyKeywords MCP on mcprush](https://mcprush.com/badge/happykeywords-mcp/score.svg)](https://mcprush.com/to/happykeywords-mcp?ref=badge)

App Store and Google Play keyword research (ASO) from your AI agent. Ask Claude Code, Codex, Cursor,
Claude or any MCP app which keywords to target, where your app ranks in each country (50 on the App
Store, 49 on Google Play), and what to fix in your listing.

The MCP server is built into **HappyKeywords**, a Mac app. This repo holds the setup and the tool
list, plus a small bundle that starts the app's server; the app's source isn't here. Docs: https://happykeywords.com/docs/mcp

## Watch: a one-minute demo

[![Claude Code asks HappyKeywords which App Store keyword to go after next](demo.jpg)](https://youtu.be/LqssKW3O0nc)

Claude Code reads an app's real ranks, demand and difficulty from HappyKeywords and picks the keyword to go after next. [Watch on YouTube](https://youtu.be/LqssKW3O0nc) · [Vertical version](https://youtube.com/shorts/aBjpTpWmq-U)

## What it does

- Track your apps and competitors on the App Store (50 countries) and Google Play (49 countries)
- Estimated demand and difficulty for every keyword (0–100 estimates from each store's own search results, not Apple's or Google's search counts)
- An Audit that scores your listing out of 100 and says what to fix first
- Write and localize your listing: name, subtitle and keywords on the App Store; title, short description and full description on Google Play
- App Store: upload into your draft version in App Store Connect, with a preview first and Undo after. Nothing is submitted for review.
- Google Play: no MCP tool sends anything. With a Play Console key, you send the listing for Google's review yourself, in the app's window, and can undo it there.
- Results: your ranks before and after each listing change
- Hot niches and product ideas before you build

145 tools. Long jobs run inside the app; the agent follows them with `wait`.

## Requirements

- macOS 14 or later (Apple silicon or Intel)
- HappyKeywords in /Applications: download at https://happykeywords.com/?ref=github-mcp
- 7-day free trial, no card. Then a one-time license (price: https://happykeywords.com/pricing). No subscription.
- Tools list without a license; tool calls need the trial or a license.

## Connect

One click: in HappyKeywords, open **Settings → AI apps (MCP)** and press **Add** next to your agent.

**Claude desktop, as a bundle:** download `happykeywords.mcpb` from the
[latest release](https://github.com/yurybreiapps-jpg/happykeywords-mcp/releases/latest) and open it.
The bundle only starts the MCP server inside the installed app (source in `bundle/`).

Or by hand:

**Claude Code**
```sh
claude mcp add-json --scope user happykeywords '{"type":"stdio","command":"/Applications/HappyKeywords.app/Contents/MacOS/HappyKeywords","args":["--mcp"]}'
```

**Codex**
```sh
codex mcp add happykeywords -- "/Applications/HappyKeywords.app/Contents/MacOS/HappyKeywords" --mcp
```

**Cursor, Claude desktop and other MCP apps** (`~/.cursor/mcp.json`, `claude_desktop_config.json`)
```json
{
  "mcpServers": {
    "happykeywords": {
      "command": "/Applications/HappyKeywords.app/Contents/MacOS/HappyKeywords",
      "args": ["--mcp"]
    }
  }
}
```

## Try asking

- Which of my apps lost ranks since the last check?
- Where is my app outside the top 10 in Germany, and what would it take to get in?
- Run the Audit for my app and tell me what to fix first.
- Write three name and subtitle options, then localize the best one into German and French.
- Find hot niches in the US App Store and show me product ideas for the best one.

## Tools

| Group | Tools |
|---|---|
| Apps, keywords and ranks | 56 |
| App Store Connect | 5 |
| AI and jobs | 19 |
| Top earners | 8 |
| Audit | 8 |
| Results | 9 |
| Optimize | 36 |
| Upload | 4 |

Full list with inputs: https://happykeywords.com/docs/mcp#tools

## Privacy

Everything runs on your Mac. App Store Connect and Play Console keys stay in the macOS Keychain, and no
MCP tool can read them. Uploads happen only after you approve the preview.

## Support

https://happykeywords.com/contact
