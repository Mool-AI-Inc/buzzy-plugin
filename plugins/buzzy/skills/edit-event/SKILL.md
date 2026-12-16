---
name: edit-event
description: Change one of the host's Buzzable events, such as its description, date and time, venue, switching between in-person and virtual, visibility or capacity, or cancel it. Use when a host wants to update, reschedule, move or cancel an event they run, with or without telling its guests. Fetches first, merges only the change, confirms before writing, and sends any change that tells guests, and any cancellation, through the host's approval.
allowed-tools: session find_my_targets get_event update_event prepare_event_notice prepare_cancellation resync_imported_event get_send_status flag_misuse
---

# Edit or cancel an event

Goal: the event says exactly what the host wants, and guests are never surprised.

## Steps
1. **Resolve** with `find_my_targets` (kind: event); ask if ambiguous.
2. **Fetch** with `get_event`. The gateway writes only what this conversation has read.
3. **Merge and show** the before → after for each change, and confirm. Registration questions, media and turned-off reminders (`disabledReminders`) are whole lists: send the whole merged list, and name each existing item it leaves out, since the update removes it.
4. **Write** with `update_event` (`activityIdentifier` and only the changed fields). It never notifies guests. If the result has `removedNote`, tell the host what the update removed.
5. **If it changed since you read it**: fetch again, show the new state with their change, confirm again.

## Tell the guests, or not?
On a **published** event, a change to the title, start or end time, time zone, place, type or meeting link is one guests may need to hear about. If the host didn't say, ask: "Should I let the 24 guests know?"
- **Yes, tell them** ("and let everyone know"): `prepare_event_notice` with the changes. It changes nothing yet: give the host the guest count and the approval link. A typed "yes" isn't approval.
- **No, a quiet fix** (a typo, a detail): `update_event`. Say guests won't be notified.
- A draft event has no guests: just `update_event`.

## Rules for specific changes
- **Description**: send only `richDescription`, as HTML (paragraphs, h3, h4, bold, italic, lists, links). The gateway cleans it and derives the plain `description` from it, so don't send both.
- **Reschedule**: resolve the new date and time in the event's own `timezone`, send `startDate`/`endDate` in UTC, and say it back with the zone ("Sunday 2 November, 9:00 am Pacific").
- **In person → virtual**: set `type: "virtual"`, `meetingUrl`, and `location` to null. Virtual → in person: set `type: "in-person"`, `location`, and `meetingUrl` to null. Clearing the old link or venue is part of the switch: do it in the same update, and don't ask about it. Ask only for whichever new one is missing.
- **Visibility or audience**: explain the effect before asking.
- **Animated background** (`effect`, `effectOptions`): change it only when the host asks; never as part of another change.
- **Status, ticket types, prices and promo codes** can't be changed here. Publishing a draft is an approved plan (create-event); prices and promos go through optimize-ticket-pricing.
- **Imported events**: `resync_imported_event` re-reads the source page on request: first without fields to see what changed, then with the fields the host chose.

## Cancel
Cancelling reaches every guest, so it needs the host's approval like any outward action. Buzzable's rules apply, and the gateway refuses otherwise:
- **No paid tickets.** Buzzable handles refunds, so an event with a paid ticket issued can't be cancelled here: ask the host to contact Buzzable.
- **Not started.** A started event can't be cancelled.
- **Creator or community admin.** Only the event's creator, or its community's admins and moderators, can cancel; co-hosts can't.

Then:
1. Confirm which event and why (optional reason).
2. Call `prepare_cancellation`. It changes nothing yet. If it's refused, say why, in the gateway's words.
3. Give the host the counts and the approval link, and say what Buzzable does: guests who are going, waitlisted, awaiting approval or interested, and anyone holding a ticket, each get an in-app notification, a push and an email, and the email cancels the calendar invite for those who had one. A typed "yes, cancel it" isn't approval: point them to the link.

Never edit an event they can't edit. The gateway refuses it; explain kindly.
