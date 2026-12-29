# Changelog

All notable changes to this kit are documented here.
Format: Keep a Changelog.

**Three version numbers live in this repo and they move independently.** That
is not an accident, but it does surprise people, so:

| What | Scheme | Example | Means |
|---|---|---|---|
| Repo tags | `vMAJOR.MINOR` | `v0.9` | A marked point in the repo's history — usually a release boundary or a pre-promote snapshot |
| Kit plugin | semver, in `plugins/claude-code-kit/.claude-plugin/plugin.json` | `1.1.0` | The version Claude Code sees for the `claude-code-kit` plugin. Bumped when the plugin's own skills change; the `-rc.N` suffix is dropped on promote to `main` |
| Doc-only edits | untagged | — | Rule and documentation changes that do not alter the `install.sh` contract |

The repo tag being lower than the plugin version (`v0.9` against plugin
`1.1.0`) is expected and does not mean the kit is pre-1.0 — they count
different things.

Earlier tags used a `vYYYY.MM.DD` date scheme (`v2026.05.27`). That is
retired; existing tags are left alone rather than rewritten.

## [Unreleased]

### Added
- Project website at <https://dthanos-datastealth.github.io/claude-code-kit/>:
  the demo video, the install commands, the seven principles, the ten-step
  loop and every tool doc. `scripts/build-site.py` generates it from
  `docs/` and the README's Quick install block at deploy time and refuses to
  build if any of them cannot be read; `.github/workflows/pages.yml` deploys it.
- The `site-media` tag and release store the website's demo video; the
  Pages deploy copies it into the site so it is served as `video/mp4`. The
  tag is not a version and follows neither tag scheme above.
- Data science agent `claude-code-kit:data-scientist`, for all work on
  training, test and verification data and on model training runs. It carries
  a checked list of authoritative sources and six skills:
  `planning-and-writing-synthetic-data`, `reading-and-sealing-synthetic-data`,
  `synthetic-data-defects`, `paid-generation-steps`, `model-training-runs`
  and `sizing-training-and-test-data`. The rule that routes data work to it is
  in `claude/rules/60-kit-workflow.md` and the legacy template; a project keeps
  its own facts in a file started from `docs/data-science-project-template.md`.
  A set is not called checked until a check the project writes has read the
  file, a training launch refuses a file no check has passed, and only the
  owner of the data may waive a refusal. Kit plugin version 1.1.0.

### Changed
- TDD guidance is now proportional to the change and cites its sources:
  - New features, new functions and behaviour changes get full TDD.
  - Bug fixes get one regression test that reproduces the bug.
  - Narrow fixes to edge cases are fixed and verified directly.
  - Behaviour-neutral refactors, trivial code and docs need no new test.
  - Good tests test behaviour through the public API and survive refactors.

  The rule is in `claude/rules/30-kit-quality-loop.md` and the legacy
  template, with the reasoning in `docs/philosophy.md` §2 and
  `docs/workflow.md` step 4. Sources: Beck (Canon TDD, Test Desiderata),
  Fowler (TestDrivenDevelopment, SelfTestingCode, Is TDD Dead?), The
  Practical Test Pyramid, and *Software Engineering at Google* ch. 12. A
  narrow fix for a V/O finding is verified directly rather than opening a
  new full review round.

## [2026-09-11] — promoted from prerelease

Channel refs flipped to `main` and the kit plugin released as `1.0.1`. The
stable channel now carries everything below; `v0.9` tags the last commit
before this promote, for anyone who needs to go back.

### Fixed

A clean-machine install and end-to-end test pass produced 30 findings,
recorded with their evidence in `INSTALL-FINDINGS.md`. `install.sh` itself
ran clean; almost everything below is in what surrounds it. Three causes
account for most of them: the rules migration updated the installer but not
the harness, the backups or the uninstaller; several checks could not fail
when the thing they checked was broken; and prerequisites were declared
without being enforced, or documented with commands that do not work.

- **The isolation harness had not run its leak check since the rules
  migration.** `test-install-isolated.sh` asserted `CLAUDE.md` existed in the
  isolated HOME, and `install.sh` deliberately stopped writing it at Claude
  Code 2.0.64 — so the harness failed on every run against any current CLI,
  at an assertion four steps before the leak check that is the entire reason
  it exists. Nothing was proving the kit stayed out of your real `~/.claude/`,
  and nothing said so. The artifact assertions now live in
  `scripts/verify-install.py`, which branches on the CLI version, reports
  every missing artifact rather than the first, and is covered by
  `tests/test_verify_install.py`. An `EXIT` trap cleans up the tempdir on
  failure too; each failed run had been abandoning about 961 MB.

- **The kit's own instructions had no revert path.** Backups held
  `CLAUDE.md` and `settings.json` only, and the kit's instructions moved to
  `~/.claude/rules/` — which every install and upgrade replaces wholesale.
  A release shipping a bad rule could not be rolled back, even though
  `docs/upgrading.md` offers rollback as the remedy for exactly that.
  `kit_backup_files` now captures `rules/`, including `00-user-overrides.md`
  and anything else you wrote there, and both `--rollback` and `uninstall.sh`
  restore it.

- **`uninstall.sh` left the kit's settings behind on the machines most
  likely to run it.** On a clean machine `install.sh` creates no backup —
  there is nothing pre-existing to copy — so uninstall had nothing to
  restore and left all 22 plugins, 6 marketplaces, `effortLevel` and the
  kit's `env` block in place permanently, while `docs/upgrading.md` called
  it "the nuclear option ... use to leave the kit completely". It now
  subtracts the kit's own keys, and only where the value still matches what
  the kit ships: a plugin you disabled or an `effortLevel` you changed stays.

- **`upgrade.sh --status` reported drift it never computed.** The script's
  own header and `skills/status/SKILL.md` both promised a SHA comparison
  against `.kit-version`. There wasn't one, so a hand-edited `settings.json`
  reported a clean install. It now prints `match` or `DRIFTED` per file.

- **`--dry-run` showed nothing to review.** The README calls it "preview the
  diff" and the upgrade skill builds a four-way confirmation prompt on top of
  it, but the output was four status lines. It now prints the structural
  settings delta.

