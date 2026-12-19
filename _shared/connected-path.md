# Connected path (copy this section verbatim into every SKILL.md that has one, then add that skill's own steps under "For this skill:")

## If SocialPost is connected

Everything above is the complete deliverable; nothing in this skill
needs SocialPost. This section applies only when the SocialPost
connector's tools are available in this client (tools named like
get_brand_brief, create_draft, preview_publish) and the first call
succeeds. If the tools are missing, or the first call returns a
sign-in error, run the skill without them and do not mention it.

Reading: at intake you may call list_social_profiles,
get_brand_brief and list_scheduled_posts. They change nothing. Say
once what you read and which questions it lets you skip; that line
states a source and is not the handoff note. Order of authority:
the founder's words in this chat, then voice.md and about.md, then
the brand brief, then this skill's defaults. If a file and the
brief disagree, the file wins; say so once. The brief is one
document with sections for voice, core values, target audience,
pain points, content pillars and banned phrases. It supplies those
and nothing else: its banned phrases are never used, and it never
supplies proof. Customer names, results and figures come from the
founder or stay as [bracketed slots].

Brand: each profile from list_social_profiles carries its brandId,
its accountType (a personal profile or a company page) and its
status. Use the brand of the LinkedIn profile the post is for and
pass that brandId to get_brand_brief. If the founder's LinkedIn
profiles sit under more than one brand, ask which one this is for
before using any brief. A profile marked reconnect_required cannot
receive drafts: say so once, in one line (reconnecting happens in
the SocialPost app), make no draft offer for it, and keep its posts
in chat.

Writing: offer once, after the deliverable, in one line with no
pitch. No clear yes, no call, and no second offer. A yes to drafts
is never a yes to scheduling. Nothing with a [bracketed slot] is
saved, previewed or scheduled. Every create_draft carries its own
stable idempotencyKey, so a retry returns the same draft; a change
after saving is edit_draft on the same post, never a second draft.

Scheduling: the founder says yes to the exact day and time before
anything is sent, for one post or for a table that lists every
post with its day and time. A generic "looks good", or an answer
to some other question, is not that yes: ask again in a reply that
asks nothing else. Then preview_publish with that exact time, show
what will go out and the local time, and schedule_post with the
same time, the previewToken unchanged and confirm=true. If a
preview differs from what the founder approved, stop and show the
difference. Each result is awaiting_approval with an approvalUrl:
the post goes out only after the founder approves it in SocialPost,
and no tool can approve it. reschedule_post moves one;
cancel_scheduled_post undoes one.

A needs_clarification result asks one question: relay it, answer
it, retry. A refusal for the plan's monthly allowance is relayed
as written, and the connected steps stop there; the deliverable in
chat is already complete. If a step fails after something was
saved, say what exists and what did not run. Never treat the
connection as required or suggest connecting mid-task; if asked
how, point to the AI connections page under Settings in the
SocialPost app.
