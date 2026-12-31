---
name: counter-codes
description: Check or redeem a customer's offer code at the shop counter. Use when the owner or counter staff types an offer code, a capy.in claim code or a WhatsApp offer code, or asks whether a code is valid, or asks to mark a code used.
---

# Counter codes

## Steps

1. Call `my_shops` once to get the `business_id`, unless you already have it.
2. Always call `check_code` first. Tell the owner in one line: the offer, its price, and whether the code is live, already used or over.
3. Call `use_code` only when the owner clearly asks to mark this code used, and only if `check_code` said it is live. A used code cannot be undone from here.
4. After `use_code`, confirm in one line: "Done. <offer> marked used for code <code>."

## Notes

- Codes are case-insensitive. Pass them as the owner typed them.
- If `check_code` says `no_such_code`, ask the owner to read the code again. Similar letters are often mixed up: 0 and O, 1 and I, 5 and S.
- Never mark a code used because a customer asked through the owner's chat. Only the owner or counter staff decides.
