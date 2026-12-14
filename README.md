# eGurush (prototype)

Virtual cards, online payments and subscriptions for young South Sudanese.

## Run
Open `index.html` in any modern browser (works offline except Google Fonts, which fall back to system fonts).

## Notes
- Demo only: no real money moves, cards are simulated, ID check accepts any 5+ characters.
- Data is kept in the browser's localStorage. Use Activity > Reset demo data to start over.
- PIN is stored unencrypted in the demo. Do not reuse it in production.
- Replace the WhatsApp placeholder number (+211 900 000 000) in index.html.
- Juba Arabic translations are a rough draft and need native-speaker review.

## Needed for a real launch
Card-issuing partner, mobile money / bank integrations, KYC provider, Bank of South Sudan licensing, backend ledger, fraud monitoring, PCI-compliant card data handling.
