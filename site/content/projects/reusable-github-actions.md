+++
author = "Deep Mehta"
title = "Reusable GitHub Actions for Azure"
date = "2021-12-23"
description = "An example of sharing deployment steps across environments in GitHub Actions."
tags = ["azure", "devops", "github-actions"]
+++

Copying the same deployment steps into separate development, QA, and production jobs makes them harder to keep in sync. I built this example to show how to share that logic in GitHub Actions while keeping each environment's values separate.

- **Composite action:** Package common steps, such as loading environment-specific variables and creating an Azure resource group, as a reusable step.
- **Reusable workflow:** Call the same deployment workflow for each environment and pass the target environment as an input.

**Repository:** [TaskgroupGitHubWorkflow](https://github.com/deep-mm/TaskgroupGitHubWorkflow)

**Write-up:** [Taskgroup in GitHub Workflow]({{< relref "/posts/github-template" >}})