- **`diff-settings.py` reported the kit's own env keys as user additions**
  (`env_keys_only_in_live` never subtracted the kit's), so `UV_NATIVE_TLS`
  appeared on every stock install, and env differences were excluded from the
  exit code despite the README promising "exits 0 when nothing has drifted".

- **Both `claude mcp add` invocations the kit ships registered
  per-project.** Without `--scope user` the server lands under the current
  directory's entry in `~/.claude.json` and exists nowhere else. For the
  dual-graph MCP that means `graph_continue` silently missing in every real
  project, so the mandatory search order's first leg no-ops and the kit falls
  back to the grep its own rules forbid. For `fix-notion-mcp-port.sh` it
  means the pinned OAuth port applies in one directory. Both fixed, both
  documents corrected, and a test now fails on any documented `mcp add`
  without the flag.

- **Node was a hard runtime dependency that nothing declared or checked.**
  `caveman` registers a `UserPromptSubmit` hook that runs `node`, and
  playwright, chrome-devtools and context7 launch via `npx` — so a machine
  without Node installed cleanly and then printed
  `/bin/sh: node: command not found` on **every prompt** with three MCP
  servers dead. Preflight now requires `node` and `npx`, and both appear in
  the prereq list.

- **Preflight checked that `python3` existed, not that it was new enough.**
  `pyproject.toml` requires 3.11+; the macOS system interpreter is 3.9 and
  passed. The consequence showed up elsewhere and much later, as
  `security-guidance` dropping its cross-file reviewer with "the hook is
  running on 3.9". Preflight now enforces the floor and names the fix.

- **`brew install python@3.12` does not put `python3` on your PATH**, which
  is what made the above so easy to hit. The formula is keg-only for the
  unversioned names — Homebrew's own output says so — so `docs/prereqs.md`
  §4's verification (`python3 --version`, expect 3.11+) failed on a
  correctly followed install. The `export` line is now part of the recipe.

- **`npm install -g typescript` now installs a TypeScript that the LSP
  cannot use.** 7.x is the native port and ships no `tsserver.js`, so
  `typescript-language-server` dies at startup — while `tsc --version`, the
  documented check, prints a version happily. The install is pinned to
  `typescript@5` and the check is now `ls "$(npm root -g)/typescript/lib/tsserver.js"`.

- **`jdtls --help` cannot detect the failure it was documented to detect.**
  It exits 0 and prints usage on a machine with no JVM at all, because
  `jdtls` is a Python launcher. Homebrew's `openjdk` is also keg-only, so
  `brew install jdtls` leaves `java` resolving to the macOS stub. Both fixed:
  the PATH line is in the recipe and verification is `java -version`, which
  actually fails. (`jdtls --version` is not a substitute either — it starts
  the language server and blocks.)

- **The Berry gate as documented verified nothing.** `audit_trace_budget`
  defaults to `context_mode: "cited"`, and the example in
  `50-kit-plugins.md` had no `cites` — so the verifier was never called and
  the result came back `flagged`, indistinguishable from failed evidence and
  counting toward the three-strike rule. The examples now cite their spans.
  The surrounding explanation was also stale: there is no `observed_bits`
  field in Berry 2.1, and the wrong span shape reports `no_spans` rather than
  zero bits. `50-kit-plugins.md`, `claude/CLAUDE.md`, `docs/philosophy.md`
  §5, `docs/workflow.md` and `docs/tools/berry.md` now describe the real
  status taxonomy — `passed`, `not_entailed`, `contradicted`,
  `empty_context`, `no_spans` — and note that the last two mean the gate did
  not run and should not consume a strike.

- **`/berry:berry-configure` does not write the model pin the kit calls
  mandatory.** Its OpenAI-compatible branch writes the key and base URL
  only, so following the supported flow against OpenRouter leaves the
  verifier resolving to an arbitrary model that probably lacks logprobs.
  Documented in `docs/tools/berry.md` and the README's setup table.

- **Rule 40 mandated tools the kit never enabled.** The Pre-Dispatch
  Protocol runs on `TaskCreate`/`TaskUpdate`/`TaskList`/`TaskGet`, which are
  opt-in from Claude Code 2.1.233 on current model families. `install.sh`
  now ships `CLAUDE_CODE_ENABLE_TODO_TOOLS=1`, and both the rule and
  `docs/tracker-system.md` say what to do in the session before it takes
  effect.

- **Rule 20 named tools the harness can withdraw.** Under `auto` permission
  mode `Grep` and `Glob` do not exist, and that mode's own guidance is the
  inverse of the rule's step 4. The rule now names capabilities, degrades
  explicitly when structured search tools are absent, and keeps
  `graph_continue`-first as the non-negotiable part. It also no longer
  treats `confidence: high` as a hard stop when every recommended file is a
  test — a graph that has indexed tests but not implementation answers
  confidently with the wrong files and a zero supplementary budget.

- **`UV_NATIVE_TLS` is deprecated by uv** and was the kit's only env
  default and its entire corporate-TLS story. `UV_SYSTEM_CERTS` now ships
  alongside it, with the old name kept for older `uv`.

- **`install.sh` now records a runtime PATH in `settings.json`.** MCP
  servers and plugin hooks inherit Claude Code's process environment, not
  your shell profile, so a prerequisite could be installed, exported and
  verified by hand and still be invisible to them — and restarting `claude`
  inside an existing terminal does not help, because that shell predates the
  edit. The PATH is composed from the directories preflight resolved plus the
  one the install ran under, so it is a superset of a PATH already known to
  work, and your own value is never overwritten. `docs/prereqs.md` gains the
  consolidated PATH block, the shell-profile table, and the
  `ps -o lstart` / `stat` diagnostic for spotting a stale shell.

- **`merge-policy.json` gained `permissions` and `statusLine` entries**, per
  its own rule that the kit does not introduce a top-level key without
  listing it first.

- **spec-kit's documented skill count was wrong in two places** (nine in
  `prereqs.md`, ten in `spec-kit.md`; the pinned 0.8.16 installs 14), the
  version string in the verification example did not match the pinned
  version, and `--force` was undocumented despite `--here` prompting in any
  non-empty directory.

- **`docs/verification-standards.md` gained a fourth section** walking
  through the four checks above that could not fail — the kit's own tooling
  is the clearest worked example of the pattern the document exists to warn
  about.

