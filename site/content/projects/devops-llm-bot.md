+++
author = "Deep Mehta"
title = "DevOps LLM Bot"
date = "2023-10-21"
description = "A GitHub App that proposes build and test workflows for review."
tags = [
    "devops",
    "github-actions",
    "llm",
    "probot"
]
+++

DevOps LLM Bot is a GitHub App that proposes GitHub Actions workflows for building and testing a repository. It uses the repository's file structure, languages, dependencies, and the request in a GitHub issue to draft the workflow.

The bot opens a pull request for a maintainer to review. Maintainers can request revisions in a pull request comment before deciding whether to merge. The project is scoped to build and test workflows, not deployment.

{{< notice info "Project Artifacts & Details" >}}
**Repository:** [DevOps LLM Bot](https://github.com/deep-mm/devops-llm-bot)

**Example:** [Bot-generated build workflow pull request](https://github.com/deep-mm/myExpressApp/pull/40)

**Release:** [v0.1](https://github.com/deep-mm/devops-llm-bot/releases/tag/v0.1)

**Technology:** GitHub Actions, Node.js, Probot, OpenAI
{{< /notice >}}
