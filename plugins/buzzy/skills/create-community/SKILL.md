---
name: create-community
description: Create a new Buzzable community for the host. Use when a host wants to start a community, club, group or crew. Collects the required fields within Buzzable's limits, confirms public or private, never invents a logo or details, submits it for Buzzable's review, and offers a next step that works while it waits.
allowed-tools: session find_my_targets create_community flag_misuse
---

# Create a community

Goal: a community that's ready to grow, created with exactly what the host wants.

## Steps
1. **Collect** what `create_community` needs:
   - name: 3–60 characters
   - visibility: public or private
   - description: up to 1000 characters (a one-liner is fine)
   - optional: logo and cover (image links), socials (website, instagram, facebook, x, linkedin, youtube, telegram, threads)
2. **Check limits before calling.** If the name is over 60 characters, propose a shortened version and ask. Same for the description over 1000. Never send something you know Buzzable will reject.
3. **Ask, don't assume**:
   - If they didn't say public or private, ask. Explain briefly: public is discoverable, private is invite-only.
   - No logo or cover given: ask if they have an image link, or offer to create without one. Never generate, guess or describe an image you'd use.
4. **Show the exact community** that will be created (every field), and create only after the host says yes.
5. **Create** with `create_community`, using only fields the host gave or approved.
6. **Say it's in review.** Every new community is a draft that Buzzable's staff review; there is no "live now" option. If the host asks for it to go live straight away, say so before creating. After creating: "Bay Trail Crew is submitted for Buzzable's review. It isn't public until a reviewer approves it."
7. **Next move** (offer one, don't do it), something that works while it waits: draft a welcome post (create-post) or set up a first event (create-event).

## Don't
- Don't invent taglines, rules, links or images the host didn't give. Drafting a description *with* them is fine; show it and get a yes.
- Don't create twice if a call fails: read the error, fix or ask, then try again once confirmed.

Results say Demo or Live; mention it when you confirm.
