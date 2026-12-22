# GitHub issue triage

This Codex skill turns a public GitHub bug report into a summary, missing information, suggested reproduction steps and a test plan. It works from supplied text and needs no extra packages.

## Try the example without installing

Open this folder in Codex and give it the following prompt.

> Read SKILL.md and follow it using only examples/input.md as the report. Return the triage in chat. Leave files and GitHub unchanged.

Compare the answer with [the sample triage](examples/output.md). Check whether it preserves the counts, attributes both attempts to the reporter and leaves the cache theory unconfirmed. Wording can vary.

## Install for repeated use

Create one of these folders and copy [SKILL.md](SKILL.md) and [LICENSE](LICENSE) directly into it.

- Across projects — `~/.agents/skills/github-issue-triage-skill/`
- In one repository — `.agents/skills/github-issue-triage-skill/` at its root

## Invoke the skill

In Codex CLI or the IDE extension, use the full prompt below. In the ChatGPT desktop app, select `github-issue-triage-skill` with `@` and skip the first line. Without installation, open this folder in Codex and replace the first line with `Read and follow SKILL.md.` See the [OpenAI skills guide](https://learn.chatgpt.com/docs/build-skills).

## Paste a public bug report

Replace the brackets in chat. Leave [the sample file](examples/input.md) unchanged. Remove tokens, personal details, private links and sensitive log entries. Preserve versions, counts and uncertainty. A URL alone is insufficient.

```text
$github-issue-triage-skill
Triage this public bug report. Reply in chat only.

Title — [Issue title]
Reporter — [Sanitized issue body]
Commenter — [Relevant sanitized comment, if any]
```

Follow the [public issue checklist](VALIDATION.md) to judge the draft. The proposed test plan describes future work. This skill does not investigate the code, verify the bug or post a reply.

## License

[MIT License](LICENSE) · Copyright (c) 2026 mahedi0018

Open-source publication alone does not guarantee eligibility for Codex for OSS.
