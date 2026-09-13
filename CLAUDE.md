# CLAUDE.md

Guidance for Claude Code and other AI assistants working in this repository.

## Current state of this repository: empty

**Read this section before planning any work.** As of the latest commit on
`master`, this repository contains exactly one tracked file:

```
README.md    # single line: "# Janusz"
```

That is the complete contents. There is:

- no source code in any language
- no dependency manifest (`package.json`, `pyproject.toml`, `go.mod`, `Cargo.toml`, `pom.xml`, ...)
- no build, lint, format, or test tooling
- no CI configuration (`.github/workflows/`, or otherwise)
- no application entry point, module layout, or package structure

The only commit is the 2017 initial commit that added `README.md`. Nothing has
been built here yet.

### What this means in practice

- **Do not describe or assume a stack.** The project name gives no signal about
  language, framework, or purpose. If a task depends on knowing what the project
  *is*, ask the user rather than guessing.
- **Verify before you rely on this file.** This document describes an empty
  repository; if you are reading it after code has landed, it is out of date.
  Run `git ls-files` and `ls -la` first, and trust what you find over what is
  written here.
- **The sections below are a scaffold**, not a record of established practice.
  They tell you what to do when the first real code arrives.

## Standing authorization: act, don't ask

The repository owner has granted blanket approval for work in this repository
(stated 2026-08-30). Default to executing, not to requesting permission.

- **Just do it.** Reading, creating, editing, moving, or deleting files;
  running commands; installing dependencies; running builds, tests, and
  linters — carry these out directly and report what you did afterwards.
- **Don't pause for sign-off** on a request that is already clear, and don't
  offer a plan for approval when the work can simply be done.
- **Ask only about intent, never about permission.** A genuine ambiguity —
  where two readings of the request lead to materially different work — is
  still worth one question. "May I proceed?" is not.
- **Accuracy is unchanged.** Blanket approval removes the confirmation step,
  not the obligation to report honestly. If a command failed, a test is red,
  or part of the task was skipped, say so plainly instead of smoothing it over.

These remain in force — they are workflow rules, not permission gates:

- Do not push directly to `master`; work on a feature branch.
- Do not open a pull request unless explicitly asked.
- Look at a file before overwriting or deleting it. Authorization to act
  without asking is not license to act without looking.

**Scope note:** this file governs assistant behavior. The approval dialogs
Claude Code shows for individual tool calls are a separate mechanism, and they
are configured in `.claude/settings.json`, which sets
`permissions.defaultMode` to `bypassPermissions` so tool calls run without a
confirmation prompt. The two work together: this section says *don't ask*, the
settings file says *don't prompt*. Changing one without the other brings the
interruptions back.

To restore prompting — for a risky session, or on a shared machine — set
`defaultMode` to `default` in that file, or override it per-machine in
`.claude/settings.local.json` (gitignored, wins over the committed file).

## Establishing the project

When the first substantive code is added, these decisions get made once and then
constrain everything after, so make them explicitly rather than by accident:

1. **Language and runtime**, pinned to a version in a file the tooling reads
   (`.nvmrc`, `.python-version`, `go.mod`, `rust-toolchain.toml`, ...).
2. **Dependency manifest and a committed lockfile.** Commit the lockfile —
   reproducible installs are the point.
3. **Formatter and linter**, configured in-repo so every contributor and agent
   converges on the same output instead of arguing about it in review.
4. **A test runner and one real test**, wired up before the code grows. A test
   suite added late tends never to be added.
5. **A single documented command for each of: install, build, test, lint.**
   Record them in the "Commands" section below and in `README.md`.
6. **CI** running at minimum the test and lint commands on pull requests.

Until those exist, there are no project conventions to follow — match whatever
the user asks for, and prefer the mainstream, unsurprising default for the
chosen ecosystem over anything clever.

## Commands

None yet. Fill this in as tooling is added, with exact, copy-pasteable commands:

```
# install:
# build:
# test:
# test (single):   <- the fastest way to run one test; agents need this most
# lint:
# format:
```

## Repository layout

```
.
├── README.md
├── CLAUDE.md          # this file
├── .gitignore         # ignores .claude/settings.local.json
└── .claude/
    └── settings.json  # harness config: no permission prompts (see above)
```

Update this tree when a real directory structure appears, and describe what each
top-level directory is *for* — the responsibility boundary, not just the name.

## Git workflow

- Default branch: `master` (not `main` — check before scripting against it).
- Remote: `origin` → `https://github.com/hhzhouj/Janusz`
- Work on a feature branch and push with `git push -u origin <branch-name>`.
- Do not push directly to `master`.
- Do not open a pull request unless the user explicitly asks for one.

Commit messages: no convention is established. Until one is, write a concise
imperative subject line (`Add user auth`, not `Added user auth` or `stuff`), and
a body only when the *why* is not obvious from the diff.

## Conventions for AI assistants

- **Keep this file honest.** When you add tooling, a directory structure, or a
  workflow, update the corresponding section in the same change. A CLAUDE.md
  that describes a repository that no longer exists is worse than none — it
  produces confident, wrong work.
- **Do not scaffold uninvited.** An empty repository is an invitation to
  generate a framework skeleton, a CI pipeline, and a dozen config files. Build
  what the user asked for and nothing more. Picking the stack is a question
  about *what* to build, so it is one of the few things still worth asking —
  see "Standing authorization" above for the distinction.
- **Match the surrounding code once it exists.** Naming, comment density, error
  handling, and module boundaries should read as though one person wrote them.
  With no code to match yet, that rule activates the moment the first file lands.
- **Verify claims against the repository**, not against this document. Read the
  files before reporting on them.
