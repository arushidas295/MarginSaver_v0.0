# MarginSaver AI: API Contract (single source of truth)

Base URL: http://localhost:8000 | All routes under /api | JSON only
Errors: {"detail": "message"}
Exact JSON shapes are in the *.sample.json files in this folder.
Any change = mark "CONTRACT CHANGE", edit this file, list it in the handoff.

## GET /api/health
Returns {"status":"ok"}

## GET /api/products
Returns a list of products (see products.sample.json).
- `cost` is NEVER returned.
- `badge` is "Best seller" or null.
- GET /api/products/{id} returns one product object.

## POST /api/recommend
Request: {"cart":[{"product_id":3,"qty":1}],"shopper":{"segment":"new"}}
- `shopper` is optional. segment is "new" | "returning" | "price_sensitive".
Response with an offer: see recommend.sample.json
Response with no offer: see recommend.null.sample.json
- reason is "no_eligible_slow_mover" or "margin_rule".
Notes:
- `items` holds ONLY the suggested extra products (the anchor is already in the cart).
- original_total = anchor(s) + items at full price.
- offer_type is "complete_your_look" or "mystery_box".
- For mystery_box: items have "revealed": false and display_name "Mystery Layer" (real name hidden), title "Mystery Box".
- copy_source is "gemini" or "template".
- The discount never drops margin below margin_rule_pct (20).

## POST /api/orders
Request: {"cart":[{"product_id":3,"qty":1}],"offer_id":"off_1001"}  (offer_id may be null)
Response: see orders.sample.json
- The frontend sends the cart WITHOUT the bundled items, plus offer_id. The backend adds the offer items itself.
- When an offer is applied, the bundle discount is spread across the bundled items' unit_price.

## GET /api/dashboard
Response: see dashboard.sample.json
- revenue_recovered = money from slow-mover items sold via accepted offers.
- est_margin_impact = (price after discount - cost) of those items.
- All numbers are synthetic and must be labeled "Illustrative, synthetic data" in the UI.