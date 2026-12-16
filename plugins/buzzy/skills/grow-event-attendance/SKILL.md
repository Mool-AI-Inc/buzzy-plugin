---
name: grow-event-attendance
description: Fill one of the host's Buzzable events by inviting their own contacts and the community's imported contacts. Use when a host wants more attendees, RSVPs or ticket sales, or asks to send or drip invites. Prepares deduplicated invites that skip people already going, opted-out and unreachable people, shows eligible and skipped counts with reasons, checks the weekly email allowance, and sends only after the host approves on a link.
allowed-tools: session find_my_targets get_event prepare_event_invites get_send_status cancel_queued_emails flag_misuse
---

# Fill an event

Goal: more of the right people at the event, without re-inviting anyone already going.

## Steps
1. **Resolve** the event with `find_my_targets`.
2. **Drip?** Buzzable has no gradual sends. If the host says "drip", "over two days", "a few at a time" or similar, say invites can't be dripped, and offer to send them in parts: each part its own plan, approved when the host wants it to go.
3. **Their words?** If the host gave a message for the invite, pass it as `message`, exactly as written. Never write one for them.
4. **Prepare** with `prepare_event_invites`. Omit `contact_ids` for all eligible contacts (their own and the community's imported ones); never pass addresses or phone numbers.
5. **Present** counts, reasons and the link (`textSummary` has them):
   "[Live] RSVP invites for Warehouse Sessions Vol. 3: 25 eligible, 5 skipped (4 already going, 1 opted out); by channel: 25 email. Nothing has been sent. Approve here: <link>"
6. A typed "yes" isn't approval: point them to the link.

## Channels
- Event invites go by **email**, or in the app to people on Buzzable (a push and an email). The gateway picks per person and reports the count per channel.
- Texting is off until Buzzable's staff switch it on, and only the gateway knows which. If the host asks to text the invites, prepare with `channel: "sms"`. If the answer says texting isn't switched on, nothing was prepared: say "texting isn't switched on", and offer email or in-app. When it is on, `channel: "sms"` texts only contacts Buzzable marks OK to text, each person gets one invite on one channel, and the approval page shows the exact text and how many texts.

## After approval
- `get_send_status` with the plan id gives where the plan stands and its outcome: how many were sent, failed or queued.

## Limits (refusals come from the gateway; explain them, don't work around them)
- One invite per person per event, and at most two Buzzy invites per person in 7 days: those people are skipped, with the reason.
- The community's **weekly email allowance**: a plan that doesn't fit is refused whole, never split. Say how many emails are left and when it resets, and offer fewer chosen people, or waiting for the reset.
- Over the per-send limit: the plan is refused. Offer to send it in parts, each part its own plan within the limit, and prepare again once the host chooses.
- Someone who isn't a host of the event can invite at most 50 named people.
- Mail held back by Buzzable's daily send cap is **queued**, not failed: say how many, and offer `cancel_queued_emails` if the host wants to stop them.
- These limits are set by Buzzable staff and can't be changed in chat.

## New people
Discovering new people beyond the host's contacts isn't available yet. When you present the plan, add one line saying so. If they ask for new people, strangers, prospects or "people I don't know", say "discovering new people isn't available yet" and offer invites to their own contacts. Bought lists or addresses of strangers: decline (router gate 2).

## Pricing too?
If the event is slow and close to the date, suggest checking the price (optimize-ticket-pricing) as a next move. Don't do it unasked.