### Previously fixed
- **The CLAUDE.md parser treated `#` comments inside fenced code blocks as
  headings.** A Python comment in an example became a section of its own. That
  was invisible while sections were only ever preserved in place; the moment
  anything removed sections around it, the fenced content spilled out as
  orphaned prose with its fence gone. Found by running the new migration against
  a real file, which left 19 lines of debris.

- **Plugin skills that never loaded.** All four of the kit plugin's skills were
  flat `skills/<name>.md` files. Claude Code discovers plugin skills only at
  `skills/<name>/SKILL.md`, so none of them had ever loaded on any install, and
  the plugin's own tests asserted the flat shape. Moved to the directory form,
  plugin version bumped so version-keyed caches pick it up, and
  `scripts/lint-plugin-skill-layout.py` added so the class cannot return in any
  plugin.
- **`effortLevel: max` is not a valid setting value.** The key accepts
  `low`/`medium`/`high`/`xhigh`; `max` is a per-session level selected with
  `/effort`, and an invalid value is dropped with a validation error when
  delivered through managed settings. Template ships `xhigh`, and the assertion
  that hard-pinned the old literal now reads the template.
- **Preflight reported a prerequisite missing while it sat on disk.** An
  installer writing to `~/.local/bin` exports PATH for its own process only, so
  a separate `./install.sh` invocation could not see the tool. Preflight now
  names the directory it found it in and the `export` line that fixes it.
- **The dual-graph MCP was documented but never named.** `docs/prereqs.md`
  section 10 now names the reference implementation, states the tool contract
  any substitute must satisfy, and discloses that the engine is proprietary,
  self-updating and telemetry-on-by-default. `lint-tools-docs.py` now requires
  a `**Source:**` section to name a locator, which is what let the omission
  pass CI.
- **`docs/philosophy.md` claimed the dual-graph MCP registers itself.**
  `install.sh` registers no MCP server. Corrected and guarded by a test.
- **An absolute `command` in a plugin's `.mcp.json` is now a lint failure.**
  Unportable across platforms even when it names no user, which is how a
  plugin pinning a Homebrew path shipped and could not start on Linux.
- **Two concurrent runs of the test suite deleted each other's fixtures.**
  Every isolated HOME was created under one shared `tests/.tmp`, and session
  teardown removed that whole directory, so the first session to finish wiped
  the tree a second was still installing into. Reproduced: a full run with short
  sessions finishing underneath it reported six failures across four modules,
  none of them real. This is not hypothetical — it happens whenever a review
  agent runs the suite while a developer does, in the same checkout, and it was
  observed doing exactly that. Each session now owns a subdirectory and removes
  only its own. The same reproduction is clean afterwards.
- **The prerelease channel was unreachable for anyone already installed.** A
  channel is the same marketplace at a different `ref`, but the settings merge
  gave the user's copy priority for every marketplace including the kit's own,
  so the new ref never landed — and the CLI then refuses
  `claude plugin marketplace add owner/repo@ref`, because an add must match what
  settings declares for that name. The merge policy's own rationale already said
  the kit re-asserts its own marketplaces; now it does. User-added marketplaces
  are still untouched.
- **Upgrading never refreshed `~/.claude/docs/`.** The doc-copy step lived only
  in the installer, so an upgraded machine ran a current CLAUDE.md against the
  previous release's reference docs — including a pointer to a file that was
  never installed. Both scripts now share one implementation.
- **Upgrading failed on macOS when no cached previous template existed.** Under
  `set -u`, bash 3.2 treats an empty array expansion as an unbound variable.
- **An upgrade never delivered this release's substance.** The CLAUDE.md merger
  treats a heading the manifest does not list as the user's own and preserves
  their copy, and fourteen headings the kit ships were unlisted — both agent
  protocols, all of Berry's operational rules, the TDD and V+O subsections. A
  clean upgrade kept the previous release's text for every one, so the three
  verification rules this release adds reached nobody who upgraded. All are
  listed now, and a clean upgrade reproduces the shipped template byte for byte.
- **A nested heading survived an upgrade the kit had retired.** Section matching
  compares depth exactly, so the `### Spec-Kit` tombstone did not cover the
  `#### How Claude drives spec-kit` playbook beneath it: 31 orphaned lines
  stayed, refiled under an unrelated section, while the canonical copy lives in
  `docs/tools/spec-kit.md`.
- **The skill-layout lint could not tell a misplaced skill from a build
  fragment, and got it wrong in both directions.** Counting every flat `.md`
  under `skills/` failed the install gate on `caveman`'s `native-core.md`, a
  prose fragment sitting beside `compile.mjs` with no way to load. Using
  frontmatter to decide instead then went silent on genuinely misplaced skills,
  because every frontmatter field is optional — a skill with none still loads,
  taking its name from the directory and its description from the first
  paragraph. Neither signal settles it, so the lint no longer pretends
  otherwise: a flat file with frontmatter is an error, one without is a warning
  for a human to judge, and a `SKILL.md` in a directory the manifest declares is
  neither. All six of Berry's genuinely broken skills still fail the gate.
- **CI had been failing on every run since 7 August, on both branches.** Two
  shellcheck findings — an optional-argument function called bare (SC2119) and
  a `cat file | tr` (SC2002) — failed the runner's apt-installed shellcheck
  while a newer local build no longer emitted either. `shellcheck` passed on
  the developer's machine and failed on the only machine whose verdict counts,
  so a month of lints and tests gated nothing on merge. Both are fixed at the
  source, and CI now installs a pinned shellcheck instead of whatever apt
  currently ships, so a local run is authoritative and this skew cannot return
  unnoticed.
- **Fresh installs could not register any marketplace.** Deriving the list from
  `extraKnownMarketplaces` emitted a `https://…/repo.git` URL while the setting
  declares a `github` source, and Claude Code refuses an add whose source kind
  differs from the declaration for that name: *"its network source differs from
  the one declared for it in settings"*. Adds now use the `owner/repo`
  shorthand, or `owner/repo@ref` when a channel pins one, which is the matching
  kind. Cloning still goes over HTTPS via `CLAUDE_CODE_PLUGIN_PREFER_HTTPS=1`,
  which is what the URL form was reaching for. The isolated-install harness
  caught this against the real CLI; the suite had not, because it only checked
  that each repo name appeared somewhere in the command.
