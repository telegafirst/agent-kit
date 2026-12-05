# Sell to one buyer: personal offer, manual sale, order

Use this recipe when the owner asks to sell a specific product to a specific person: «send her the guide for 10 ₽», «make him an offer», «record the sale he paid in cash». Pick the path by who completes the purchase.

| The situation | Path |
| --- | --- |
| The buyer should open a checkout, enter the contact and pay online | Personal offer: `prepare_preselection_card` → `execute_preselection_card` |
| The deal is already agreed or paid outside the platform and the owner records it | Manual sale: `prepare_manual_sale` → `execute_manual_sale` |
| An integration creates an order from its own system with a signed quote | `quote_order` → `create_order` |

The default for «sell to this person» is the personal offer. A manual sale writes the order at once and cannot ask the buyer anything, so a paid manual sale needs the buyer's email and phone already on file; for a buyer who never ordered it answers `FAILED_PRECONDITION` naming buyer_contact. Do not retry it: send a personal offer instead.

## Personal offer

1. Find the buyer's user_id and the position's catalog_id (the tenant numbers, not titles). A hidden product sells the same way as a public one.
2. Call `prepare_preselection_card` with user_id, lines (each with catalog_id, quantity, and combination_key or selected_options when the position has variants), and text — a short message to the buyer in the buyer's language.
   - Without expires_at the card is a selection: the buyer gets the chosen positions at the catalog price.
   - With expires_at (1–30 days from now) it is a personal offer «П-N» valid until then. Only a personal offer may carry a line unit_price with its currency, and only for a person with the price-override right.
3. Show the owner the returned preview: buyer, positions, price, expiry. Ask for an explicit yes.
4. Call `execute_preselection_card` with the preparation_id and payload_hash of that preparation. The answer's id is the card's «П-N».
5. The buyer gets the card in the bot, opens it, enters the email and phone once in the mini-app checkout and pays with the tenant's provider. Opening the card starts the checkout; the order appears when the buyer confirms it in the mini-app. Read it afterwards with the order tools.

Manage live offers with `list_personal_offers`, `extend_personal_offer` and `revoke_personal_offer`.

## Testing a paid funnel

To test a purchase end to end, send a personal offer to the owner's own test account, open the card from that account and pay. Do not test with a manual sale: it skips the checkout the real buyer will see.
