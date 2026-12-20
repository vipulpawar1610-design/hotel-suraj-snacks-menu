# Hotel Suraj Snacks Centre – Menu

A mobile menu and ordering page for Hotel Suraj Snacks Centre.

- Opens with a 4-second screen showing Welcome and the hotel name (tap to skip).
- Dark and gold cafe design: full-photo welcome banner, elegant menu list with photos and prices, gold buttons, and a footer with contact and payment options.
- Tea, coffee, cold drinks and water by category, in English and Marathi.
- Guests add items, see the total and the UPI ID, and send the order on WhatsApp.
- Order of the page: hotel name, How to order, table buttons (1 to 8), then the menu categories. Guests must pick a table before ordering. A link like `?table=5` picks the table for them.

## Change settings

Open `index.html` and edit the SETTINGS block near the top of the `<script>`:
phone number, UPI ID, default table, number of tables (`TABLES`), items not available today (`OFF`), photos (`PHOTOS`, files in `img/`), FSSAI number, and opening hours (`OPEN`, `CLOSE`) for the "Open now" line.

## Run

Open `index.html` in any browser. No build step needed.

## Photos

Menu photos come from Wikimedia Commons under free licenses. See `credits.html` for the author and license of each one. To use your own photo, put it in `img/` and point the item to it in `PHOTOS`.
