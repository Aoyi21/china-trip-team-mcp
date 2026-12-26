# China Trip Team MCP Server

Free, read-only, no-auth remote Model Context Protocol (MCP) server for mainland China travel planning by [China Trip Team](https://chinatripteam.com/).

Built for independent travelers, families, and seniors (especially from Singapore, Malaysia, Thailand, and worldwide), this hosted MCP server exposes three source-checked tools backed by official National Immigration Administration (NIA), Ministry of Foreign Affairs (MFA), and China Railway 12306 references.

## Remote Endpoint

- **URL:** `https://chinatripteam.com/mcp`
- **Transport:** Streamable HTTP (`streamable-http`)
- **Authentication:** None (public read-only, no API key or OAuth required)
- **Privacy:** Read-only. No personal data is collected or stored, and no live bookings or payments are processed.

## Available Tools

1. **`check_china_visa_entry`** — Check 30-day unilateral/mutual visa-free rules and 240-hour visa-free transit port eligibility by passport with official MFA/NIA verification dates.
2. **`build_china_itinerary`** — Build realistic multi-city mainland China high-speed rail itineraries with 12306 fastest rail times and senior/family fatigue pacing checks.
3. **`lookup_china_travel_guide`** — Search source-checked mainland China practical guides covering Alipay/WeChat Pay foreign cards, halal dining, airport layovers, and regional routes (including Yunnan and Xinjiang).

## Quick Connect

Add the hosted endpoint to any MCP-compatible client supporting Streamable HTTP:

```json
{
  "mcpServers": {
    "china-trip-team": {
      "type": "streamable-http",
      "url": "https://chinatripteam.com/mcp"
    }
  }
}
```

## Official Links

- Website: https://chinatripteam.com/
- AI Assistant & MCP Setup Guide: https://chinatripteam.com/tools/ai-assistant/
- Privacy Policy: https://chinatripteam.com/privacy/
- Terms of Use: https://chinatripteam.com/terms/
- Contact / Support: https://chinatripteam.com/contact/

## License

MIT — documentation and server manifest only.
