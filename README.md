# SDS Slack Bot

A collaborative project to design and build a Slack bot for SDS (School of Design and Science).

## About This Project

This repository serves two purposes:

1. **The Bot**: Design and implement a useful Slack bot for the SDS community
2. **The Process**: Experiment with AI-assisted collaborative specification development

We're intentionally starting with discussion and specification *before* code. The goal is to figure out:
- What the bot should actually do (user needs, workflows)
- How to collaboratively develop specifications using AI tools
- A repeatable process for spec-driven development

## Current Status

**Phase: Discovery & Specification**

We're gathering requirements and discussing what this bot should do before writing any code.

## How to Participate

### 1. Join the Discussion

Use [GitHub Discussions](../../discussions) to:
- Propose features or capabilities
- Share use cases and workflows you'd like the bot to support
- Discuss technical approaches
- Ask questions

### 2. Review the Spec

The evolving specification lives in [`/spec`](./spec/). As discussions converge, we'll document decisions there.

### 3. Propose Changes

For concrete spec changes, open a PR against the spec documents. This creates a focused review process.

## Spec Development Approach

We're using a layered approach to specification:

```
1. VISION.md       - Why does this bot exist? What's the north star?
2. USE-CASES.md    - Concrete scenarios and user stories
3. CAPABILITIES.md - What the bot can do (features)
4. ARCHITECTURE.md - How it's built (technical decisions)
5. API.md          - Interface contracts and commands
```

Each layer builds on the previous. We start at vision and work down.

## AI-Assisted Collaboration

This project experiments with using AI tools (like Amplifier/Claude) to:
- Synthesize discussion threads into coherent specs
- Generate draft proposals from requirements
- Review specs for consistency and gaps
- Facilitate async collaboration across time zones

The meta-goal: **develop a workflow others can reuse**.

## Repository Structure

```
sds-slack-bot/
├── README.md           # This file
├── CONTRIBUTING.md     # How to contribute to the spec
├── spec/               # The specification documents
│   ├── VISION.md       # Project vision and goals
│   ├── USE-CASES.md    # User stories and scenarios
│   ├── CAPABILITIES.md # Feature descriptions
│   └── DECISIONS.md    # Architectural decision records
├── discussions/        # Templates for structured discussions
└── .github/
    └── ISSUE_TEMPLATE/ # Templates for proposals
```

## Getting Started

1. **Read the Vision**: Start with [`spec/VISION.md`](./spec/VISION.md) to understand our goals
2. **Check Discussions**: See what's being discussed in [Discussions](../../discussions)
3. **Share Your Ideas**: Open a discussion or comment on existing threads
4. **Propose Concretely**: Once ideas are refined, submit spec PRs

## License

TBD (will be decided as part of the spec process)

---

*This project is an experiment in collaborative, AI-assisted specification development.*
