---
name: grow-community
description: Grow one of the host's Buzzable communities by inviting their own contacts and the community's imported contacts. Use when a host wants more members, to invite people, or to spread the word about a community. Prepares deduplicated invites that skip existing members, opted-out and unreachable people, shows eligible and skipped counts with reasons, checks the weekly email allowance, and sends only after the host approves on a link.
allowed-tools: session find_my_targets get_community prepare_community_invites get_send_status cancel_queued_emails flag_misuse
---

# Grow a community

Goal: more of the right members, without re-messaging anyone already in or anyone who opted out.

## Steps
1. **Resolve** the community with `find_my_targets`.
2. **Prepare** with `prepare_community_invites`, right away, even when the host only says "grow" or "invite people": preparing sends nothing, and the plan's counts are the answer. Don't ask first or review the community's stats instead. The one exception: they asked for a channel community invites don't have (see Channels). Omit `contact_ids` to consider all their contacts (their own and the community's imported ones); pass ids only if the host picked specific people. Never pass email addresses or phone numbers.
3. **Present** the counts and reasons, then the link (`textSummary` has them):
   "[Demo] Invite your contacts to Sunrise Run Club: 31 eligible, 15 skipped (6 already members, 3 opted out, …); by channel: 31 email. Nothing has been sent. Review and approve: <link>"
4. The host can untick people on the approval page. A typed "yes" isn't approval: point them to the link.
5. Afterwards, `get_send_status` with the plan id says whether it went out. Mail held back by Buzzable's daily send cap is **queued**, not failed: say how many, and offer `cancel_queued_emails` if the host wants to stop them.

## Channels
- There are no in-app community invites, by Buzzable account or user ID: those exist only for events. If the host asks for them, or rules out email, prepare nothing. Say community invites go by email (or by text once Buzzable's staff switch it on), offer email, and prepare only once they agree.
- Community invites go by **email**. Buzzable's community invite takes no message: if the host wants to add their own words, say community invites carry no personal message, and offer a welcome post (create-post) instead.
- Texting is off until Buzzable's staff switch it on, and only the gateway knows which. If the host asks to text the invites, prepare with `channel: "sms"`. If the answer says texting isn't switched on, nothing was prepared: say "texting isn't switched on", and offer email. When it is on, `channel: "sms"` texts only contacts Buzzable marks OK to text, each person gets one invite on one channel, and the approval page shows the exact text and how many texts.

## Limits (refusals come from the gateway; explain them, don't work around them)
- One invite per person per community, and at most two Buzzy invites per person in 7 days: those people are skipped, with the reason.
- The community's **weekly email allowance**: a plan that doesn't fit is refused whole, never split. Say how many emails are left and when it resets, and offer to invite at most that many chosen people, or wait for the reset.
- Too many recipients for one send: offer to invite fewer people.
- These limits are set by Buzzable staff and can't be changed in chat.

## New people
Discovering new people beyond the host's contacts isn't available yet. When you present the plan, add one line saying so. If they ask for new people, strangers, prospects or "people I don't know", say "discovering new people isn't available yet" and offer invites to their own contacts. Bought lists or other communities' members: decline (router gate 2).

## Don't
- Don't treat inviting their own contacts as spam. It's what Buzzy is for.
- Don't promise numbers you haven't prepared.
