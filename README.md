# skills

Common skills I use with my coding agents. I try to keep it minimal and focused on my personal workflow.

## Workflow

### 01 - Write the PRD

The first step is to write a clear Product Requirements Document (PRD) that outlines the feature to be developed, including user stories and acceptance criteria.

#### Skills: 

* [prd-from-prompt](./prd-from-prompt/SKILL.md) writes a document from a feature description and clarifying questions
* [prd-from-screenshot](./prd-from-screenshot/SKILL.md) writes a document by analyzing screenshots

#### Output:

* `tasks/prd-[feature-name].md`

### 02 - Init dev : create a json status file to track the progress

The next step is to convert the PRD into a structured JSON format that the autonomous agent can use to track progress and manage development tasks.

#### Skills: 

* [dev-init](./dev-init/SKILL.md) creates a new branch, generates a `prd.json` file from the PRD markdown. Archives existing `prd.json` and `progress.txt` of existing feature if any.

#### Output:

* new branch `agent/[feature-name-kebab-case]`
* `prd.json`
* `archive/[previous-feature]/prd.json|progress.txt` if any

### 03 - Develop the user stories one by one and update the status file

The final step is to implement the user stories defined in the PRD, one at a time, while updating the progress log to reflect completed work and any learnings.

#### Skills: 

* [dev-next-us](./dev-next-us/SKILL.md) starts from the highest priority uncompleted user story, implements it, runs quality checks, updates `prd.json` and `progress.txt`, and commits the changes.
* [dev-patterns-dart](./dev-patterns-dart/SKILL.md) exposes common Dart development patterns to be used when developping Dart programs.
* [dev-patterns-flutter](./dev-patterns-flutter/SKILL.md) exposes common Flutter development patterns to be used when developping Flutter apps with Riverpod.

#### Output:

* `prd.json` with updated `completed: true` for finished stories
* `progress.txt` with detailed progress reports
* new commits for each implemented user story

## About

These skills are based on existing skills but tweaked for my personal workflow:

* [snarktank/ralph](https://github.com/snarktank/ralph/tree/main/skills)
* [davila7/claude-code-templates](https://github.com/davila7/claude-code-templates/tree/main/cli-tool/components/skills)

