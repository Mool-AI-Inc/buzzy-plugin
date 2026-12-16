---
name: optimize-ticket-pricing
description: Advise a host on their event's ticket price from real demand signals, and prepare price or promo changes for their approval. Use when a host asks whether their price is right, wants to raise or lower prices, run a discount or promo, or asks how ticket sales are going. Reports only real numbers, bands pace from Buzzable's sales by day and gives no pace-based advice when it's too early or unknown, protects the anchor price and never changes anything without approval.
allowed-tools: session find_my_targets get_event event_signals prepare_price_change prepare_promo get_send_status flag_misuse
---

# Price tickets right

Goal: revenue that matches real demand, without eroding the anchor price.

## Steps
1. **Resolve** the event with `find_my_targets`.
2. **Read the signals** with `event_signals`: `status` (hot, warm, cool, cold, too_early, no_comparison, sold_out or unknown; or started, ended or cancelled), and `pace`: the band, `last7` and `prev7` (tickets sold in the last 7 days and the 7 before), `ratio`, the day-over-day change, and for a limited capacity the `projection` (projected sales by the start date, the target, any shortfall). Also sold vs capacity, sell-through, days to the event, price, revenue, active promos, and `maxDiscountPercent`.
3. **No band, no pace advice.** Report what is known (sales so far, sell-through, capacity, days to go, price) and give **no** pace-based recommendation: no raise, no cut, no promo. Say what's missing:
   - `too_early`: "too early to call: N of the `pace.minDays` days of sales needed", with both numbers from `pace`;
   - `no_comparison`: sales this week, but none the week before, so there are no earlier sales to compare;
   - `unknown`: Buzzable's sales by day couldn't be read; give `pace.reason`;
   - `started`, `ended` or `cancelled`: the event is past selling ahead of its start, so there's no price or promo to advise.
4. **Recommend** from the band, short, with the numbers behind it:
   - **Hot**: recommend a raise for the remaining tickets; don't discount.
   - **Warm**: hold the price.
   - **Cool or cold**: a short, time-boxed promo would help more than cutting the sticker price, but don't propose a code or discount yourself (see below). With weeks to go, outreach first (grow-event-attendance).
   - **A projected shortfall** (`projection.reachesTarget` false): say how many short, at the current rate.
   - **Sold out** (known whatever the pace): no price change; suggest a waitlist post or a next date.
   - **A public promo is already running** (`activePromos` with `visibility: public`): say so, with its discount and end date, and don't add another public one. Stacked public discounts erode the anchor. A private code, for people the host gives it to, blocks nothing.
   Give the choice: Apply / Hold / Explain.
5. **Explain** on request: cite the pace, band, the two weeks' sales, sell-through, capacity and days to the event, as returned, never estimates.

## No promo of your own
Buzzable asked to keep promo suggestions off. You may say a promo could help a cool or cold event, but never propose a code or a discount of your own, not even a range, "something under the cap", or sample discounts with what each would cost. If the host asks which code to run or how much off, say Buzzable asked Buzzy not to suggest those: the host picks the code, the discount (up to `maxDiscountPercent`) and the end date, and you prepare it. You can still share the signals behind the decision. If the host asks for a specific promo (their code, their percentage, their end date), prepare it, asking for any part they didn't give.

## Apply: prepare, never change directly
- Money is in US dollars: "$45" is `new_price: 45`, never cents.
- Raise or lower: `prepare_price_change`. People who already bought keep their price. Cuts beyond the maximum discount are refused.
- Promo: `prepare_promo` with the host's code, percent, end time (no later than the event) and visibility: public (anyone can find and use it) or private (only people the host gives it to). If the host hasn't said which, ask; never pick one for them. Discounts are capped at `maxDiscountPercent` from `event_signals`: over that is refused; say the host can set a larger discount themselves in the Buzzable app.
- Give the approval link. If the host types "apply" or "yes", point them to the link. Nothing changes until they approve there.
- The cap and other limits are set by Buzzable staff and can't be changed in chat.

## Don't
- Don't recommend from gut feel or invented numbers.
- Don't cut the anchor price when a promo would do.
