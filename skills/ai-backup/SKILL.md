---
name: ai-backup
description: Use when the user asks to back up, export, or hand over what the AI remembers about them, including their definition, people and relationships, rules, writing style with good and bad examples, ongoing work, prompts, skills, account roles, copied work assets, subscriptions, decisions, restore priority, change log, validity and next-review dates, per-asset SHA-256 hashes, and a separate SHA-256 integrity file, so a new AI can continue without starting over. Exclude passwords, verification codes, private identifiers, personal photos, and originals the user marked for their own use only.
---

# AI Backup

Create one handover file that lets a new AI continue the user's work.

This is a snapshot, not automatic or periodic sync: each backup reflects only the moment the user asked for it. Nothing runs on a schedule, and later changes are included only when the user asks for a new backup.

The backup file itself is sensitive. It gathers rules, relationships, subscription costs, and account roles in one place. Keep it private by default, never put it in a public repository, and encrypt it before any cloud upload.

## Protect the backup

- Split storage by sensitivity. The full backup stays on the user's own device or encrypted storage. Only the handover backup, with sensitive sections removed or generalized, travels to another AI or person. Never send the full backup through chat, email, or a shared link.
- Encrypt before any cloud upload with a password-protected archive (for example 7-Zip AES-256) or an encrypted vault the user already uses. The password never goes in the same place as the file, and never in chat. Tell the user plainly: lose the password and the backup is gone.
- Keep at most the two newest full backups. Older ones are deleted only by the user's decision, after the newest is verified.

## When to use

- The user asks for a backup, export, handover, or a dated definition of themselves.
- The user is changing AI, account, or device and wants rules, memory, style, and prompts to move together.
- The user asks what the AI remembers and wants it saved as a file.

Do not use this for deleting memory, exporting raw chat transcripts, or collecting credentials.

## Collect

Before collecting, ask which backup type the user wants, explaining the difference in plain words:

- Full backup: for the user to keep privately and restore as completely as possible. Includes sensitive sections such as people and relationships, subscription costs, account revenue roles, client or customer details, and exact locations.
- Handover backup: for giving to another AI or person. Excludes or generalizes those sensitive sections so the receiver can continue the work without seeing private details.

If the user chooses a handover backup, ask whether any sensitive section should still be included. Passwords, verification codes, API keys, government IDs, and bank or card numbers are never included in either type, even if the user asks.

Read the user's saved memory and relevant work files before writing. Include only what helps the next AI continue.

1. User definition: who they are, what they are building, and how they like to work.
2. People and relationships (sensitive, opt-in): frequently mentioned people and groups, confirmed relationships only, and unconfirmed relationships marked as unconfirmed. Include only when the user wants it, and flag it prominently in the pre-handover checklist.
3. Rules and prohibitions: approval points, cost limits, privacy rules, and actions that must never happen without confirmation.
4. Writing style and voice: sentence length, tone, structure, and newly written good and bad examples that show the method without copying an actual post.
5. Ongoing work and decisions: active projects, parked choices, deadlines, and what must not be resumed without the user reopening it.
6. Prompts and work instructions: exact reusable wording when available, otherwise the purpose and where the original lives.
7. Skills: name, purpose, and file location for each custom skill.
8. Account roles (sensitive, opt-in): what each account or channel is for and where revenue or approval happens. Include revenue roles only when the user wants it, and flag it prominently in the pre-handover checklist.
9. Work assets: images, videos, character sheets, games, and key documents. Before copying, show the user the file list and total size and get confirmation, so large or sensitive files are not swept in. Then copy the originals into a dated asset bundle folder and list every copied file in the backup.
10. Subscriptions and services (sensitive, opt-in): what is active, what it costs, and when it renews or expires. Include costs only when the user wants it, and flag it prominently in the pre-handover checklist.
11. Decision log: what was decided, what is still undecided, and what must not be resumed unless the user reopens it.
12. Change log: what changed since the previous backup version.

## Freshness, conflict, and duplication checks

Before finalizing, audit the draft and every copied asset:

- Search for stale or conflicting facts, especially prices, package contents, account roles, deadlines, active-versus-held projects, and decisions that supersede older documents. When sources conflict, keep the latest user-confirmed decision in the backup, fix or clearly mark the older asset, and note the conflict in the change log.
- Search the backup and copied text assets for secret-like values and private identifiers, including passwords, verification codes, API keys, tokens, private keys, government IDs, bank or card numbers, and exact home addresses. Mentions of these words in safety rules are fine; actual values are not. Remove any value found and re-check.
- Reduce duplication: state each rule, role, and decision once in its main section. Elsewhere, keep only a short pointer or the part that changes behavior in that context. Do not repeat the same paragraph across user definition, rules, account roles, and decision log.
- Add a validity period and next-review date. Prices, schedules, account states, and platform terms must be rechecked at handover time and after the validity date; treat them as expired until rechecked.

## Exclude

- Passwords, verification codes, API keys, tokens, and private keys.
- Government IDs, bank account numbers, card details, and exact home address.
- Personal photos and originals the user marked for their own use only. Record existence and location only when that helps continuity.
- Guessed facts. Mark uncertain items as unconfirmed instead of presenting them as settled.

## Output

- Save one Markdown file with a dated, versioned name. Never overwrite a previous backup or its asset bundle: each run creates new files, and old backups stay untouched until the new one is verified. Only the user decides when old backups are deleted.
- Put the backup date, version, source files, validity period, and next-review date at the top. State that prices, schedules, account states, and platform terms must be rechecked at handover time.
- Put restore priority near the front: the exact order a new AI should read the sections.
- Include a change log for this version.
- Start with a short instruction the user can paste into a new AI chat.
- Keep each section short enough to scan, with enough context to act.
- Note where the backup should be stored. State plainly that the backup is sensitive, must stay private by default, must never go in a public repository, and needs encryption before any cloud upload.
- End with a restore test the user can paste into the new AI. It must check more than memory: the three most important rules, what is currently being worked on, one thing that must never be resumed without the user reopening it, and one approval point. A wrong or invented answer means the handover is not complete; fix the backup section that failed and test again.
- End with a checklist of what the user should verify before handing the file to another AI. Put sensitive sections (people and relationships, subscription costs, account revenue roles) at the top of that checklist so the user sees them first and can remove them before handover.
- Copy this ai-backup skill and the user's core custom skills into the asset bundle when possible. Before copying any skill, check it for secrets, private originals, personal rules, and prompt originals the user marked for their own use only; exclude any skill that contains them.
- Create a per-asset SHA-256 list inside the asset bundle covering every copied asset except the hash list itself, and record its location in the backup.
- After the backup file is final, calculate its SHA-256 and save it in a separate `.sha256` file beside the backup. Never put the backup file's own hash inside itself, because editing the file changes the hash.
- Tell the user where the backup file, asset bundle, and hash file were saved, how many asset files were copied, and what was excluded.

## Approval points

- Ask before sending the backup to another person, service, or AI.
- Ask before uploading it to cloud storage or a public repository.
- Never include a secret just because the user asks for a complete backup. Explain the exclusion and offer a secure storage route instead.
