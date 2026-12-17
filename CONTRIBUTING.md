# Contributing

Thank you for helping make VPS Deployment Playbook more accurate, practical, and welcoming. Contributions from beginners and experienced engineers are both valuable.

## Ways to contribute

- Fix a typo, unclear sentence, broken link, or incorrect command.
- Test an existing guide on a clean server and report the exact environment.
- Add a missing verification or troubleshooting step.
- Write a new provider, operating-system, database, or application guide.
- Improve architecture diagrams or explain a complex concept.
- Review a pull request and provide constructive feedback.

## Before you start

1. Search existing issues and pull requests to avoid duplicate work.
2. For a substantial change, open an issue or discussion first.
3. Read the whole guide you intend to change.
4. Never test risky commands on a server you do not own or have explicit permission to administer.
5. Do not include credentials, private keys, tokens, real customer data, or private infrastructure details.

## Documentation requirements

Every new or substantially revised technical guide should include:

- A clear title and purpose.
- Scope, assumptions, and tested versions.
- Prerequisites.
- Ordered steps.
- The execution location for every command: local machine, VPS, or provider dashboard.
- An explanation of non-obvious commands and configuration.
- Expected output or observable success criteria.
- A verification step.
- Troubleshooting guidance.
- Security, backup, and rollback notes where applicable.
- References to authoritative documentation.

Commands must be complete and copyable. Use placeholders such as `YOUR_SERVER_IP`, `YOUR_DOMAIN`, and `YOUR_USERNAME`; explain how readers replace them. Never use a real password, token, private key, or production secret in an example.

Do not describe a command as safe for every environment if it can change firewall rules, SSH access, disk contents, users, permissions, or production services. Explain its impact and provide a recovery path.

## Guide template

Use this structure for new guides where it fits:

```markdown
# Guide title

## Purpose
What this guide accomplishes.

## Scope and assumptions
OS, versions, provider notes, and limitations.

## Prerequisites
Required access, tools, and knowledge.

## Step 1 — ...
**Run on:** VPS

```bash
# Command
```

**What it does:** Explain the command.

**Expected result:** Describe successful output.

**Verify:** Show how to confirm success.

## Troubleshooting
Common errors and safe diagnostics.

## Security and recovery
Relevant risks, backups, and rollback steps.

## References
- Official documentation links
```

## Branch and commit conventions

Create a focused branch from the default branch:

```bash
git switch main
git pull --ff-only
git switch -c docs/add-ssh-key-guide
```

Suggested branch prefixes:

- `docs/` — documentation changes.
- `fix/` — corrections.
- `feat/` — new examples, scripts, or capabilities.
- `test/` — validation and test improvements.
- `chore/` — maintenance work.

Use clear commit messages, for example:

```text
docs: add SSH key authentication guide
fix: correct Ubuntu package command
test: validate Nginx example on Ubuntu 24.04
```

## Pull request process

1. Keep each pull request focused on one topic.
2. Explain what changed and why.
3. List the OS and versions used to test commands.
4. Include verification results and relevant limitations.
5. Run the available Markdown, link, and script checks.
6. Review your diff for secrets, personal data, accidental deletions, and unrelated formatting.
7. Link the issue if the pull request resolves one.

A maintainer may request changes, additional testing, or clarification before merging. Do not assume a guide is production-safe solely because it has been merged.

## Testing checklist

Before submitting, check the items that apply:

- [ ] Commands were reviewed for accuracy.
- [ ] Tested environment and versions are stated.
- [ ] Commands identify where they should run.
- [ ] Placeholders are explained.
- [ ] Expected results and verification steps are included.
- [ ] Risky actions include warnings and recovery guidance.
- [ ] No secrets or private infrastructure details are present.
- [ ] Links work and point to relevant documentation.
- [ ] The change follows the existing folder and naming conventions.

If you cannot test a command, say so clearly in the pull request. Honest limitations are better than claiming unperformed tests.

## Code of conduct

By participating, you agree to follow [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md). Be respectful, assume good intent, and focus reviews on the work rather than the contributor.

Thank you for contributing!
