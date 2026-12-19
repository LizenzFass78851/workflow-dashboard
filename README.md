# Workflow Dashboard
Dashboard for my Workflows 

## Information
> [!NOTE]
> See [targets.md](./targets.md) for the current workflow status.

## Disclaimer
> [!WARNING]
> Most of the code in this repository is AI-generated. The core functionality has been tested, but this does not guarantee that it is error-free or suitable for every environment. Review and test changes before relying on them.

## Using your own repositories
> [!CAUTION]
> You can adapt the included target files and workflows for your own repositories. Keep the target list and trigger frequency reasonable: triggering many repositories at once or too often can create excessive workflow runs and Dependabot update jobs or pull requests, consume Actions minutes, and hit GitHub API limits.

## Personal access token
> [!IMPORTANT]
> The workflow reads the token from the `TOKEN` Actions secret. Use a classic personal access token with the `repo` scope and access to every target repository. This scope is needed to dispatch workflows and trigger Dependabot updates, including in private repositories. Store the token as a GitHub Actions secret; never add it to the target files or commit it to the repository.
