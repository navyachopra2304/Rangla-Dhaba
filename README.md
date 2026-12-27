# Rangla Dhaba

A dhol player opens the dhaba by himself. Then fill a big Punjabi thali (two appetizers, two curries, dal, bread, rice, a side, a sweet and a drink), choose your spice, and watch the bill add itself up in dollars. Then pay with play money from a leather wallet and watch your thali cook. **Demo only, no real payment.**

## Open it

Double-click `index.html`. It opens in your browser and works without internet.

## Change the menu or prices

Open `index.html` in a text editor. The list called `MENU` is right at the top. Change a `price` (like `3.50`) or the `about` words, save, and refresh the page. `BUTTER_PRICE` is there too. `nonveg: true` puts a dish under the Non-veg tab, and `spicy: true` lets the spice buttons change it. `READY` holds the numbers for the "ready in 18 minutes" card, and `tandoor: true` marks dishes that take a little longer.

## The opening

If your browser allows sound, the dhol player starts by himself. Most browsers keep a page silent until you touch it, so then he waits on the sign with "Click anywhere to begin". Your first click, tap or key starts the drumming from the first beat. The dhol only plays in the opening.

Phones and tablets never wait. The opening starts by itself, silently if the phone blocks sound. Touch the screen while he drums and the sound joins in.

## What is inside

Everything lives in `index.html`:

1. The menu and prices
2. The look (CSS)
3. The page itself (HTML)
4. The JavaScript, in labelled parts A to G: food painter, painted world (people, play money and decorations), sounds and the dhol, the order and total, drawing the page, pretend payment, start-up
5. The fonts (Bowlby One, Kalam and Baloo Paaji 2, free under the SIL Open Font License 1.1)

Pictures of the finished page are in `screenshots/`.
