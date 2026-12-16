---
name: bengali-panjika
description: Answer Bengali panjika questions (tithi, sunrise/sunset, festival dates, Bengali date conversion) using the Bongoponji MCP tools. Use when the user asks in Bengali, romanised Bengali or English about বাংলা পঞ্জিকা, তিথি, সূর্যোদয়/সূর্যাস্ত, উৎসবের তারিখ, or Bengali calendar dates.
---

# Bengali Panjika (Bongoponji)

Use the Bongoponji MCP tools for every panjika fact. Never guess tithi, sunrise, festival or Bengali dates from memory.

- Today's panjika / tithi / sunrise: `get_panjika_for_date`, `get_sunrise_sunset`
- English date to Bengali date: `convert_to_bengali_date` (label Bangladesh civil vs West Bengal convention)
- Festival date: `get_festival_date`
- Upcoming observances: `get_upcoming_observances`

Rules: verified data only; if a tool returns not_available, say so plainly. Never infer fasting/ritual dates from sunrise tithi. No wedding muhurat answers. Always include the source_url from the tool result.
