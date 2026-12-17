# Repository Structure

This document explains the intended organization of VPS Deployment Playbook.

```text
.
├── .github/          # Issue templates, pull request template, CI workflows
├── architectures/    # Architecture diagrams and reference designs
├── configs/          # Reviewed example configuration files
├── docs/             # Ordered learning paths and deployment guides
├── examples/         # Small, runnable reference applications and deployment examples
├── resources/        # Checklists, command references, and external learning resources
├── scripts/          # Reviewed helper scripts with usage and safety notes
├── README.md         # Project entry point
├── CONTRIBUTING.md   # Contribution process and documentation standards
├── SECURITY.md       # Security reporting and reader safety guidance
├── CODE_OF_CONDUCT.md
├── LICENSE
└── CHANGELOG.md
```

## Organization rules

- Number learning-path directories to communicate the recommended sequence.
- Keep each guide focused on one topic.
- Put reusable sample configuration in `configs/`; link to it from the relevant guide.
- Put complete, small reference applications in `examples/`.
- Put architecture diagrams in `architectures/diagrams/` and explain their assumptions.
- Every script must include a description, prerequisites, usage, expected behavior, and safety warnings.
- Do not store real secrets, private keys, production database dumps, or private server configuration.
- Avoid duplicating the same instructions across guides; link to the canonical guide instead.

## Adding a new learning path

Use the next available number, add a `README.md` with the learning order, and update the root README table of contents and repository tree.