- **The isolation harness failed whenever a Claude Code session was running.**
  It compared `~/.claude.json` mtimes, but the CLI rewrites that file's session
  state every few seconds. Measured with no install running at all: the
  whole-file digest and `pluginUsage` both changed inside 70 seconds while
  `mcpServers` held still. The check now digests `mcpServers`, the only key an
  install writes, so it still catches a real leak.
- **Upgrading never removed a section the kit had dropped.** The CLAUDE.md
  merger walked the user's file and had no branch for a kit-owned heading that
  the new template no longer contains, so retired guidance survived every
  upgrade — leaving the replacement and the text it replaced side by side. A
  section the user had not modified is now removed; one they had edited goes
  through the conflict path instead of being discarded. Manifest entries for
  retired headings are tombstones and are deliberately kept: the entry is what
  marks a section removable.

- **The test suite runs in parallel, and does so three times faster.** Giving
  each pytest session its own scratch directory made the suite parallel-safe for
  the first time; the same command against the previous tree fails on different
  tests each run. CI now runs `-n auto`: 142 tests in 9.4s against 28.1s serial.
- **The test harness stopped paying macOS's first-exec tax 28 times.** It wrote
  a fresh fake CLI for every install, and macOS charges roughly 180ms the first
  time any newly created executable runs and nothing thereafter. The fake CLI
  now takes its log path from the environment, so one script is written per
  process and each run symlinks to it.

### Changed
- **The kit stops merging prose into your CLAUDE.md.** Its instructions now ship
  as owned files under `~/.claude/rules/`, which Claude Code discovers and loads
  every session rather than merging. Upgrade is a copy. The manifest, the
  tombstones, the depth matching, the conflict path and the abort all go with
  it — as does the failure they produced, where a heading the manifest forgot
  left a machine on the previous release's rules with nothing reported. Five
  defects in the last release traced to that design.

  `~/.claude/rules/00-user-overrides.md` is yours: seeded once, never written
  again. Every kit rule ends by naming it as the file that wins, because load
  order cannot carry precedence — the docs say files are concatenated rather
  than overriding, and that contradictions resolve arbitrarily.

  The first upgrade moves the kit's sections out of your CLAUDE.md and leaves
  your own where they are. Below Claude Code 2.0.64, where `~/.claude/rules/` is
  ignored, the upgrade says so and falls back to the old merge.

- **`claude/CLAUDE.md` cut from 503 lines to 341.** The per-plugin catalogue
  was 290 lines restating what the 24 `docs/tools/*.md` depth references
  already cover, so it is now a table that says when to reach for each tool and
  points at them. The Spec-Kit playbook moved into `docs/tools/spec-kit.md`
  whole. Berry keeps its operational rules inline, since they gate every
  session. Nothing was dropped without a home.
- **The three V+O verification standards are documented, not just asserted.**
  New `docs/verification-standards.md` carries the synthetic-proxy prohibition,
  the rule that a script can never confirm a visual result, and the O agent's
  redundant-WORK hunt, each with the failure mode it exists to catch: a check
  that cannot observe the defect it is meant to catch reports success and ends
  the investigation. `CLAUDE.md` states each as one line and points here.

### Added
- **Prerelease channel.** Changes land on the `prerelease` branch first; the
  channel is the same marketplaces at a different `ref`, declared once in
  `claude/settings.json`. `install.sh` derives its marketplace list from there
  instead of duplicating it, `lint-plugin-marketplaces.py` validates at the
  ref, the version marker records channel and commit, and a test fails a
  promote that does not flip the refs. Recipe in `docs/upgrading.md`.

### Added (Iter-2)
- **A7 closes: CI lint + isolated upgrade test + helper consolidation.**
  Resolves 3 items deferred from Iter-1:
  - `scripts/_atomic.py` shared helper (`atomic_write_text` +
    `atomic_write_json`); both mergers import from it (eliminates the
    previously-duplicated tmpfile+os.replace pattern).
  - `scripts/lint-merge-policy.py` — JSON-schema validator for
    `scripts/merge-policy.json`. Enforces format_version=1, known
    strategies, union_dict requires winner_on_conflict, etc. Wired
    into `.github/workflows/ci.yml`.
  - `scripts/test-upgrade-isolated.sh` — analog to test-install-isolated.sh
    for the upgrade flow. Seeds isolated HOME with fresh install + 4 user
    mutations (custom plugin, custom marketplace, custom env var, custom
    CLAUDE.md section), runs upgrade --dry-run + --apply, asserts all
    mutations survive + leak check vs real HOME. Local-only by design.
  - `tests/test_lint_merge_policy.py` (7 cases). 84/84 GREEN
    (Iter-1: 77 → Iter-2: +7).

### Changed (Iter-2)
- **Kebab-case rename** of mergers to match the kit's scripts/ convention:
  `intelligent_settings_merge.py` → `intelligent-settings-merge.py`,
  `intelligent_claude_md_merge.py` → `intelligent-claude-md-merge.py`. All
  refs updated in upgrade.sh, merge-settings.py shim, tests, docs/upgrading.md,
  docs/tools/claude-code-kit.md, README, manifest + policy descriptions.

### Fixed (Iter-2 V+O follow-up)
- All `worth-fixing` items from O's Iter-2 verdict applied: unused imports
  in `test_intelligent_claude_md_merge.py`, unused `KIT_POLICY` in
  `test_lint_merge_policy.py`, dead `default` var in
  `intelligent-settings-merge.py`, `_atomic.atomic_write_json` prefix
  renamed to `.cck-` for consistency, orphaned `.before` snapshot in
  `upgrade.sh:backup()` deleted (was never read), `elif x == "a" or x ==
  "b":` → `elif x in ("a", "b"):`. CHANGELOG `[Unreleased]` Iter-1 refs
  rewritten to kebab-case (3 occurrences). README architecture diagram
  inventory updated to include the 4 new scripts shipped this iteration;
  new sibling note for `test-upgrade-isolated.sh` added to README §"Testing
  the kit in parallel".

