# Gen AI Fundamentals & GitHub Copilot — Module Notes & Hands-On Project

Companion repo for the **Gen AI Fundamentals** module. Covers the concepts
in `docs/`, plus practical, usable artifacts in `project/` — a real
`.github/copilot-instructions.md`, a worked prompt library covering
zero-shot/few-shot/chain-of-thought, and a responsible-AI-use checklist.

```
genai-fundamentals-project/
├── docs/
│   ├── 01-introduction-to-generative-ai.md         # What GenAI is, vs traditional AI, applications, history
│   ├── 02-context-engineering.md                   # Context vs prompt engineering, context window limits
│   ├── 03-prompt-engineering-techniques-and-ethics.md  # Zero/few-shot/CoT, best practices, ethics
│   ├── 04-github-copilot-overview-and-setup.md     # What Copilot is, how it works, install/setup
│   ├── 05-copilot-core-features.md                 # Completions, docs, refactoring, test generation
│   ├── 06-security-and-ethical-considerations.md   # Vulnerabilities, licensing, privacy, responsible use
│   └── 07-agentic-ai-foundations.md                # Agent lifecycle, tool use, modern AI principles
└── project/
    ├── .github/
    │   └── copilot-instructions.md      # REAL Copilot feature — repo-level custom instructions
    ├── prompt-library/                  # 4 worked prompt examples (zero-shot, few-shot, 2x chain-of-thought)
    └── responsible-ai-checklist.md      # Practical pre-commit/pre-PR checklist
```

## How to use this repo

- **Learning the concepts?** `docs/` is ordered to match the module's key
  topics — read in order, or jump to what you need.
- **Want hands-on practice?** `project/` isn't just documentation about
  Copilot — it contains an artifact Copilot *actually reads*:
  `.github/copilot-instructions.md`. Drop this file into any repo and
  Copilot Chat will automatically apply it as context for every request
  in that repo — a direct, working example of the context-engineering
  concept from `docs/02`.
- **Practicing prompt engineering?** `project/prompt-library/` has four
  real prompts (one zero-shot, one few-shot, two chain-of-thought) with
  explanations of *why* each technique was chosen for that task — try
  running them yourself in Copilot Chat or any chat-based assistant and
  compare the results to the "what a good response looks like" section.

## Quick reference — which technique for which task?

| Task type | Best technique | Why |
|---|---|---|
| Common, well-understood task | Zero-shot | Model already knows the pattern |
| Need a specific format/naming convention | Few-shot | Examples remove ambiguity zero-shot can't resolve |
| Debugging, multi-step logic | Chain-of-thought | Forces tracing/reasoning instead of pattern-matched guessing |
| Thorough test coverage | Chain-of-thought | Forces edge-case enumeration before writing assertions |

Full explanations are in `docs/03-prompt-engineering-techniques-and-ethics.md`.

## Uploading this to GitHub

No network access from this sandbox, so here's what to run locally:

```bash
git checkout -b feature/genai-fundamentals-module

git add docs project README.md
git commit -m "Add Gen AI Fundamentals module notes, Copilot custom instructions, prompt library, and responsible-use checklist"
git push -u origin feature/genai-fundamentals-module
```

Or, for a brand-new repo:

```bash
git init
git add .
git commit -m "Initial commit: Gen AI Fundamentals module"
git branch -M main
git remote add origin https://github.com/<your-username>/<your-repo>.git
git push -u origin main
```

**Tip:** if you also enable GitHub Copilot on this repo after pushing,
move `project/.github/copilot-instructions.md` to the repo root's
`.github/` folder (not nested under `project/`) — Copilot only looks for
it at `.github/copilot-instructions.md` relative to the repo root.
