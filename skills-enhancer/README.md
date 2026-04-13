# skills-enhancer

A skill set for diagnosing, refining, and constructing Claude prompts and skills. Thanks to the person who made a [great prompt tip](https://x.com/heyrimsha/status/2035995393545343159).

## Contents

| Skill | Purpose | When to use |
|---|---|---|
| `prompt-stress-test` | Break prompts on purpose with adversarial inputs | Before shipping — find failure points |
| `prompt-reliability-score` | Score a prompt across 5 reliability dimensions | Pre-launch readiness audit |
| `prompt-refinement` | Rewrite existing prompts (4 modes: failure repair, constraint tightening, format locking, bloat removal) | Fixing a known-broken prompt |
| `skill-construction` | Build new skills or expand existing ones (3 modes: greenfield, expansion, feedback loop) | New skill architecture |

## Typical workflow

```
prompt-stress-test  →  prompt-refinement  →  prompt-reliability-score  →  ship
                              ↑                                             │
                              └───────────────  (iterate if <7) ────────────┘
```

For new skills: `skill-construction` → `prompt-stress-test` → `prompt-reliability-score` → ship.

## Installation

### Claude / ChatGPT web

1. Download zip file on top right pane named `Code`.
2. Unzip downloaded file.
3. zip each folders in `skills-enhancer`.
4. Enter Claude or ChatGPT web site
5. tap customize / skills
6. Skill upload from file
7. upload zip file one by one.
8. done. enjoy your prompt skills!

### Local Universial (Claude Code, Codex, etc.)

```bash
npx skills add composite/enhanced-skills/tree/main/skills-enhancer
```

## Design notes

- Every skill has a narrow, explicit trigger in its `description` frontmatter to minimize cross-firing on team deployments.
- `prompt-refinement` and `skill-construction` use internal modes rather than separate skills to keep the trigger surface clean — the skill asks which mode applies when unclear.
- Output formats are locked per skill to eliminate drift across team members.
