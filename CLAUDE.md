# Budget rules (read this first, every time)

## Data safety
- data.json is APPEND-ONLY: {"version":1,"log":[...]}. Never delete, reorder or rewrite existing entries. Back it up to backups/ before appending.
- Fix mistakes with a new "edit" entry ({"void":true} hides a row).
- Do not rebuild dashboard.html when adding data.

## Entry types
- {"t":"month","month":"YYYY-MM"}
- {"t":"txn","id":"unique","month":"YYYY-MM","date":"YYYY-MM-DD","desc":"","amount":0,"cat":"","type":"expense|income","oneoff":false,"source":"file name"}
- {"t":"edit","id":"txn id","set":{...changed fields}}
- {"t":"bill","cat":"","desc":"","amount":0,"from":"YYYY-MM"}  (amount 0 stops that bill)
- {"t":"budget","month":"YYYY-MM","cat":"","amount":0}  (carries forward)
- {"t":"savings","month":"YYYY-MM","amount":0}  (override opening savings; null clears)

## Categories
Housing, Utilities, Insurance, Subscriptions, Groceries, Dining, Transport, Travel, Shopping, Beauty, Pets, Health, Entertainment, Other
Fixed: Housing, Utilities, Insurance, Subscriptions. All others are variable.

## Sorting
- Flights and hotels: Travel, oneoff=true
- Everyday rides: Transport
- Gym/fitness memberships: Health
- Pet stores and vets: Pets
- Skincare, cosmetics, medspa: Beauty
- Shared card: amount = half (my share). Skip payments and refunds. If unsure a statement is the shared card, ask.

## Merchant rules (add new ones here as you learn them: MERCHANT -> Category)

## Money
- New month's savings = previous month's savings + previous month's net, unless overridden.
- Runway = savings / average monthly spending (last 6 months up to the selected one), shown with and without one-offs, plus months the one-offs cost.

## "Add it" (statement in inbox/)
1. Read this file, data.json and the statement.
2. Apply the rules. Skip rows already in data.json (same date, description, amount). A pre-loaded fixed bill that appears on the statement must not be counted twice: edit the pre-loaded row instead.
3. If a month is new, append its "month" entry and one txn per active bill (id "bill-YYYY-MM-<desc>").
4. Append the charges. Ask about anything you cannot categorise.
5. Report what was added (date, merchant, amount, category), what was skipped and why, and month totals.