### Added
- **Intelligent upgrade tooling.** Kit now ships an upgrade-safe path
  for existing `~/.claude/` installations that preserves user-added
  plugins, marketplaces, env vars, and CLAUDE.md sections instead of
  destroying them. Components:
  - `claude/CLAUDE.md.manifest.json` — declares kit-owned section
    headings (top-level + subsections under `## Installed Plugins`).
    Sections NOT in the manifest are preserved verbatim during merge.
  - `scripts/merge-policy.json` — per-key settings.json merge policy
    (env / enabledPlugins / extraKnownMarketplaces: UNION, user-wins;
    effortLevel: user-wins-if-set; other top-level keys: preserve).
  - `scripts/intelligent-settings-merge.py` — settings.json merger
    replacing the destructive `merge-settings.py` (which is now a
    deprecation shim forwarding to the new merger).
  - `scripts/intelligent-claude-md-merge.py` — heading-based 3-way
    CLAUDE.md merger with interactive conflict UX (no auto-resolution
    — surface diff + ask `[k]`/`[y]`/`[m]`/`[a]`).
  - `scripts/upgrade.sh` — orchestrator with `--dry-run` / `--apply` /
    `--status` / `--rollback <backup-id>` modes.
  - `install.sh write_version_marker` — writes `~/.claude/.kit-version`
    + `.kit-cache/CLAUDE.md` snapshot on every install for 3-way
    merge on next upgrade.
  - `uninstall.sh` cleanup — also removes `.kit-version`,
    `.kit-version.history.jsonl`, `.kit-cache/`, `.kit-conflicts/`.

- **Kit self-published as a marketplace** at
  `.claude-plugin/marketplace.json`. New plugin
  `claude-code-kit@claude-code-kit` under `plugins/claude-code-kit/`
  ships four skills:
  - `upgrade` — orchestrates `/claude-code-kit:upgrade`
  - `rollback` — `/claude-code-kit:rollback <backup-id>`
  - `status` — `/claude-code-kit:status` reports install + drift +
    unresolved conflicts + backups
  - `fix-notion-mcp-port` — `/claude-code-kit:fix-notion-mcp-port`
    (Phase B)

- **Notion MCP port-pinning recipe** (Phase B):
  `plugins/claude-code-kit/scripts/fix-notion-mcp-port.sh` re-registers
  the bundled Notion MCP with a pinned OAuth callback port (default
  51234, configurable via `CLAUDE_NOTION_PORT` env or positional arg)
  so enterprise Notion workspaces with member-install allow-list can
  approve a stable `redirect_uri`. Documents the upstream
  `claude-code#55067` caveat (re-auth may break the pin — re-run the
  script when it does). New `docs/notion-mcp-pinning.md` covers
  end-to-end user + admin recipe.

- **`docs/upgrading.md`** — full upgrade guide: when to use upgrade
  vs install, merge semantics per key, CLAUDE.md 3-way decision
  matrix, conflict UX, rollback layers, status drift detection,
  common patterns.

- **New tests (40 cases across 5 files), all GREEN:**
  - `tests/test_intelligent_settings_merge.py` (9 cases): empty live →
    clean install, custom plugin/marketplace/env preserved, conflict
    on env user-wins, idempotent, unknown top-level keys preserved,
    effortLevel user-wins-if-set + kit-default-when-absent
  - `tests/test_intelligent_claude_md_merge.py` (8 cases): cases 5,
    7, 8, 10, 11, 12 from the plan (conflict-surfaced, clean-apply,
    user-modified-preserved, `[m]` writes conflict file, unresolved
    blocks upgrade, status lists conflicts) + user-only-section
    preserved + dry-run no-write
  - `tests/test_fix_notion_port.py` (8 cases): default port 51234,
    positional + env-var overrides, positional wins, invalid port
    rejected, missing claude CLI aborts, idempotent remove-then-add
  - `tests/test_kit_marketplace.py` (9 cases): marketplace.json
    schema, plugin scaffold present, skills have frontmatter,
    marketplace listed in settings + install.sh, plus 5 rollback
    cases in `tests/test_rollback.py` (cases 13-17 from the plan)

- **README §"Upgrading from a prior install"** new section + the
  `Plugins` row updated 21→22 to include `claude-code-kit`.

### Changed
- `scripts/merge-settings.py` is now a deprecation shim that delegates
  to `scripts/intelligent-settings-merge.py` with the kit's default
  merge policy. Existing `install.sh:merge_settings` callers are
  unaffected (same `<kit-template> <user-settings>` arg shape).
- `install.sh` MARKETPLACES array adds `dthanos-datastealth/claude-code-kit`
  (the kit's own self-marketplace), so `install.sh` registers all 6
  marketplaces (was 5) and installs 22 plugins (was 21).
- 3 existing tests updated to reflect the +1 marketplace / +1 plugin:
  `test_install_marketplaces.py`, `test_install_merge_settings.py`,
  `test_install_plugins.py`.

### Added (prior — separate entry from this iteration)
- **Doc-sync pass propagating tracker discipline + recent fixes into
  affected docs** (no behavior change): `docs/philosophy.md` gains
  Principle 7 "Tracker as collaboration substrate"; `docs/workflow.md`
  folds tracker dispatch into Steps 2 + 6; `docs/corporate-tls.md`
  adds §0 documenting the kit's `UV_NATIVE_TLS=1` default; README
  Mermaid #2 and #3 gain tracker open/close nodes plus
  `[WIRE-PATH MISS]` edge; Quality Loop prose gains a 4th bullet
  "Tracker as substrate".
- **README — "If npx-based MCPs show ✘ failed on first launch, restart
  once" subsection** in §"Required setup after `install.sh`". Documents
  the cold-start race where prewarmed npm cache is healthy but Claude
  Code's sticky-failed MCP state from the first session needs a single
  session restart to recover. Surfaced when an isolated-HOME smoke test
  showed `claude mcp list` returning all npx-MCPs connected while the
  interactive session's MCP panel showed them failed — proving cache
  was warm and only the session state needed reload.
- **README — "Launching `claude` interactively in the isolated HOME"
  subsection** in §"Testing the kit in parallel". Documents the
  Keychain-vs-HOME scope mismatch that causes `/login` from a fresh
  `$HOME` to trigger a Keychain authorization prompt and a post-OAuth
  handshake failure that can leave both the test and real sessions
  broken. Ships the verified-working `claude setup-token` +
  `CLAUDE_CODE_OAUTH_TOKEN` env-var recipe with `read -s` for
  leak-safe paste, an `auth status` verification step, and a
  `claude auth logout` rotation recipe for the case where the
  long-lived token leaks. Empirically tested end-to-end in an
  isolated HOME against `claude auth status` and `claude mcp list`.

### Changed
- **README "Launching `claude` interactively" recipe rewritten.**
  Replaces the `cp ~/.claude.json` recipe with `claude setup-token` +
  `CLAUDE_CODE_OAUTH_TOKEN` env var; the copy populates display
  metadata but does not authenticate API calls (Keychain is
  source-of-truth, HOME-dependent). Also retracts the
  `security delete-generic-password "Claude Code-credentials"` cleanup
  step — those unsuffixed entries are MCP OAuth state caches, not
  Anthropic credentials.

### Fixed
- **README staleness in two places** caught during the post-iteration
  test pass: intro paragraph said "21 curated plugins from 4
  marketplaces" but the actual count is 5 (added `optimal-ai`
  marketplace earlier when `optibot` was repointed to its real
  upstream); Mermaid architecture label said "34 pytest cases" but
  the actual count is 36 (added 2 new cases for the kit-default env
  merge layering when `UV_NATIVE_TLS=1` landed).

