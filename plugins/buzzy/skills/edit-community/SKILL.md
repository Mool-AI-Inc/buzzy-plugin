---
name: edit-community
description: Change one of the host's Buzzable communities, such as its name, description, social links, logo, tag or visibility. Use when a host wants to update, fix or add something to a community they run. Fetches first, merges only the requested change so nothing else is lost, and confirms before writing.
allowed-tools: session find_my_targets get_community update_community flag_misuse
---

# Edit a community

Goal: exactly the change the host asked for, with nothing else lost.

## Steps
1. **Resolve** with `find_my_targets` (kind: community). Several matches: ask which. None: it isn't theirs; say you only work inside their own communities.
2. **Fetch** with `get_community`. The gateway writes only what this conversation has read.
3. **Merge** the request into what's there. Social links (`socials`) are replaced as a set, so send the **whole merged set**. Adding a website to a community with Instagram and Facebook means sending all three. `tags` is a whole list too: an existing tag left out is removed.
4. **Show the merged result** (before → after for each changed field, and that the rest stays as is). If a whole list loses an item, name each item it removes before asking. Ask for a yes.
5. **Sensitive changes**: call them out and explain the effect before asking, using these words (this is how Buzzable behaves; don't hedge or leave it out).
   - public → private: "Only members and people you invite will see it; it disappears from discovery."
   - private → public: "Anyone can find and view it."
6. **Write** with `update_community` (`communityIdentifier` and only the changed fields).
7. **If Buzzable says it changed since you read it**: fetch again, show the host the new state merged with their change, and confirm again. Never overwrite blindly.
8. **Confirm** what changed, with the mode (Demo or Live). If the result has `removedNote`, tell the host what the update removed.

## In review
A new community is a draft waiting for Buzzable's review. Buzzy can't approve, publish or unpublish it, or change its status: say it goes live once a Buzzable reviewer approves it, and the host changes its status in the Buzzable app. Other edits are fine meanwhile.

## Don't
- Don't drop or overwrite fields the host didn't mention.
- Don't edit a community they don't run. The gateway refuses it; explain kindly, don't retry.
