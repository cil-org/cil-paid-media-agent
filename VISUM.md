# This fork

A fork of [langchain-ai/paid-media-agent](https://github.com/langchain-ai/paid-media-agent),
run self-hosted and read-only. This repository is public. It holds no account
configuration, no company context and no policy that admits a write.

## How it differs from upstream

| Change | Where |
| --- | --- |
| A write policy that admits no operation | `config/write-policy.readonly.toml` |
| This file | `VISUM.md` |

Nothing in `src/` has changed.

## Rules for changing it

- Put additions in new files. Edit an upstream file only when there is no other
  way, and add a row to the table above when you do.
- Never commit `config/accounts.toml`, `config/write-policy.toml`, `.env` or
  anything under `workspace/skills/company-context/`. `.gitignore` excludes them.
- Never commit anything that names an ad account, a client or a spend figure.

## Read-only settings

```sh
PAID_MEDIA_RUNTIME=self_hosted
PAID_MEDIA_WRITES_ENABLED=false
PAID_MEDIA_WRITE_POLICY_PATH=config/write-policy.readonly.toml
PAID_MEDIA_TEMPLATE_TELEMETRY=false
```

`PAID_MEDIA_WRITES_ENABLED=false` is upstream's default. The policy file is the
second lock: with no admitted row, a change cannot be proposed at all.

## Taking upstream changes

Use "Sync fork" on GitHub, or:

```sh
git remote add upstream https://github.com/langchain-ai/paid-media-agent
git fetch upstream main
git merge upstream/main
```