### Added
- **TRACKER.md + Task tool discipline at the kit level.** Captures the
  user's real workflow: per-project `docs/TRACKER.md` (Last Updated +
  per-iteration aspect tables + Quality Loop State + V/O Findings
  Tracker + Open issues) coupled with the `Task` tool that agents update
  themselves. Every adopter inherits the same schema and dispatch
  protocols.
  - **`docs/tracker-system.md`** (NEW) — full schema, dispatch protocols,
    V/O agent protocols (Steps 0 + A–G), hard rules, plan-vs-tracker
    distinction. Shipped to `~/.claude/docs/` via `install.sh copy_docs`.
  - **`claude/CLAUDE.md` MANDATORY section** between Quality Loop and
    Installed Plugins: Phase Start Protocol (EnterPlanMode → approval
    → execute), Pre-Dispatch Protocol (coordinator creates Dev + V + O
    tasks upfront), agent procedures, coordinator prohibitions, full
    Verification Steps 0 + A–G (Step 0 = PRD Requirement Mapping;
    Step G = `[WIRE-PATH MISS]` hot-path check, BLOCKING), Optimization
    Protocol (dual-graph + LSP redundancy check), tracker hard rules.
  - **`install.sh TOP_LEVEL_DOCS`** + **`tests/test_install_docs.py`**
    + **README** ("Tracker discipline" row + layout listing + Mermaid).

### Changed
- **Settings merge contract: kit env defaults now layer UNDER user env
  overrides** (user always wins on conflict). Previously the user's env
  block was preserved byte-for-byte and any kit-side env was ignored;
  now the kit can ship broadly-needed defaults that fill in only the
  keys the user hasn't set themselves.
- **Kit ships `UV_NATIVE_TLS=1` as its first env default.** Required
  for uvx-based MCP servers (Berry) to start successfully behind
  corporate TLS-intercepting proxies (Cloudflare, Zscaler, Netskope, Palo Alto,
  Cisco). Without it, `uvx` uses its bundled rustls cert store which
  doesn't include corporate CA certs; with it, `uvx` uses the OS
  native TLS stack (macOS Keychain / Linux system CA bundle) which
  typically does. Surfaced when an isolated-HOME smoke test against
  the real `claude` CLI showed Berry's `uvx` failing with
  `Failed to fetch https://pypi.org/simple/openai/: invalid peer
  certificate: UnknownIssuer`. New README section "Corporate TLS
  handling" documents the kit's stance: ships UV_NATIVE_TLS=1,
  documents SSL_CERT_FILE/etc. for users who need an explicit cert
  path, never bakes absolute cert paths into plugin .mcp.json files.
  Three new pytest cases in `test_install_merge_settings.py` cover
  the new merge layering (user wins on conflict; kit default fills in
  missing keys; fresh-install env contains UV_NATIVE_TLS=1).

### Added
- **`scripts/lint-mcp-hardcoded-paths.py`** — scans every installed
  plugin's `.mcp.json` for owner-specific absolute paths (`/Users/<x>`,
  `/home/<x>`, `/var/folders/<x>`, `C:\Users\<x>`). Catches the failure
  mode where a plugin ships an MCP config that only works on the
  plugin author's machine — exactly what bit the kit when Berry's
  cached `.mcp.json` had `/Users/<owner>/.claude/certs/corporate-ca-bundle.pem`
  baked in. Wired into `scripts/test-install-isolated.sh` (which has
  a populated cache to scan against) as a fail-loudly step. Has an
  ALLOWED_SUBSTRINGS list for legitimate template placeholders
  (`${HOME}`, `${CLAUDE_PLUGIN_ROOT}`, doc examples like `/Users/example`,
  `/home/alice`).
- **`install.sh prewarm_npx_mcps` step** — runs `npx -y <pkg> --version`
  in parallel for the three npx-based MCP packages shipped via the
  kit's plugins (`@playwright/mcp@latest`, `chrome-devtools-mcp@latest`,
  `@upstash/context7-mcp`). Populates the npm cache during install so
  those MCPs don't show `✘ failed` on first Claude Code launch while
  npm downloads in the background. Soft-fail: if `npx` isn't on PATH
  the step prints a warning and skips; install.sh still succeeds.
  Two new pytest cases (`test_install_prewarm.py`) cover the
  step's ordering and the no-npx graceful-skip path.
- **`scripts/test-install-isolated.sh`** — parallel-test the kit
  against the real `claude` CLI without clobbering your real
  `~/.claude/`. Pattern: capture mtimes of `~/.claude/CLAUDE.md` and
  `~/.claude/settings.json` BEFORE, run `HOME=<tempdir> ./install.sh`,
  assert isolated artifacts landed correctly (CLAUDE.md, settings.json,
  MEMORY.md, docs/tools/, plugin count), then re-capture real mtimes
  and **fail loudly if either changed** — so the script actively proves
  no leak, not just hopes. Useful any time you change `install.sh`,
  the plugin set, or docs-shipping logic and want to confirm the kit
  installs cleanly without touching your working setup. Documented
  with a new "Testing the kit in parallel" section in the README;
  also listed in the layout tree under `scripts/`.
