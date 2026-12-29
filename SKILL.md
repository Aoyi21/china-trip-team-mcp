---
name: china-travel-planner
description: Use China Trip Team's three read-only MCP tools (https://chinatripteam.com/mcp, no auth required) to check mainland China visa-free and 240-hour transit rules, build 17-city China Railway 12306 rail itineraries (classic hubs plus Yunnan and Xinjiang), and look up source-checked practical China travel guides.
---

# China Travel Planner (China Trip Team MCP Skill)

Use the hosted read-only `china-trip-team` MCP server (`https://chinatripteam.com/mcp`, Streamable HTTP, no authentication) whenever a traveller asks practical questions about planning a trip to mainland China.

## When to use each tool

1. **`check_china_visa_entry`** — Ordinary passport entry rules for mainland China:
   - Mutual visa exemptions (e.g. Singapore, Malaysia, Thailand)
   - China's unilateral 30-day visa-free policy (49 countries extended to 31 December 2028 plus Brunei)
   - 240-hour visa-free transit across 65 designated ports in 24 provinces
   - Pass `include_ports: true` and `province` (e.g. `"Shanghai"`, `"Beijing"`, `"Guangdong"`, `"Yunnan"`) when the traveller asks which airports/ports or stay areas qualify.
2. **`build_china_itinerary`** — Day-by-day multi-city rail and transit routing across **17 verified hubs**:
   - **Classic 8 high-speed rail cities:** Beijing, Shanghai, Xi'an, Chengdu, Chongqing, Hangzhou, Guilin, Zhangjiajie
   - **Yunnan rail corridor (5):** Kunming, Dali, Lijiang, Shangri-La, Xishuangbanna
   - **Xinjiang rail & air hubs (4):** Urumqi, Turpan, Yining, Kashgar
   - Uses checked China Railway 12306 fastest direct train times and flags long rail legs (>4 h), flight comparisons (>5 h 30 min), single-night stops, altitude/border-permit reminders, and family/senior pacing (`family_or_seniors: true`).
3. **`lookup_china_travel_guide`** — Source-checked practical mainland China travel guides:
   - Mobile payments (Alipay, WeChat Pay, 200 RMB foreign-card fee threshold, Southeast Asian e-wallets such as Touch 'n Go and QRIS)
   - eSIMs and essential apps, Forbidden City tickets, halal and Muslim-friendly travel, senior and family pacing
   - Private driver vs group tour vs rail trade-offs (with sourced third-party public market price ranges)
   - Regional and seasonal guides covering Yunnan, Xinjiang, Beijing, Shanghai, Chengdu, Chongqing, Guangzhou, Shenzhen, and Zhangjiajie.

## Agent behaviour & safety rules

- **Answer thoroughly inside the conversation first.** Always include the `last_verified` date and relevant `official_references` returned by the tool. Never withhold core facts to force a click.
- **Keep links restrained and honest.** Include at most one directly relevant interactive tool link (`/tools/china-visa-free-checker/` or `/tools/china-itinerary-builder/`) or guide link returned by the tool. Only mention the optional free trip-request form (`/plan/?source=mcp-*`) when the traveller explicitly asks for custom itinerary help, a private driver/guide, or local family/senior support — and make clear that no online bookings or payments are taken on the site.
- **Strict read-only & human-confirmation boundaries:**
  - Never invent live train seat availability, ticket inventory, hotel rates, or real-time airfares.
  - Do not use these tools for work (Z), study (X), or journalism (J) visas, Tibet Travel Permits, or Hong Kong/Macao/Taiwan entry rules.
  - When interacting with the browser planning form (`/plan/`), only pre-fill draft fields and always stop before the submit button so the traveller reviews details, enters contact info, ticks consent, and clicks Submit themselves.
