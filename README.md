# ZZ STUDIOS — AI Filmmaking Skills

A community-oriented collection of reusable Claude Agent Skills for independent AI filmmakers.

**Status:** Early draft; seeking review and real-world testing.  
**Project:** ZZ STUDIOS  
**License:** MIT

## What this project is

This repository provides practical, reusable workflows for AI-assisted film development. The initial collection focuses on:

1. **Story development** — loglines, premises, character arcs, beat sheets and screenplay outlines.
2. **Cinematic shot planning** — shot lists, camera language, visual continuity and sound intentions.
3. **Video prompt design** — structured prompts for subject, action, camera, environment, lighting, timing and continuity.

These skills are workflow aids, not guarantees of a particular result. Review outputs, verify factual details, and follow the terms and safety rules of the tools you use.

## Repository structure

```text
skills/
  story-development/SKILL.md
  cinematic-shot-planning/SKILL.md
  video-prompt-design/SKILL.md
README.md
CONTRIBUTING.md
CHANGELOG.md
LICENSE
```

## Install

For Claude Code, copy the chosen skill folder into your project's `.claude/skills/` directory. For example:

```text
your-project/
└── .claude/
    └── skills/
        └── story-development/
            └── SKILL.md
```

For Claude.ai, follow the current custom Skills upload instructions in Claude Help Center. Upload the skill folder as a ZIP if the interface requests it.

## Quick examples

- "Develop this idea into a short-film premise and a three-act outline." — `story-development`
- "Turn this scene into a production-ready shot list with continuity notes." — `cinematic-shot-planning`
- "Write a concise video-generation prompt while preserving the character and action." — `video-prompt-design`

## Principles

- Keep instructions practical, specific and reusable.
- Do not claim a workflow has been tested unless it has been tested and documented.
- Do not include copyrighted scripts, private prompts, or proprietary material belonging to others.
- Prefer model-agnostic guidance; add model-specific notes only when verified.
- Welcome issues, examples, corrections and pull requests.

## Roadmap

- Test each skill on representative film-development tasks.
- Add anonymized before/after examples with permission.
- Gather feedback from independent filmmakers.
- Improve documentation and add translations with community review.

See [CONTRIBUTING.md](CONTRIBUTING.md) for contribution guidance.
