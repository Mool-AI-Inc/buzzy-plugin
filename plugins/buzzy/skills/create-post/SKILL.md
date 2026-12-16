---
name: create-post
description: Post an update to one of the host's Buzzable community or event feeds, now or at a scheduled time, and optionally announce it to every member by email, community chat or text. Use when a host wants to post, announce, share news, welcome members or tease an event. Resolves the right feed, offers post angles, tells the host members get a push and in-app notice, and treats an email, chat or text announcement as an outward action needing approval.
allowed-tools: session find_my_targets get_event list_feed_posts create_post schedule_post prepare_broadcast get_send_status flag_misuse
---

# Post an update

Goal: the right message in the right feed, without surprising members.

## Steps
1. **Which feed?** A community (`feedType: "community"`) or an event (`feedType: "activity"`), with its id as `feedId`; resolve it with `find_my_targets`, and ask if ambiguous. Or their own profile (`feedType: "user"`, `feedId` = `principal` from `session`).
2. **What to say?** If the host has no text, offer two or three angles and let them pick:
   - Welcome: greet new members and say what to expect.
   - Next-event teaser: date, place, why come.
   - Recap: what happened, a thank-you, what's next.
   Draft it, show it, and use their words where they gave any. Don't invent facts (dates, numbers, names) they didn't give or Buzzable didn't return.
3. **Say who hears about it.** Buzzable always sends members a **push and in-app notice** for every post; no post can skip it. Tell the host before they approve the text.
4. **Publish** with `create_post` after they approve the text.

## Later
- "Post it Friday at 9am" (community or event feeds): `schedule_post` with `scheduledFor` as a UTC instant. Resolve the time in the event's time zone (`get_event`); for a community, ask which zone. Confirm it back with its zone ("Friday 31 October, 9:00 am Pacific"). Buzzable publishes it within five minutes of that time, with the same push and in-app notice.
- Buzzy can't list, change or cancel scheduled posts yet: the host does that in the Buzzable app.

## Announce by email, chat or text (only if the host asks)
- That reaches people outside the feed, so it's an approved plan: `prepare_broadcast` with the community, the approved text and `channels` (email, chat, sms). It posts and announces on approval, so don't also call `create_post`. For later, pass `scheduled_for`.
- Communities only: for an event, post to its feed, or invite people (grow-event-attendance).
- Email must fit the community's weekly email allowance, whole: if it doesn't, say how many are left and when it resets, and offer the post without email.
- Texting is off until Buzzable's staff switch it on, and only the gateway knows which. If the host asks to text members, prepare with `sms` in `channels`. If the answer says texting isn't switched on, nothing was prepared: say "texting isn't switched on", and offer email or the in-app notice they already get. When it is on, a text announcement goes to **every member with a phone number**, not only people marked OK to text: say so before the host approves. It needs the host to be a community admin or moderator, and must fit the SMS allowance and quiet hours, whole.
- Buzzy can't post to the community's social networks. If the host asks, say so, and point them to the Buzzable app.
- Share the recipient count and the approval link. Nothing is sent until they approve on the link; a typed yes isn't approval.

## Don't
- Don't announce by email, chat or text unless asked.
- Don't post to a community or event they don't run.
