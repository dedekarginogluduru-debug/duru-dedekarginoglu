## Purpose

This file guides AI coding agents working on this repository. Keep instructions concise, work in Turkish where repository content is Turkish, and prefer minimal, reversible edits.

## Big picture

- **Repository type:** small learning/homework repo with plain text notes.
- **Major components:**
  - `README.md` — project root README (very short).
  - `docs/` — plain-text notes and algorithm walkthroughs (e.g. `docs/1.txt`).
- **Architecture & intent:** There is no codebase or build system present; this repo stores study notes (algorithms) in Turkish. Expect edits to be documentation-only unless the user asks to scaffold code.

## Key files to read first

- `README.md` — project summary.
- `docs/1.txt` — canonical example of the format and language used for notes (Turkish, step-by-step lists such as "Adım 1: ...").

## Project-specific conventions (only discoverable patterns)

- Language: use Turkish when updating or adding new documents (files in `docs/` are in Turkish).
- File format: `docs/*.txt` uses short lines, numbered steps with the prefix `Adım N:` and arrays written as `[a, b, c]`. Example from `docs/1.txt`:

  Adım 1: [22, 27, 16, 2, 18, 6]

- Keep plain UTF-8 encoded text files; avoid introducing complex tooling or build configs without explicit user instruction.

## How to make changes

- For documentation fixes or additions: edit files under `docs/` and create a short commit message explaining the change and the file path (e.g. `docs: düzeltme - insertion sort adımlarını güncelledim`).
- If asked to add runnable code, ask the user first whether they want a language scaffold (e.g., `src/` with a `package.json` or `requirements.txt`). Do not add build or CI configs unrequested.

## Tests / build / run (discoverable state)

- There are no test, build, or CI config files in the repository. Do not assume any language/runtime. If you need to run or test code, request permission to add a minimal scaffold and explain the proposed commands.

## Example tasks and how to approach them

- Minor edit (typo / formatting): directly update the relevant `docs/*.txt` file and push a small commit.
- Add a new algorithm note: follow `docs/1.txt` pattern (Turkish, numbered steps starting with `Adım X:`) and include a one-line explanation and steps.

## Integration & external dependencies

- None detected. If a pull request mentions external services or packages, ask the user for credentials or manifests; do not invent integrations.

## When you are uncertain

- Ask the user for clarification. This repo contains human-written study notes — preserve original tone and language (Turkish) and prefer small, reviewable changes.

## Contact / follow-up

- After making changes, request a review and confirm whether to add tests or scaffolding. Example question to include in PR description: "Bu değişiklik sadece dokümantasyon içindir — çalışma zamanı iskeleti eklememi ister misiniz?"