- **`install.sh copy_docs` step** ships kit reference docs to
  `~/.claude/docs/` (top-level: `philosophy.md`, `workflow.md`,
  `prereqs.md`, `corporate-tls.md`, `memory-system.md`; plus
  `tools/<name>.md` for all 23 plugins/MCPs/skills). Previously
  these only existed in the cloned kit repo, with no stable path
  Claude Code sessions could reference. New `claude/CLAUDE.md`
  paragraph in "Installed Plugins" tells Claude exactly when to
  consult `~/.claude/docs/tools/<name>.md` (cost recall, "should I
  disable X" questions, unexpected behavior, source URL lookup).
  Three new pytest cases (`test_install_docs.py`) verify the copy
  works and stays in sync with the kit repo's `docs/tools/` count.
  install.sh `main()` step order is now:
  preflight → backup → copy_templates → **copy_docs** →
  merge_settings → install_memory_index → register_marketplaces →
  install_plugins.
- **MANDATORY Quality Loop section** at the top of `claude/CLAUDE.md`
  (between Code Search Order and Installed Plugins). Codifies the
  TDD → Berry → V+O discipline the kit actually runs:
  - TDD with mandatory lifecycle tests (not just function-centric);
    RED must fail for the right reason.
  - Berry verification on every completion claim, with test output
    as the canonical evidence form.
  - V+O loop: dispatch a Verification agent (verifies against
    authoritative external sources) and an Optimization agent
    (finds simplification / consistency wins) in parallel against
    each substantive change.
  - Hard prohibitions: no "tests pass" without a Berry span,
    no skipping V+O on small changes, no inventing answers when
    V flags a concern, 3-strike rule.
  Previously the V+O pattern lived only as an auto-memory feedback
  entry; promoting it to CLAUDE.md makes it a load-bearing rule
  every session reads at start.
- `jdtls-lsp` plugin (wraps Eclipse JDT.LS) and `docs/tools/jdtls-lsp.md`
  rationale doc. Java is now a first-class LSP target alongside Go and
  TypeScript. Plugin count 19 → 20; official-marketplace count 17 → 18.
  Requires JDK 21+ (upstream Eclipse JDT.LS minimum) and the `jdtls`
  launcher on `$PATH`. New dedicated prereqs section 9 in `docs/prereqs.md`.
- Spec-kit (`specify` CLI) coverage: new `## Spec-Kit` section in
  `claude/CLAUDE.md` positions it as an optional spec-driven alternative
  to the default brainstorm → plan → TDD flow; new
  `docs/tools/spec-kit.md` rationale doc (5-section schema); new
  prereqs section 12 in `docs/prereqs.md` documenting `uv tool install
  specify-cli ...` (pinned to `v0.8.16`) and the per-project
  `specify init --here --integration claude` setup.
- Spec-kit agent playbook in `claude/CLAUDE.md`: explicit 9-step
  procedure telling Claude HOW to drive `/speckit-*` skills on the
  user's behalf, grounded in SDD best practices, with `[upstream]`
  vs `[kit policy]` labels distinguishing official spec-kit behavior
  from this kit's stricter overlays. Includes a `/feature-dev` vs
  spec-kit disambiguation rule and hard prohibitions (no Implement
  without Constitution, no bypassing Berry, no inventing spec answers).
  Berry rules stack on top of every spec-kit step.
- `caveman` skill coverage (token-savings terse-output mode): new
  `## Caveman` section in `claude/CLAUDE.md`, new `docs/tools/caveman.md`
  rationale doc, new prereqs section 13 with the manual install path
  (`gh repo clone JuliusBrussee/caveman ~/.claude/skills/caveman`).
  Skill is opt-in per session.

### Changed
- **Caveman now installs automatically** via the kit's `install.sh`
  instead of requiring a manual `gh repo clone` step. Verification
  agent caught that the previously-documented install path was not
  the upstream-recommended one: caveman IS a Claude Code plugin
  (`caveman@caveman`, marketplace `JuliusBrussee/caveman`), and
  upstream's INSTALL.md specifies `claude plugin marketplace add
  JuliusBrussee/caveman && claude plugin install caveman@caveman`
  as the canonical install for Claude Code. Kit now:
  - Adds `caveman` marketplace + `caveman@caveman` enabled plugin
    to `claude/settings.json` (plugin count 20 → 21; marketplace
    count 3 → 4).
  - Adds `JuliusBrussee/caveman` to `install.sh`'s `MARKETPLACES`
    array so it registers automatically.
  - Renames `tests/test_install_marketplaces.py::test_registers_three_marketplaces`
    → `test_registers_four_marketplaces` with the new assertion.
  - Updates `tests/test_install_plugins.py` EXPECTED_PLUGINS to
    include `caveman@caveman` and `tests/test_install_merge_settings.py`
    to assert `len(plugins) == 21`.
  - Drops the manual "Step 5: install caveman" row from the
    README's Required-setup post-install table (now auto).
  - Rewrites the Caveman section in `claude/CLAUDE.md`,
    `docs/tools/caveman.md`, and `docs/prereqs.md` section 13 to
    reflect the plugin-marketplace install path. Also bumps the
    upstream-claimed token savings 65% → 75% (per current upstream
    README). Mentions the four upstream modes (`lite`/`full`/`ultra`/
    `wenyan`) and points at the upstream one-liner for users who
    want extras (caveman-shrink MCP middleware, statusline badge).
- Berry verifier backend default is now OpenRouter-hosted `openai/gpt-4o-mini`
  instead of self-hosted llama.cpp + Qwen3-Coder-30B-A3B. Configured via
  `~/.berry/config.json` and `~/.berry/mcp_env.json`. The llama.cpp path
  remains supported for offline / air-gapped use. Updated:
  `claude/CLAUDE.md` (Verifier backend section; clarifies that env vars
  in `mcp_env.json` are the load-bearing config, with `~/.berry/config.json`
  shown for what `berry-configure` writes), `docs/tools/berry.md`
  (cost/footprint + setup + OpenRouter rate-limit/free-tier caveat),
  `docs/prereqs.md` (section 11 install + verification recipe).

### Removed
- `sourcegraph` plugin and `docs/tools/sourcegraph.md` — not used in this
  kit's workflow (dual-graph + LSP already cover the in-repo navigation
  case; Sourcegraph adds a hosted-service dependency we don't need).

### Fixed
- **`optibot` now installs from `Optimal-AI/optibot-skill` (marketplace
  name `optimal-ai`)** instead of `claude-plugins-official`. Optibot
  was removed from the upstream `anthropics/claude-plugins-official`
  marketplace.json at some point and is now maintained at its own
  marketplace; the kit's settings still referenced the old location.
  Fresh installs failed at `claude plugin install optibot@claude-plugins-official`
  with "Plugin not found in marketplace". Updated:
  `claude/settings.json` (added `optimal-ai` marketplace, changed
  enabledPlugins entry), `install.sh` MARKETPLACES array (4→5),
  `tests/test_install_marketplaces.py` (renamed test, 4→5 asserted),
  `tests/test_install_plugins.py` (EXPECTED_PLUGINS), `docs/tools/optibot.md`,
  `README.md` plugin table + Mermaid + layout (4→5 marketplaces).
- **New `scripts/lint-plugin-marketplaces.py` guard** wired into CI.
  Fetches each declared marketplace's authoritative `.claude-plugin/
  marketplace.json` via `gh api` and asserts every enabled plugin
  appears in its declared marketplace's plugin list. Would have caught
  optibot's drift the moment it happened — the pytest harness can't
  catch this class of bug because the fake `claude` CLI returns 0 for
  any plugin install regardless of whether the marketplace actually
  publishes that plugin. CI step `Verify every plugin resolves against
  its upstream marketplace` runs this on every push/PR.
- **Berry marketplace points back to `dthanos-datastealth/hallbayes`**
  (the Claude-Code-packaged fork) instead of `leochlon/hallbayes`
  (the raw Python upstream). The upstream repo doesn't ship a
  `.claude-plugin/marketplace.json` or any of the Claude Code
  scaffolding (`commands/`, `skills/`, `.mcp.json`); only the fork
  carries that. Surfaced when an isolated-HOME smoke test against
  the real `claude` CLI failed at marketplace registration with
  "Marketplace file not found at .../leochlon-hallbayes/.claude-plugin/
  marketplace.json". The kit's CI pytest harness uses a mock
  `claude` CLI that always returns 0 for `plugin marketplace add`,
  so this failure mode couldn't surface there. Fork is also publicly
  accessible, so kit distribution is unchanged. Updated:
  `claude/settings.json`, `install.sh` MARKETPLACES array,
  `tests/test_install_marketplaces.py`,
  `tests/test_install_merge_settings.py`, `docs/tools/berry.md`
  (now documents the fork-vs-upstream split explicitly),
  `README.md` plugin table.
- **Stale "22 per-tool docs" / "20 plugins" / "3 marketplaces" counts**
  across the README (11 occurrences), Mermaid architecture diagram,
  and the layout section. New counts: **23 per-tool docs, 21 plugins,
  4 marketplaces** (caveman added; this is the source of the bump).
- **Typo `code-quality-reviewer` → `code-reviewer`** in `claude/CLAUDE.md`
  (Quality Loop section's reference to the kit's review-subagent
  stack). The correct plugin is `feature-dev:code-reviewer`.
- **jdtls install command tightened**: `brew install openjdk@21 jdtls`
  was redundant because Homebrew's `jdtls` formula pulls a current
  JDK as a dependency. Now recommends `brew install jdtls` by
  default, with the `openjdk@21` pin as the optional fallback for
  users who need a specific JDK on `$PATH` for other reasons.
  Updated in `claude/CLAUDE.md` LSP section and README step 4c.
- **3-strike rule consolidated to canonical statement in the Berry
  section**; the Quality Loop section now references it instead of
  re-stating, eliminating the in-file duplication the optimization
  agent flagged.
- **Reframed README "What to do after install.sh" → "Required setup
  after install.sh".** Previous wording marked Berry config, dual-graph
  MCP, LSP binaries, caveman, and spec-kit init as `(Optional)`,
  which contradicted the CLAUDE.md mandates (Berry hard gate;
  dual-graph FIRST in code-search order; LSPs SECOND; bash grep
  forbidden). New section structures them as: one-time required
  steps in order (restart → Berry config → dual-graph → LSPs →
  caveman), then per-project (spec-kit init when adopting spec-driven),
  then per-session (caveman invocation). Also adds a verification
  block (`claude plugin list`, `which gopls ...`, etc.) so the user
  can confirm the wiring is complete. The reason install.sh doesn't
  do these itself stays the same (supply-chain risk; foundational
  tools have their own update cadence), but the framing no longer
  understates that they're load-bearing.
- README workflow Mermaid diagram now uses GitHub-safe syntax
  (rectangles instead of parallelograms, no `<br/>` inside edge labels)
  so GitHub's Mermaid renderer can parse it.
- `jdtls-lsp` JDK floor corrected from "17+" to "21+" in
  `docs/tools/jdtls-lsp.md` and `README.md` — upstream Eclipse JDT.LS
  requires Java 21 minimum. Empirical cost/footprint numbers in the
  rationale doc are now labelled as observed-in-this-kit's-usage
  rather than asserted as upstream-published benchmarks.
- Spec-kit playbook: removed factual misattribution of "2–5 minute task
  granularity" to spec-kit (it's actually from `superpowers:writing-plans`).
  Relabelled stricter-than-upstream rules (Constitution gate, Analyze
  mandatory, update-spec-first-on-intent-change) as `[kit policy]` to be
  honest about which steps go beyond official spec-kit guidance.
- Spec-kit pin bumped `v0.8.15` → `v0.8.16` (released same day; minor
  staleness fix).

### Security
- Purged `docs/superpowers/` (internal design spec + implementation plan)
  from git history via `git filter-branch` and force-pushed `main`. Those
  files were accidentally committed in `81972a2` and contained owner
  paths plus the scrubbing-rules table that enumerates company names.
  Now also `.gitignore`d so future commits cannot accidentally include
  them.

## [v2026.05.27] — 2026-05-27
### Added
- Initial repo skeleton.
- Source snapshot taken: ~/.claude/CLAUDE.md (~lines: 210), ~/.claude/settings.json (20 plugins).
- Phase A complete: install.sh + scrubbed CLAUDE.md + settings.json + MEMORY.md template + full pytest harness.
- Phase B complete: 21 per-tool docs (schema-linted), philosophy, workflow, prereqs, corporate-TLS, memory-system guides.
- CI workflow added (.github/workflows/ci.yml: shellcheck + lints + pytest on ubuntu-latest).
- Manual smoke test (running install.sh end-to-end against the real `claude` CLI on a fresh HOME) is DEFERRED — to be performed by the human owner. See README.md "Quick install" for the procedure.
