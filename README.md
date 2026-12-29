# China Trip Team MCP Server

Free, read-only, no-auth remote Model Context Protocol (MCP) server and Agent Skill for mainland China travel planning by [China Trip Team](https://chinatripteam.com/).

Built for independent travelers, families, and seniors (especially from Singapore, Malaysia, Thailand, and worldwide), this hosted MCP server exposes three source-checked tools backed by official National Immigration Administration (NIA), Ministry of Foreign Affairs (MFA), and China Railway 12306 references.

## Remote Endpoint

- **URL:** `https://chinatripteam.com/mcp`
- **Transport:** Streamable HTTP (`streamable-http`)
- **Authentication:** None (public read-only, no API key or OAuth required)
- **Privacy:** Read-only. No personal data is collected or stored, and no live bookings or payments are processed.
- **Agent Skill:** See [`SKILL.md`](./SKILL.md) for standard agent instructions, tool selection rules, and safety boundaries.

## Available Tools (v1.1.0)

1. **`check_china_visa_entry`** — Check 30-day unilateral/mutual visa-free rules and 240-hour visa-free transit port eligibility across 65 designated ports in 24 provinces with dated official MFA/NIA references.
2. **`build_china_itinerary`** — Build day-by-day multi-city mainland China itineraries across **17 verified hubs**: 8 classic high-speed rail cities (Beijing, Shanghai, Xi'an, Chengdu, Chongqing, Hangzhou, Guilin, Zhangjiajie), 5 Yunnan rail cities (Kunming, Dali, Lijiang, Shangri-La, Xishuangbanna), and 4 Xinjiang hubs (Urumqi, Turpan, Yining, Kashgar), using checked 12306 fastest train times with altitude, border-permit, and senior/family pacing checks.
3. **`lookup_china_travel_guide`** — Search source-checked mainland China practical guides covering Alipay/WeChat Pay foreign cards (200 RMB fee threshold & SEA e-wallets), halal dining, Forbidden City tickets, airport layovers, private driver vs rail trade-offs, and regional guides (including Yunnan and Xinjiang).

## Browser WebMCP Support

China Trip Team's interactive browser tools also expose standard W3C/Chrome WebMCP declarative attributes (`toolname`, `tooldescription`, `toolparamdescription`) and feature-detected `modelContext` registration:

- Visa-Free & 240-Hour Transit Checker: `https://chinatripteam.com/tools/china-visa-free-checker/` (read-only)
- China Itinerary Builder: `https://chinatripteam.com/tools/china-itinerary-builder/` (read-only)
- Trip Ideas Form: `https://chinatripteam.com/plan/` (draft pre-fill only; strictly gated behind manual human review and submission)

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
- Official MCP Registry: https://registry.modelcontextprotocol.io/v0.1/servers/com.chinatripteam%2Fchina-travel-planner/versions/latest
- Privacy Policy: https://chinatripteam.com/privacy/
- Terms of Use: https://chinatripteam.com/terms/
- Contact / Support: https://chinatripteam.com/contact/

## License

MIT — documentation, skill instructions, and server manifest only.
