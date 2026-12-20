# ai-backup-skill — AI Backup Skill

[한국어](README.md) | [English](README.en.md)

**ai-backup is an AI backup skill.** It backs up what your AI remembers about you — rules, style, prompts, and ongoing work — into one file.

## Why

If an AI gets blocked or you switch accounts, your rules and records should stay in your hands. This skill creates a backup file, as of the moment you ask for it, that you can hand to a new AI so it can continue your work.

## How to use

Copy this sentence and paste it into your own AI chat:

> Read the skills/ai-backup/SKILL.md file in the github.com/lumive-lab/ai-backup-skill repository and save it as the ai-backup skill.

After that, just say "back me up" whenever you want a backup.

## Full backup vs. handover backup

The skill first asks which type you want, explaining the difference in plain words.

- **Full backup**: for you to keep privately and restore as completely as possible. Includes sensitive sections such as people and relationships, subscription costs, and account revenue roles.
- **Handover backup**: for giving to another AI or person. Excludes or generalizes those sensitive sections, so the receiver can continue the work without seeing private details.

## What is included

- A definition of you and how you like to work
- Rules and prohibitions
- Writing style and voice
- Ongoing work and decisions
- Frequently used prompts and work instructions
- Skill list and account roles
- Work asset list and copies
- Restore priority, change log, and a restore test

## What is excluded

- Passwords, verification codes, API keys, and tokens
- Government IDs, bank account numbers, card details, and exact home address
- Personal photos and originals you marked for your own use only

## Warning

The backup file itself is sensitive: it gathers rules, relationships, costs, and account roles in one place. Never put it in a public repository. Keep it private by default, and encrypt it before any cloud upload.

## Restore test

After handing the backup file to a new AI, ask:

> Tell me my three most important rules and what I'm currently working on.

If it read the file properly, it should be able to state your three most important rules and your current active work.

## Limitations

- It is a snapshot of the moment you asked, not real-time sync.
- If prompt originals do not exist, only a list carries over.
- Different AIs may read files differently.
- Prices, schedules, and account states must be rechecked at handover time.

## License

MIT
