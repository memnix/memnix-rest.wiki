# Contributing

When contributing to this repository, please first discuss the change you wish to make via issue,
email, or any other method with the owners of this repository before making a change.

Please note we have a code of conduct, please follow it in all your interactions with the project.

## Coding Standards

### Commit Messages

We use the [Gitmoji](https://gitmoji.dev/) standard for commit messages. To simplify the process, we use the [Commitizen](https://commitizen-tools.github.io/commitizen/) tool with the [cz-gitmoji](https://pypi.org/project/cz-conventional-gitmoji/) adapter.
It's highly recommended to use the `cz` command to commit your changes.

### Sign your work

In order to get your changes merged, you must sign your commits. Otherwise, your changes will be rejected. To sign your commits, you must use the `git commit -s` command.

## Trunk Based Development

We use the [Trunk Based Development](https://trunkbaseddevelopment.com/) methodology. This means that we only have one long-lived branch, the `main` branch. To contribute, you must create a feature branch from the `main` branch and open a pull request to merge your changes back to the `main` branch.
Please, do not open a pull request from your feature branch to another feature branch.

In order to keep the `main` branch clean, we mostly use the [Squash and Merge](https://docs.github.com/en/github/collaborating-with-pull-requests/incorporating-changes-from-a-pull-request/about-pull-request-merges) strategy. This means that all the commits from your feature branch will be squashed into a single commit before being merged into the `main` branch. If you want to keep the history of your feature branch, you can use the `Rebase and Merge` strategy, but it's not recommended.

Before opening a pull request, make sure to rebase your feature branch on the `main` branch to avoid conflicts. If you have conflicts, you must resolve them before opening the pull request.

### Branch Naming

We use the following naming convention for branches:

- `feature/your-feature-name` for feature branches that add new features to the application.
- `fix/your-fix-name` for fix branches that fix bugs in the application.
- `refactor/your-refactor-name` for refactor branches that refactor the codebase without changing the behavior of the application.
- `chore/your-chore-name` for chore branches that update the build process, the CI/CD pipeline, or any other non-functional aspect of the application.
- `docs/your-docs-name` for docs branches that update the documentation of the application.
- `test/your-test-name` for test branches that add new tests to the application.
- `style/your-style-name` for style branches that update the style of the application.
- `ci/your-ci-name` for ci branches that update the CI/CD pipeline of the application.
- `perf/your-perf-name` for perf branches that improve the performance of the application and benchmark the application.
- `security/your-security-name` for security branches that improve the security of the application.

Keep in mind that the branch name should be in lowercase and use dashes to separate words. The branch name should be descriptive and explain the purpose of the branch.
When opening a pull request, make sure to use the same naming convention for the title of the pull request. The title should be in the form `[#issue-number] branch-type: your-branch-name`.

Depending on the size of the feature, you can create sub-branches from the feature branch. In this case, you must use the same naming convention for the sub-branches. The sub-branches should be named `feature/your-feature-name/your-sub-feature-name`.
If you squash the commits from the sub-branches into a single commit, you must use the same naming convention for the commit message.

### Pull Request Process

1. Ensure any install or build dependencies are removed before the end of the layer when doing a build.
2. Update the README.md with details of changes to the interface, this includes new environment variables, exposed ports, useful file locations and container parameters.
3. Increase the version numbers in any examples files and the README.md to the new version that this Pull Request would represent. The versioning scheme we use is [SemVer](http://semver.org/).

### Code Review

All changes must be reviewed before being merged into the `main` branch. To request a review, you must assign the pull request to a reviewer. The reviewer must review the changes and approve the pull request before it can be merged into the `main` branch.

### Continuous Integration

All changes must pass the continuous integration pipeline before being merged into the `main` branch. The continuous integration pipeline will run the tests, the linters, and the build process to ensure that the changes are valid.

### Release Process

When a new version is ready to be released, a release branch must be created from the `main` branch. The release branch should be named `release/vX.Y.Z` where `X.Y.Z` is the version number of the release. The release branch should be used to prepare the release and fix any issues that may arise before the release. Once the release is ready, the release branch should be merged into the `main` branch and a tag should be created with the version number of the release. The changelog should be updated with the changes that are included in the release. The release should be deployed to the production environment and the release branch should be deleted.

## Code of Conduct

### Our Pledge

In the interest of fostering an open and welcoming environment, we as
contributors and maintainers pledge to making participation in our project and
our community a harassment-free experience for everyone, regardless of age, body
size, disability, ethnicity, gender identity and expression, level of experience,
nationality, personal appearance, race, religion, or sexual identity and
orientation.

### Our Standards

Examples of behavior that contributes to creating a positive environment
include:

* Using welcoming and inclusive language
* Being respectful of differing viewpoints and experiences
* Gracefully accepting constructive criticism
* Focusing on what is best for the community
* Showing empathy towards other community members

Examples of unacceptable behavior by participants include:

* The use of sexualized language or imagery and unwelcome sexual attention or
advances
* Trolling, insulting/derogatory comments, and personal or political attacks
* Public or private harassment
* Publishing others' private information, such as a physical or electronic
  address, without explicit permission
* Other conduct which could reasonably be considered inappropriate in a
  professional setting

### Our Responsibilities

Project maintainers are responsible for clarifying the standards of acceptable
behavior and are expected to take appropriate and fair corrective action in
response to any instances of unacceptable behavior.

Project maintainers have the right and responsibility to remove, edit, or
reject comments, commits, code, wiki edits, issues, and other contributions
that are not aligned to this Code of Conduct, or to ban temporarily or
permanently any contributor for other behaviors that they deem inappropriate,
threatening, offensive, or harmful.

### Scope

This Code of Conduct applies both within project spaces and in public spaces
when an individual is representing the project or its community. Examples of
representing a project or community include using an official project e-mail
address, posting via an official social media account, or acting as an appointed
representative at an online or offline event. Representation of a project may be
further defined and clarified by project maintainers.

### Enforcement

Instances of abusive, harassing, or otherwise unacceptable behavior may be
reported by contacting the project team at <contact@corentings.dev>. All
complaints will be reviewed and investigated and will result in a response that
is deemed necessary and appropriate to the circumstances. The project team is
obligated to maintain confidentiality with regard to the reporter of an incident.
Further details of specific enforcement policies may be posted separately.

Project maintainers who do not follow or enforce the Code of Conduct in good
faith may face temporary or permanent repercussions as determined by other
members of the project's leadership.

### Attribution

This Code of Conduct is adapted from the [Contributor Covenant][homepage], version 1.4,
available at [http://contributor-covenant.org/version/1/4][version]

[homepage]: http://contributor-covenant.org
[version]: http://contributor-covenant.org/version/1/4/