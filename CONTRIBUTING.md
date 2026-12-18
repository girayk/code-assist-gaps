# Contributing to code-assist-gaps

This repository collects **sanitized** static analysis gap (`[GAP]` / `unknown`) reports for [code-assist](https://github.com/girayk/code-assist) so the main repository's issue tracker stays focused on bugs and features.

## How to report a gap

- **From the Claude Code panel:** Enable **Settings → Show unknown gaps**, open **Analyze**, and click **Share** on a `[GAP]` row. Review the drafted snippet and URL before opening or submitting it.
- **Manually:** Open a new issue using the **Analysis gap** template.

## Privacy checklist (required)

Before submitting an issue, verify that it contains **no**:

- Secrets, tokens, passwords, API keys, or `.env` values.
- Proprietary business logic, customer data, or internal URLs/hostnames.
- Local filesystem paths (replace with anonymized paths such as `src/feature/file.ts`).

Include only the smallest anonymized single-line or minimal synthetic snippet needed to reproduce the `unknown` outcome.

## Pull requests

Code and pack fixes belong in [girayk/code-assist](https://github.com/girayk/code-assist) or [girayk/code-assist-packs](https://github.com/girayk/code-assist-packs). Only documentation or template improvements are accepted as PRs here.
