# GitHub issue triage

This skill turns a public GitHub bug report into a summary, missing information, suggested reproduction steps and a test plan. It works from supplied text in Codex or Claude Code and needs no extra packages.

## Try the example without installing

Open this folder in Codex and give it the following prompt.

> Read examples/input.md first. Then read SKILL.md and follow its instructions using the report already in context. Return the triage in chat. Leave files and GitHub unchanged.

Compare the answer with [the sample triage](examples/output.md). Check whether it preserves the counts, attributes both attempts to the reporter and leaves the cache theory unconfirmed. Wording can vary.

## Install for repeated use

Choose one folder for your tool and scope. Create it if needed and copy [SKILL.md](SKILL.md) and [LICENSE](LICENSE) directly into it.

| Tool | One project (relative to its root) | All projects on this machine |
| --- | --- | --- |
| Codex | `.agents/skills/github-issue-triage-skill/` | `~/.agents/skills/github-issue-triage-skill/` |
| Claude Code | `.claude/skills/github-issue-triage-skill/` | `~/.claude/skills/github-issue-triage-skill/` |

## Invoke the skill

### Codex

In Codex CLI or the IDE extension, use the full prompt below. In the ChatGPT desktop app, select `github-issue-triage-skill` with `@` and skip the first line. Without installation, open this folder in Codex and replace the first line with `Read and follow SKILL.md.` See the [OpenAI skills guide](https://learn.chatgpt.com/docs/build-skills).

### Claude Code

Open the project in Claude Code. Replace the first line of the prompt below with `/github-issue-triage-skill`. Send the slash command and sanitized report together in one message. See the [Claude Code skills guide](https://code.claude.com/docs/en/skills).

## Paste a public bug report

Replace the brackets in chat. Leave [the sample file](examples/input.md) unchanged. Remove tokens, personal details, private links and sensitive log entries. Preserve versions, counts and uncertainty. A URL alone is insufficient.

```text
$github-issue-triage-skill
Triage this public bug report. Reply in chat only.

Title — [Issue title]
Reporter — [Sanitized issue body]
Commenter — [Relevant sanitized comment, if any]
```

Use the [validation results and checklist](VALIDATION.md) to review the draft. The proposed test plan describes future work. This skill does not investigate the code, verify the bug or post a reply.

## Claude Code compatibility

We tested Claude Code 2.1.332 with `DeepSeek-V4.1-Flash` using a custom model profile. Only the `Skill` tool was enabled. We did not test Anthropic Claude models or unrestricted tool access.

### Original evaluation (13 sessions)

Three of five initial cases passed and two partially passed. Eight targeted reruns brought the total to 13 sessions. Claude Code blocked one attempt to reread `SKILL.md`.

Only the VS Code and conflicting-comments cases ran on the final revision of this evaluation. Both drafts proposed consistent trial counts. The VS Code draft said both Ctrl-drag sequences gave the same result while asking whether they differed.

### Synthetic Ctrl-drag follow-up (3 sessions)

We used the same synthetic report in three fresh sessions. The baseline and first revision partially passed. The second revision passed the consistency checks. The draft kept the two accounts separate, left the reporter's choices and outcomes unknown and proposed three trials with consistent dialog choices.

The original contradiction was absent from the synthetic baseline. We did not rerun the VS Code case, so we cannot confirm the contradiction is resolved. The draft assumed that dragging without Ctrl would show a prompt and move the file on confirmation. A maintainer still needs to verify that behavior. We reviewed drafts only. No proposed trials ran.

## License

[MIT License](LICENSE) · Copyright (c) 2026 mahedi0018

Open-source publication alone does not guarantee eligibility for Codex for OSS.
