---
name: shop-check
description: Weekly check of a BrandMate shop. Use when the owner asks how the shop is doing, wants a weekly or monthly summary, asks about Google reviews, QR scans, offers, offer codes claimed, customers or WhatsApp credits, or asks what to do next to get more customers.
---

# Shop check

Use the BrandMate Grow tools. They show exactly what the owner sees on my.brandmate.ai.

## Steps

1. Call `my_shops`. If there is more than one shop, ask which one, or cover each in turn.
2. For the shop, call `google_report`, `offers`, `customers` and `whatsapp_messages`. Call `scans` only if the owner asks about scans.
3. Write the answer for a busy shop owner reading on a phone.
   - Lead with the 3 numbers that changed most since last month: new Google reviews, offer codes used, new customers who joined.
   - Then give at most 3 things to do this week, each one line, each tied to a number you just showed. Examples: "Ask every table for a review, 4 came in this month against 9 last month", "Push this week's offer at the counter, 12 codes claimed but 2 used".
   - Money in rupees (₹). Dates as "12 Jan". No tables unless the owner asks.
4. Answer in the owner's language. `my_shops` gives `lang`: `ta` means Tamil, `tl` Tanglish, `en` English. If the owner writes in another language, use theirs.

## Limits

- Customer numbers show only the last 4 digits. Never guess the rest.
- These tools cannot send WhatsApp messages, post on Google or Instagram, or change plans. If the owner asks for that, tell them to open my.brandmate.ai or message BrandMate on WhatsApp.
- If a tool says `not_allowed`, the BrandMate team has that part switched off for the shop. Say so plainly.
