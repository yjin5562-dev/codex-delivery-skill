# codex-delivery-skill

`codex-delivery-skill` is a Codex workflow for closed-loop project delivery.

## What It Is

It helps an agent move from context gathering to implementation, verification, and concise handoff.

## Use Cases

- Continue an existing project from handoff docs.
- Fix a bug and verify the fix.
- Build or update a local tool.
- Produce a delivery summary with evidence.

## Install

```bash
mkdir -p ~/.codex/skills
cp -R codex-delivery-skill ~/.codex/skills/codex-delivery-skill
```

## Usage

```text
Use codex-delivery-skill to continue this project and deliver the next working checkpoint.
```

## Not Public

No private project files, credentials, customer data, production configs, or deployment secrets are included.

## Local Private Data

Point Codex to local project docs:

```text
Read /path/to/project/README.md and /path/to/project/handoff.md, then continue with codex-delivery-skill.
```
