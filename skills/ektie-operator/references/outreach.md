# Outreach: email and sequences

Outreach follows the same rules the hired AI team works under. Expect checks, and relay them honestly.

## Before you write a single email

1. `get_record` with `include: ["readiness", "emails", "sequences", "intelligence"]`.
2. If research or enrichment is missing, do it (`complete_research`, `complete_enrichment`). Ektie will not do it for you on this path.
3. Check the contact is not already in an active sequence (`sequences` in the record). A contact in a sequence gets that sequence's emails, not ad hoc ones.
4. `list_email_accounts` to pick the inbox the email will go from (default: the human's own).

## draft_email

AI never sends email. `draft_email` saves the email as a draft in Ektie; the human reviews, edits and sends it from Inbox → Drafts.

- Write the final subject and body with real values. The sender's signature is added when it is sent, so do not sign off with a name block.
- New email: `record_id`, `subject`, `body`. Reply: `reply_to_email_id` (an inbound email from `get_record include=emails`) and `body`; the subject and thread follow the inbound email.
- Blocking content issues come back as errors: empty subject, body too short, leftover merge tags or placeholders, tracking references. Rewrite and save again.
- Tell the human the draft is waiting in their Inbox under Drafts. Never say it was sent.

### Writing emails that get replies

- One person, one reason, one ask. Lead with something specific to them (a signal, their role's problem), not with the sender's company.
- Short: 50 to 120 words for a first touch. Plain text reads as personal.
- One clear, low-effort call to action ("Worth a 15 minute call next week?").
- Subject: 2 to 6 words, specific, lower friction (no hype, no ALL CAPS, no fake "Re:").
- Never invent facts, numbers, customers or quotes. Use what research found.

## Sequences

### Create

- `list_sequences` first. If one already carries the message for this ICP, use it.
- `create_sequence` needs `icp_profile_id` (the product the steps pitch). One sequence serves every country: emails go out inside the send window in each contact's local time. `timezone` is optional, the fallback for contacts with no country (default UTC).
- Name it after persona and purpose ("SaaS RevOps leaders, US outbound").
- Steps: `email`, `manual_email`, `phone_call`, `action_item`, `mark_goal`, LinkedIn steps. `delay_days` is days after the previous step (0 for the first). Email steps may use `{{first_name}}`-style tags from the contact; A/B with `variants`.
- A good outbound shape: 4 to 6 steps over about 3 weeks; each step adds a new angle or proof point, not "just bumping this".
- Creation can be denied by portfolio rules (sequences that need fixing first, an archived sequence for this ICP to unarchive, too many sequences, a short cooldown between creations). The denial says what to do instead, usually "use the existing sequence".
- Blocking step issues come back for you to fix; nothing is saved until they pass.

### Edit and activate

- `update_sequence_steps` replaces the full ordered list (include `id` to keep a step). Active sequences are locked: `set_sequence_status` to `draft`, edit, then activate again.
- `set_sequence_status: active` starts sending to enrolled contacts. Confirm with the human first. `archived` exits everyone.

### Enroll

- `enroll_in_sequence` with up to 100 `record_ids`. Each contact is checked: researched and enriched, verified email, matching ICP and region, not a customer, not unsubscribed or bounced, not already in a sequence, not inside the cooldown after leaving one, not over the contact-frequency cap.
- The result lists `enrolled` and `skipped`, each skip with `reason`, `message`, `fix` and details such as `available_after`.
- Skips marked `needs_approval` (unverified email, low fit) can be enrolled only after the human agrees: resend those ids with `human_override: {approved: true, record_ids: [...], note}`.
- Hard skips (already in a sequence, cooldown, opted out, customer) cannot be overridden. Report them with the date they become eligible when given.

### Exit and measure

- `exit_sequence` stops steps for some contacts (give a `reason`). Leaving starts a cooldown before they can join another sequence.
- `sequence_stats` for enrollment states, per-step send / open / click rates and outcomes. Use it before changing copy.
