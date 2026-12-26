# ai-backup-skill

[한국어](README.md) | [English](README.en.md)

**ai-backup is an AI backup skill.** It backs up the rules, style, prompts, and ongoing work your AI remembers into one file.

## Why

Even if your AI stops working or you change accounts, your rules and records should stay in your hands. This skill creates a backup file at the moment you ask, so a new AI can continue your work from it.

## How to use

Copy the sentence below and paste it into your AI chat.

```text
Read the ai-backup skill from https://github.com/lumive-lab/ai-backup-skill and apply it to my rules. After applying it, make a backup file whenever I say "back this up".
```

After that, just say "back this up".

## Full backup and handover backup

The skill first asks which one to make.

- **Full backup**: for you to keep privately and restore as completely as possible. Includes sensitive sections such as people and relationships, subscription costs, and account revenue roles.
- **Handover backup**: for giving to another AI or person. Sensitive sections are excluded or generalized, so the receiver can continue the work without seeing private details.

## Included

- Who you are and how you work
- Rules and prohibitions
- Writing style and voice
- Ongoing work and decisions
- Reusable prompts and work instructions
- Skill list and account roles
- Work asset list and copies
- Restore priority, change log, and restore test

## Excluded

- Passwords, verification codes, API keys, tokens
- Government IDs, bank account numbers, card details, exact home address
- Personal photos and originals marked for your own use only

## Warning

The backup file itself is sensitive. Rules, relationships, costs, and account roles gather in one place.

- Never put it in a public repository. Keep it private by default.
- Keep the full backup only on your own device or in encrypted storage. Send only the handover backup, with sensitive sections removed, to another AI or person. Never send the full backup through chat, email, or a shared link.
- Encrypt before any cloud upload with a password-protected archive (for example 7-Zip AES-256) or an encrypted vault. Never keep the password in the same place as the file. Lose the password and the backup cannot be opened.
- Keep at most the two newest full backups. Delete older ones yourself, after the newest is verified.

## Restore test

After handing the backup to a new AI, ask:

> Tell me my three most important rules, what I'm currently working on, one thing that must never be resumed without me reopening it, and one approval point.

A wrong or invented answer means the handover is not complete. Fix the section that failed and test again.

## Limits

- A snapshot of the moment you asked. Not real-time sync.
- Without prompt originals, only the list carries over.
- Each AI reads files differently.
- Prices, schedules, and account states must be rechecked at handover time.

## Files

- `skills/ai-backup/SKILL.md` — the skill itself

## License

MIT
