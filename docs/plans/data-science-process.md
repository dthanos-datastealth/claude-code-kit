# Plan: a data science agent, its skills and its process in the kit

Status: approved 2026-12-25. Progress is in `docs/TRACKER.md`.

## Goal

Work on training, test and verification data, and on model training, gets the same discipline the kit already gives to
code. A data science agent does that work. It starts from authoritative sources and the project's own history, it backs
each recommendation with numbers, and it improves its skills after every piece of work.

## Why

The kit's rules cover code. They do not say how many examples are enough, how to check a data set, or who may decide
that less data is acceptable. Without such a rule, an assistant can put a data question to the user with no research
behind it.

## What gets built

### 1. The agent

File: `plugins/claude-code-kit/agents/data-scientist.md`. It is called as `claude-code-kit:data-scientist`.

- It reads the project file (part 3), the relevant skills and the earlier results before it answers.
- It answers a data question with measured figures from the project's data, published sources with links, a
  recommendation, its cost, and what is still unknown.
- It ships with the list of authoritative sources its skills rest on, each opened and checked. A test fails when a
  skill cites a source the agent does not list.
- It never drops data silently, never changes a sealed set in place, and never tunes on a held-out set.
- It ends each piece of work by deciding each skill change, applied or declined, tied to the evidence that prompted it.

### 2. The skills

Each is `plugins/claude-code-kit/skills/<name>/SKILL.md`.

| Skill | Covers |
|---|---|
| `planning-and-writing-synthetic-data` | Plan, writer prompt, text checks, pilot before scale |
| `reading-and-sealing-synthetic-data` | How many documents to read, sealing, the data set card |
| `synthetic-data-defects` | What to do when a defect is found; no silent drops |
| `paid-generation-steps` | Free check first, spending stop, resuming without paying twice |
| `model-training-runs` | Learning rate source, collapse guard, live checks, judging the result |
| `sizing-training-and-test-data` | How much data is enough, and how to judge a change in counts |

The first five exist as working drafts. They are rewritten without anything specific to one project. The sixth is new.
It is written only from finished research; until that exists, this skill is left out and the other five ship.

### 3. The project file

A project keeps its own facts in `docs/data-science/PROJECT.md`: where its data sets and cards are, which sets are held
out, earlier results and decisions, trusted sources, and spending limits. The kit ships a template at
`docs/data-science-project-template.md`. If a project has no such file, the agent says so and drafts one from what it
finds.

### 4. The process rule

A section "Data science and model development" in `claude/rules/60-kit-workflow.md`, with the same text in the legacy
`claude/CLAUDE.md`:

1. Creating, changing, filtering, labelling, sampling or judging a data set goes through the data science agent. So
   does planning or judging a training run.
2. A data question reaches the user only with measured figures, authoritative sources, a recommendation and its cost.
3. Each sample size, threshold or stop rule names its statistical basis.
4. Each data set change compares counts per class with the previous version and reports every fall to the user.
5. Each piece of work ends with a skill review: what was learned, and which skill changed or why none did. General
   lessons go to the kit by pull request; project facts go to the project file.

Steps: research, plan, small pilot, read the samples, scale, seal with a card, train with a guard, judge on held-out
data, update the skills.

## Choices made

- **Existing plugin, not a new one.** Users get the agent through the normal upgrade, and the installer does not
  change. The cost is that the skill descriptions load for users who do no data work.
- **A section in an existing rules file, not a new file.** The installer and its tests list rule files by name.
- **A written rule in the kit, and a check in the project.** Nothing in the kit stops a session that ignores the rule.
  The skills therefore ask each project for a check that reads the file, refuses a faulty one at the seal, and is asked
  for again at the training launch. The kit says what it must refuse; only the project can write it.

## Files

| File | Change |
|---|---|
| `plugins/claude-code-kit/agents/data-scientist.md` | New |
| `plugins/claude-code-kit/skills/*/SKILL.md` | Five or six new |
| `plugins/claude-code-kit/.claude-plugin/plugin.json` | Version and description |
| `claude/rules/60-kit-workflow.md`, `claude/CLAUDE.md` | New section |
| `claude/CLAUDE.md.manifest.json` | Entry for the new heading (a test requires every shipped heading to be listed) |
| `docs/data-science-project-template.md` | New |
| `docs/tools/claude-code-kit.md`, `docs/workflow.md`, `README.md`, `CHANGELOG.md` | Describe the agent, skills and rule |
| `tests/test_kit_marketplace.py` | Expected skills; new agent checks |
| `docs/TRACKER.md` | Progress and findings |

## Order of work

1. Tests first: the expected skills are present, the agent file has a name and description, each skill the agent names
   exists, and both copies of the rule carry the same text. Confirm they fail for that reason.
2. Check in a real session how a plugin agent names plugin skills in its `skills` field. The official documentation
   does not say. If preloading does not work, the agent's text tells it to load each skill by name.
3. Write the skills, the agent, the template, the rule section and the docs.
4. Run the full test suite and every lint, including the one that refuses private names.
5. Load the plugin in a real session, give the agent a small data question, and confirm it reads the project file,
   uses the skills and answers in the required form.
6. One verification review and one optimization review of the same revision, then fixes.
7. Push the branch, wait for green checks, open a pull request against `main`.

## Risks

- **The repository is public.** Text from private projects must not reach it. The lint catches known names only, so
  the final text is also read in full before the push.
- **The rule text loads in every session.** The section stays under 40 lines, and the detail lives in the skills.

## Sources

- Plugin folders and agent naming: https://code.claude.com/docs/en/plugins-reference and
  https://code.claude.com/docs/en/sub-agents. A plugin's `agents/` folder is scanned by default. Plugin agents ignore
  the `hooks`, `mcpServers` and `permissionMode` fields.
- Constraints in this repository: `tests/test_kit_marketplace.py`, `scripts/lint-plugin-skill-layout.py`,
  `tests/test_kit_rules.py`, `CONTRIBUTING.md`.
