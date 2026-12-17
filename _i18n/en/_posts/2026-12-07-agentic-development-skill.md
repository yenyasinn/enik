---
layout: post
title: "Agentic development in Drupal"
date: 2026-12-07 10:00:00 +0000
categories: Drupal ai
canonical_url: https://www.enik.pro/drupal/ai/2026/12/07/agentic-development-skill.html
---
With the arrival of AI tools, software development, Drupal development included, has changed. I also started vibe coding, and over time it grew into the process I describe in this article. Instead of controlling the AI at every step and telling it what to do, the whole process is now formalized. I estimate the gain from this process at no less than 50% of my time compared to plain vibe coding.

Work on a task usually consists of several stages:
- Analysis
  - Reading the task.
  - Planning the implementation.
- Implementation
  - The implementation itself.
  - Writing and debugging tests.
- Debugging
  - Reviewing the result.
  - Fixing review findings.
  - Checking the code against coding standards.
- Acceptance
  - Manual and automated testing.

All of these stages can be automated.

In my work I use:
- Claude Code - the AI agent.
- GitLab.
- GitLab MCP - for the agent to work with GitLab: reading the task, moving the task to the right status, creating a merge request. For GitHub, `gh` is used instead.
- PHPUnit - for backend testing.

I packaged the whole process into the [taskflow](https://github.com/yenyasinn/taskflow) plugin: the `develop` skill, three subagents and code quality hooks. Although I use Claude Code in my work, the plugin also works in Codex and Kimi Code (experimental for now), and the process itself can be quickly adapted to any other agent. In this article I describe skills and agents. I assume you know how they work.

Plugin repository: [https://github.com/yenyasinn/taskflow](https://github.com/yenyasinn/taskflow)

Although the examples in this article come from Drupal, the plugin itself is tied neither to Drupal nor to PHP: it works with any project and any programming language. Everything that depends on the project and the stack - test and linter commands, rules, stack profiles - is set in the repository settings. The human language is up to you as well: the skill talks to the user in their language, and project rules can be written in any language.

Installation in Claude Code:

```bash
claude plugin marketplace add <path to the taskflow repository>
claude plugin install taskflow@yenyasinn --scope user
```

Usage:

```
/taskflow:init                  # once per project
/taskflow:develop 1234          # task number, a link to it or a text description
```

Each agent can also be run on its own, without the full cycle. This is handy when part of the task was already done by hand, or when you just want a fresh look at a branch:

```
/taskflow:plan 1234                       # draft a plan
/taskflow:plan review .claude/plans/x.md  # independent review of a finished plan
/taskflow:review-code                     # review the branch against its parent
/taskflow:review-code light src/Foo.php   # lighter model, only these files
/taskflow:write-tests                     # tests for the current changes
```

## Project settings

The plugin itself knows nothing about the project. Everything project-specific comes from files in the repository that `/taskflow:init` creates:

- `.claude/taskflow.json` - the tracker and status labels, the parent branch, branch, commit and MR formats, the plan approval mode, test and linter commands, and where the project rules are;
- project rules by role (usually `.claude/taskflow/*.md`) - what to take into account in the plan, how to write code, project review items, test conventions, reminders after the MR. They are written in natural language, in any language.

Besides that, agents read the project's `CLAUDE.md` and stack profiles. For Drupal, the plugin has `references/stacks/drupal.md`: OOP hooks, autowiring, translations, caching, update hooks, choosing the test type. The stack is detected automatically from `composer.json`, `package.json` and so on, and a project can have several stacks.

The skill also works without settings: the tracker and project are detected from `origin`, the parent branch from `origin/HEAD`, task statuses are not changed, and linter checks are off. How to add your own rules is described in "Extending for a project" below.

## Workflow

The `develop` skill describes 9 steps: project settings, getting the task, creating a branch, the plan, implementation, tests, running tests and linters, review, commit and MR. It starts with the phrase "Do NOT skip steps and do NOT change their order", because the model likes to cut corners, and we need the plan to be approved before any code is written and the review to happen after the tests.

The branch is created before the plan, from a fresh parent branch, so that the plan is built on the code the implementation will start from. The parent branch is stored in `git config branch.<branch>.parentBranch`, and the fork point (`git merge-base`) is later used for the diff in tests and review.

![develop skill workflow](/assets/content/2026-11-07-agentic-development-skill/develop_workflow_en.svg)

On the left are the skill steps performed by the main agent, on the right in blue are the subagents. The arrows show what the main agent passes to a subagent and what it gets back.

### Plan

The first thing for any task, regardless of size, is the `plan-architect` subagent. It reads the documentation, studies the code and saves the plan to `.claude/plans/`. Then it does exactly three self-check rounds and records them in a log at the end of the plan. This is done in a separate agent so as not to clutter the context of the main thread.

The main agent checks the formal parts of the plan: the status, the "requirement → step" table and the log with three rounds. If there is no log, the plan is drafted again - rounds cannot be added after the fact.

For non-trivial tasks (DB schema, data migrations, payments, access rights, shared code that many places depend on) an independent plan review is run. The reviewer gets only the task and the path to the plan, without the author's opinion, and runs on `sonnet` - checking the facts and completeness of a finished plan does not need an expensive model. `plan-architect` fixes the findings, and the re-check is done by the same reviewer: it does not need to read the code again. There are no more than two review rounds. For simple tasks this stage is skipped; three self-check rounds are enough there.

A subagent cannot talk to the user, so its prompt says "do not ask questions". Everything that needs a human decision goes into a list of open questions with options. The main agent asks all the questions in **one** `AskUserQuestion` call: whether the user agrees with the plan and what to choose for the open questions. It no longer asks about tests and task status: the test decision is made by the rules and shown in one line of the plan summary, and the status changes automatically.

Whether to ask at all is set by the `planApproval` key: `always` (default), `on-questions` - only if there are open questions or review findings, `never` - the agent picks the recommended option itself and records the decisions in the plan and the MR description. With `on-questions` and `never`, a task from the tracker reaches an MR without a single question to the user.

### Implementation

The main agent does the implementation - it needs the context of the plan and the conversation. Before starting, it reads the project's `general` and `implementation` rules and the Implementation section of the stack profile. Commits are forbidden at this step.

## Why a separate agent does the review

It would seem that the agent wrote the code, so let it check it too. But there are nuances.

First, by the time of the review the main agent has gone through planning, implementation and debugging. It knows what it meant to write and reads the code with the author's eyes, seeing the intent rather than the result. The reviewer starts from a clean slate: all it has is the task, the plan and `git diff`.

Second, a review means reading the changed files in full and finding every place where the changed methods are called. That is tens of thousands of tokens the main conversation does not need. The subagent does all the work on its side and returns a compact report.

Third, the reviewer has a long checklist: from the stack profile (OOP hooks with `#[Hook]` instead of procedural ones, autowiring, translations via `TranslatableMarkup`) and from the project's `general` and `code-reviewer` rules (for us, for example, translations as `msgid`/`msgstr` pairs and static log text instead of string concatenation). There is no point in keeping all of this in the main agent during implementation.

And finally, the reviewer's prompt has rules that reduce false positives. It must read the whole file, not just the diff. The reviewer remembers the project's known false positives in its memory (`memory: local`) and no longer reports them.

The reviewer runs on `opus`, because this is not the place to save. The exception is small changes (up to ~100 lines and no more than three files, without DB schema, payments, access rights, security, cache or shared code): for them `sonnet` and one round are enough.

After the fixes, the review repeats until no critical findings or warnings remain. A repeat round does not start from scratch: the skill continues the same agent via `SendMessage`. The reviewer has already read the code and its context is cached, so a round costs noticeably less than a cold start. The agent is told what was fixed for each finding, and it re-checks the whole set of changes, not just the fixes. To keep the loop from becoming endless, there are no more than three runs. If findings remain, they are passed to the user.

## Writing tests in a separate subagent

The same reasons apply here, plus one more: a test written by the author of the code in the same conversation confirms the author's understanding of the task. If the agent misunderstood a requirement, it will write the test for its own understanding, and the test will be green. The test agent gets the issue number, the path to the plan, `git diff <base>` and, separately, the list of the task's new files (untracked files do not show up in the diff), and decides by itself what to cover. The agent does not see the conversation, so the main agent adds the decisions made during the task to the prompt and asks it to list discrepancies between the code and the intended behavior.

The user is not asked about tests. Tests are always written when logic changes, and always for a bug fix. They are skipped only if the change has no logic: a template, styles, translations, configuration, documentation.

The second reason is that tests require knowing the conventions. The `test-writer` agent must read the document from `docs.tests` (for us, `docs/phpunit-test.md`), which says to pick the lightest test type (Unit over Kernel, Kernel over Functional), to group Kernel scenarios into 1-3 methods because each such test is expensive, that DataProviders must be static, and so on. General Drupal rules are also in the stack profile. The agent designs the list of test methods before writing code.

Writing tests from a finished plan and diff only needs `sonnet`, so that is what the agent runs on. Small test edits (changing expected values, a couple of lines in an existing test) the main agent does itself: on every call the subagent reads the documentation and code again, which is too much for such edits.

Once the tests are written, the main agent runs them itself with the command from `tests.command`: first the new ones, then the existing tests of the affected modules. If a test unrelated to the task fails and is also red on the parent branch, it does not need to be fixed in this task - mentioning it in the report is enough. If the tests could not be run, the agent must say so rather than invent a result.

## Code quality checks and hooks

PHPCS and PHPStan checks are run by the plugin's hooks. Hooks are executed by Claude Code itself, not by the model, so they cannot be "forgotten". And running coding standards checks in hooks rather than in the agent saves tokens: the model only sees the result, and on success it is a single line.

The hooks are enabled only in repositories whose `.claude/taskflow.json` has a `quality` section; elsewhere they do nothing:

```json
{
  "quality": {
    "runner": "auto",
    "include": ["web/modules/custom/*", "web/themes/custom/*"],
    "extensions": ["php", "module", "inc", "install", "theme"],
    "fix": ["./vendor/bin/phpcbf", "--standard=./config/phpcs.xml", "--no-colors"],
    "lint": ["./vendor/bin/phpcs", "--standard=./config/phpcs.xml", "--no-colors"],
    "analyze": ["./vendor/bin/phpstan", "analyze", "--configuration=config/phpstan.neon", "--no-progress", "--no-ansi"]
  }
}
```

- `fix` - auto-fix (phpcbf), runs after each file edit;
- `lint` - style check (PHPCS), after each edit and before the end of the reply;
- `analyze` - static analysis (PHPStan), before the end of the reply. It is too slow to run after every edit;
- `include`, `exclude`, `extensions` - which files to check. These are bash `case` patterns, so `*` also matches `/`: `web/modules/*` also covers `web/modules/contrib/...`. `vendor` and `node_modules` are excluded by default;
- `runner` - where to run the commands. With `auto` they run via `ddev exec` if the repository has `.ddev/` and the project is running, otherwise directly. `ddev` - only via DDEV, `local` - always directly.

In the plugin these are two hooks from `hooks/hooks.json`: `PostToolUse` on `Edit|Write|MultiEdit` checks the file that was just changed, and `Stop`, before the end of the reply, checks all files the session changed. If there are errors, the hook returns them to the agent, and it has to fix them. `Stop` does not touch the developer's permanent uncommitted changes - only what the agent changed is checked. If the project already has its own linter hooks in `.claude/settings.json`, keep only one of them, otherwise every edit will be checked twice.

### Custom checks

Besides the linter and the analyzer, a project usually has something else worth checking automatically. That is what `quality.checks` is for: a list of checks, each with its own file filters. For example, spelling in code and docs, Twig template style and a translation validator over the whole project:

```json
"checks": [
  {"name": "spelling", "command": "node_modules/.bin/cspell --no-progress --no-summary --no-must-find-files",
   "include": ["web/modules/custom/*", "docs/*"]},
  {"name": "twig", "command": ["./vendor/bin/twig-cs-fixer", "lint"],
   "include": ["web/themes/custom/*"], "extensions": ["html.twig"]},
  {"name": "translations", "command": ["php", "scripts/translations-validate.php"],
   "include": ["web/modules/custom/*", "translations/*"], "files": false}
]
```

A per-file check (the default) gets the matching files at the end of the command and runs after each edit. A command can also be a single string - then it runs via `bash -c`, `|` and `&&` work, and the files are substituted where `"$@"` is:

```json
{"name": "spelling", "command": "set -o pipefail; cspell \"$@\" | grep -v Warning"}
```

A whole-project check (`files: false`) runs once before the end of the reply, and only if at least one of its files changed. It sees the whole working tree, including old violations and other people's changes, so its failure is only reported and never blocks the agent. A slow per-file check can also be removed from the after-edit run with `onEdit: false`: the after-edit hook is limited to 60 seconds, the one before the reply to 300.

Each check has its own filters and does not inherit them from `quality`. This is on purpose: spelling should be checked in `.md` files, PHPCS should not.

### The check in the skill

The `Stop` hook fires only at the end of a turn, which may already be after the push. So before the review and before the commit, the skill itself calls `hooks/quality-check.sh` with the task files - this is the main check, and the hooks are a safety net. The script can also be run by hand:

```bash
bash <path to taskflow>/hooks/quality-check.sh web/modules/custom/foo/src/Foo.php
```

The exit code tells the agent what to do next: `0` - the check passed, `1` - there are violations, fix them and run again, `3` - a tool did not start (DDEV is stopped, `vendor` is not installed, the settings JSON is broken), `4` - only whole-project checks failed, and the errors may be outside the task files. With `3` the agent must say so in the report and not present the check as passed. With `4` it fixes only what belongs to the task.

### Loop protection

A hook that blocks the agent easily turns into an endless loop: the agent tries again and again to fix what it cannot fix. So:

- the `Stop` hook blocks again only if the files changed since the last check. If the agent changed nothing, the user gets a one-time message instead of a new block. A change to `.claude/taskflow.json` or the tools' configs (`phpcs.xml`, `phpstan.neon`) triggers a re-check;
- after three failed attempts in one turn, `Stop` lets the agent finish the reply;
- if a tool is unavailable, the check reports that the files were not checked, but does not block the work;
- in legacy code with many old violations, set `quality.fixScope: "new"`: then phpcbf fixes only new files and does not reformat an existing file entirely because of a one-line edit.

In addition, the skill itself says that violations in lines the agent did not touch are not part of the task: it mentions them in the report and does not rewrite unrelated code.

Each file is checked with the settings of the repository it lives in, so the hooks also work in a workspace folder with several repositories.

## GitLab: MCP or CLI

The process talks to GitLab in three places: getting the issue, changing the status label and creating the MR. The labels are set in `tracker.statusLabels`: "in progress" is set after the plan is approved, "in review" after the MR is created. The agent needs API access for this, and there are two ways to give it.

### GitLab MCP

MCP is a protocol through which the agent calls external tools as typed functions. In the project's `.mcp.json` we add a GitLab server:

```json
{
  "mcpServers": {
    "gitlab": {
      "command": "zereight-mcp-gitlab",
      "env": {
        "GITLAB_API_URL": "https://gitlab.example.com/api/v4",
        "GITLAB_PERSONAL_ACCESS_TOKEN": "<token>",
        "GITLAB_READ_ONLY_MODE": "false"
      }
    }
  }
}
```

Do not store the token in the repository - take it from an environment variable or add `.mcp.json` to `.gitignore`. If the agent only needs to read, enable `GITLAB_READ_ONLY_MODE`.

### GitLab CLI

The alternative is the official [glab](https://gitlab.com/gitlab-org/cli). The agent calls it through Bash just like `git`.

Which one to choose? If the team already has a shared `.mcp.json`, MCP is more convenient: calls are typed and there is no text output to parse. But tool descriptions take up context, although Claude Code partly mitigates this with lazy loading (see the `ENABLE_TOOL_SEARCH` option). The skill hardly depends on the choice - only getting the task, creating the MR and changing the status differ. In taskflow, GitLab is accessed via MCP and GitHub via `gh`.

One GitLab MCP trap: `update_issue` with the `labels` parameter replaces the whole set of labels. So the skill takes the task's current labels, replaces only the status label and passes the full set.

## Extending for a project

The overall process is the same for all projects, but each project has its own rules. To teach the agent the specifics of a project, you do not need to touch the plugin: all of it lives in the project repository.

### Rule layers

Rules live in four layers; on a conflict, the upper one wins:

1. the project's `CLAUDE.md` and the documents it imports;
2. project rules by role - the files from the `rules` key in `.claude/taskflow.json`;
3. project stack profiles - the files from `stackProfiles`;
4. the plugin's stack profiles `references/stacks/<stack>.md`, selected by the `stack` key.

For example, the plugin's Drupal profile asks for dependencies to be injected via autowiring, while in our project controllers get them via `ContainerInjectionInterface::create()`. This project rule lives in `general.md` and wins over the plugin profile.

### Rules by role

Project rules are split into files, and each file is read only by the role that needs it. The agent does not spend tokens on other roles' rules, and the file name makes it clear where a new rule goes. The files are listed in the `rules` key:

```json
{
  "rules": {
    "general": [".claude/taskflow/general.md"],
    "plan-architect": [".claude/taskflow/plan-architect.md"],
    "implementation": [".claude/taskflow/implementation.md"],
    "code-reviewer": [".claude/taskflow/code-reviewer.md"],
    "test-writer": [".claude/taskflow/test-writer.md"],
    "plan-review": [".claude/taskflow/plan-review.md"],
    "after-mr": [".claude/taskflow/after-mr.md"]
  }
}
```

The keys are named after roles (subagent keys after the subagents), and the files after the keys. That way it is immediately clear who will follow a rule:

| Key | Read by | What to write |
|---|---|---|
| `general` | everyone | what matters in any task |
| `plan-architect` | the planning agent | what to take into account in the plan |
| `implementation` | the main agent during implementation | how to write code |
| `code-reviewer` | the reviewer | project checklist items |
| `test-writer` | the test agent | project test specifics |
| `plan-review` | the `develop` skill | when a plan needs an independent review |
| `after-mr` | the `develop` skill | what to remind about after the MR is created |

The main trap here is that a rule nobody reads silently has no effect. So the key is chosen by who has to follow the rule.

Let's look at examples from a real Drupal project.

**General rules.** We have several sites on one codebase with `config_split`. The agent does not know that and can easily change the template of one site and forget the others. Every role needs this rule, both in planning and in review:

```markdown
# General

- Several sites on a shared codebase, `config_split`. For each change, decide whether it
  affects all sites; if so, check the templates and configuration of each one.
- Controllers get dependencies via `ContainerInjectionInterface::create()`, not as
  autowired services.
- Translations are always a `msgid` + `msgstr` pair (`docs/translations.md`).
```

**A code rule that the reviewer checks.** Our logs go to a log search system and are grouped by message text, so the text must be static and the values must go into the context. The rule is about writing code, so it goes into `implementation.md`, ideally with an example:

````markdown
# Implementation

## Logging

- **The message text is completely static.** No `@placeholder`, interpolation or
  `sprintf()` in the text.
- **Variable values go in separate context fields**, with keys without `@`.

```php
// WRONG
$this->logger->error('Payment @id was approved, but no handler is registered', ['@id' => $payment->id()]);
// RIGHT
$this->logger->error('A payment was approved, but no handler is registered for it.', ['payment_id' => $payment->id()]);
```
````

But the reviewer does not read `implementation.md`. For it to check this, one line with a reference and a severity in `code-reviewer.md` is enough:

```markdown
# Code review

- Check the rules of `implementation.md` in the diff. A log call where a value is pasted
  into the message text is a WARNING.
```

**When a plan needs a review.** Besides the general signs of a non-trivial task (DB schema, payments, access rights), a project has its own risky areas:

```markdown
# Plan review is needed if

- shared code that affects all sites changes;
- the task is about refunds of money.
```

**Tests and reminders.** Environment specifics that are not worth duplicating in the test documentation, and what the developer has to do by hand after the MR:

```markdown
# Test writer

- Run Functional and ExistingSite only if the task touches them or `SIMPLETEST_BASE_URL`
  is configured.
```

```markdown
# After MR

- If the task changes checkout pages, remind to run the payment scenarios on the test
  environment.
```

Write in these files only what is not in `CLAUDE.md` and the documentation: agents read them in full on every run, and every extra line costs tokens.

### Project documents

Long documents do not need to be copied into the rules. The `docs` key is a "topic → document" map:

```json
"docs": {
  "tests": "docs/phpunit-test.md",
  "quality": "docs/code-quality.md",
  "workflow": "docs/task-workflow.md",
  "translations": "docs/translations.md",
  "logs": "docs/logs.md"
}
```

`tests` is read by the test agent, and by the reviewer if the diff contains tests. `quality` is for the main agent when the settings have no `quality` section and the linters have to be run by hand. `workflow` describes the process for tasks and statuses. Custom topics (`translations`, `logs`) are seen by the planning agent, which pulls them into the plan if the task touches them. Note: only `plan-architect` sees custom topics, so a rule the reviewer must check cannot be passed through `docs` - that is what `rules.code-reviewer` is for.

### Project stack profiles and multiple stacks

A project often has more than one stack: Drupal on the backend and JS on the frontend. List them all, the main one first, and put the stack rules specific to this project into your own profiles:

```json
{
  "stack": ["drupal", "js"],
  "stackProfiles": [".claude/stacks/drupal.md", ".claude/stacks/js.md"]
}
```

A project profile is structured like a plugin profile: General, Plan, Implementation, Review and Tests sections, and each role takes General and its own section:

```markdown
# Stack profile: Drupal (project)

## General

- Every site has its own theme in `web/themes/custom/<site>`; shared templates live in the base theme.

## Plan

- New entity fields need a post update hook and a `config/sync` export for every split.

## Review

- `\Drupal::service()` in a new class is a WARNING, in old code it is not a finding.

## Tests

- Base class for Kernel tests: `Drupal\Tests\my_project\Kernel\ProjectKernelTestBase`.
```

If a rule is needed not by one project but by every project on this stack, its place is in the plugin: `references/stacks/<stack>.md`. A new stack in the plugin is just a new file with the same five sections and its name in the project's `stack`.

## Safeguards in the skill

Some of the rules in our skill appeared after failed runs:

- Never `git add .` - the developer may have their own uncommitted files in the working tree, so only the task files are added to the index, by name.
- Never commit to the parent branch - work always happens in a separate branch.
- For a task from the tracker, the push and the MR are done right away; the plan has already been approved by then. If the task is described in text, the agent asks separately whether to push the branch, because other people see that action.
- If the task is in the `Blocked` status, the agent does not change it itself but asks.
- Hooks run the commands from `.claude/taskflow.json` without asking, so check this file before working on someone else's branch.

A skill is code just like the other files of a project. The overall process lives in the plugin, and the project specifics live in `.claude/taskflow.json` and the role rule files in its repository. Extend them whenever the agent finds a new way to make a mistake: a rule goes into `rules` for the role that made the mistake, and anything that can be checked programmatically goes into `quality.checks`.
