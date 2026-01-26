# skills

Common skills I use with my coding agents. I try to keep it minimal and focused on my personal workflow.

## Workflow

### Project Setup

I first initialize my project for AI-assisted development using the following skills, depending on the type of project.

#### Skills: 

* [dev-flutter-init](./dev-flutter-init/SKILL.md) to create `AGENTS.md` file at the root of each Flutter project.
* [dev-dart-init](./dev-dart-init/SKILL.md) to create `AGENTS.md` file at the root of each Dart-only project.

#### Output:

* `[path-to-project]/AGENTS.md`

### Feature Development Steps

My project is broken down into features, each defined by a Product Requirements Document (PRD). The development of each feature follows the following steps.

#### Feature initiation 

The first step is to write a clear Product Requirements Document (PRD) that outlines the feature to be developed, including a set of user stories with acceptance criteria.

##### Skills: 

* [prd-from-prompt](./prd-from-prompt/SKILL.md) writes a document from a feature description and clarifying questions
* [prd-from-screenshot](./prd-from-screenshot/SKILL.md) writes a document by analyzing screenshots

##### Output:

* `tasks/prd-[feature-name].md`

#### Feature development

##### Initialization

The next step is to convert the PRD into a structured JSON format that the autonomous agent can use to track progress and manage development tasks.

###### Skills: 

* [dev-feature-init](./dev-feature-init/SKILL.md) defines a new branch, generates a `prd.json` file from the PRD markdown. Archives existing `prd.json` and `progress.txt` of existing feature if any.

###### Output:

* `prd.json`
* `archive/[previous-feature]/prd.json|progress.txt` if any

##### Develop the next user story

The next steps are to implement the user stories defined in the PRD, one at a time, while updating the progress log to reflect completed work and any learnings.

###### Skills: 

* [dev-feature-us](./dev-feature-us/SKILL.md) starts from the highest priority uncompleted user story in `prd.json`, implements it, runs quality checks, wait for user review, updates `prd.json` and `progress.txt`, and commits the changes.
* [dev-dart-patterns](./dev-dart-patterns/SKILL.md) exposes common Dart development patterns to be used when developping Dart programs.
* [dev-flutter-patterns](./dev-flutter-patterns/SKILL.md) exposes common Flutter development patterns to be used when developping Flutter apps with Riverpod.

###### Output:

* updated codebases with the user story implemented
* `prd.json` with updated `completed: true` for finished stories
* `progress.txt` with detailed progress reports and lessons learned
* new commit 

##### Repeat until feature completion

Repeat the previous step until all user stories in the PRD are marked as completed.

###### Output:

* `prd.json` contains all user stories with `completed: true`
* feature branch merged into main

## About

These skills are based on existing skills but tweaked for my personal workflow:

* [snarktank/ralph](https://github.com/snarktank/ralph/tree/main/skills)
* [davila7/claude-code-templates](https://github.com/davila7/claude-code-templates/tree/main/cli-tool/components/skills)

