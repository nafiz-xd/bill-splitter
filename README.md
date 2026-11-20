# Bill Splitter

Split group bills in taka with tax, tip and a who-pays-whom plan that uses the fewest transfers — for Dhaka hangouts, mess meals and trips.

Live demo: https://nafiz-xd.github.io/bill-splitter/

## Features

- Add and remove people in the group (Bangladeshi sample group pre-loaded)
- Items mode: add each shared item with name, price, who paid, and who it is split among
- Total-bill mode: add the whole bill as a single item (e.g. "Restaurant Bill") split among everyone
- Tax / VAT % and tip / service % inputs — added on the subtotal and shared proportionally to each person's item share
- Per-person breakdown cards showing paid amount, fair share and balance (gets back / owes / settled)
- Who-pays-whom settlement list that minimises the number of transfers
- Animated count-up totals, slide-in panels and flip-in cards in a fresh mint-green fintech design
- One-tap Cox's Bazar trip demo, optional localStorage persistence, fully responsive

## How the Split & Settlement Works

Each item is divided equally among the people selected for it; tax + tip are then applied proportionally to each person's item share. A person's balance is `paid − share`. Settlement uses standard greedy debtor–creditor matching: debtors and creditors are sorted by amount and repeatedly matched for `min(|debt|, credit)` until everyone is settled, which minimises the number of transfers.

## Tech Used

- HTML5, CSS3 (mint fintech theme, keyframe slide/flip animations)
- Vanilla JavaScript — single `index.html`, count-up via `requestAnimationFrame`, no dependencies, no external accounts or keys

## Author

Built by Nafiz Bin Azad
