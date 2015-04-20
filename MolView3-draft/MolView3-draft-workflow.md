[semantic versioning]: http://semver.org/

# Workflow
This document contains information about the workflow for the MolView 3 development.
This workflow is required to eliminate the emergence of bugs in released versions
as much as possible.

## Version numbering
Until now, the MolView versioning system has not been well defined. Versions
below MolView 2 have not been tracked using git at all. MolView 3 will start
using [semantic versioning]. This means each version has three numbers
(just like in MolView 2.x, but this time using some rules)
Version tags should contain the text `vMAJOR.MINOR.PATCH`:

1. **MAJOR** version when there are incompatible API changes
2. **MINOR** version when there are backward compatible API changes
3. **PATCH** version when there are backward compatible bug fixes

In this case the API refers to everything directly related to building add-ons
and modules (more about add-ons and modules later)

## GitHub issue tracker
Starting with MolView 3, I want to fully exploit the power of the GitHub issue
tracker. A recap of it's most important features:
- **Issue listing and discussion:** you can view a list of all issues for each
   repository. If you are a GitHub member, you can help solving these issues by
   commenting about your own test results or possible solutions.
- **Milestones:** issues can be assigned to milestones. When a milestone is completed
   the `dev` branch is pulled to the `beta` branch, tagged as minor beta version
   and released as beta version (more about branches later)
- **Commit keywords:** using commit message keywords issues can be closed
   automatically. This way milestone progress and issue state is kept
   up-to-date without extra work.

## Repositories
The MolView 3 core is stored in the `molview/molview` repository. All repository
specific documentation will be stored in the `*.wiki` repository provided by
GitHub (like `molview/molview.wiki`) However, documentation should be written
alongside the associated code as much as possible, so that it is also useful for
developers who dig trough the code. This in-line documentation will be published
on `docs.molview.org` using an HTML documentation generation program.
The official MolView Blog is based on Jekyll and stored in `molview/molview-blog`.

In order to keep all remaining repositories well organized I distinguish three
types of repositories. These repositories should follow the naming conventions
described below unless they already have a specific themselves like MolPad has.

1. **MolView Add-on:** `mva-*` repositories containing an add-on (unique set of
    features which extends the functionality of the UI or improves the UX) and
    associated services (like API server plugins)
2. **MolView Data:** `mvd-*` repositories containing the tools and code that are
    required to manage and make available a specific dataset which is used in
    MolView and stored on the MolView static resources server.
3. **MolView Library:** `mvl-*` repositories containing independent functions,
    components (like an HTML5 canvas widget) or services (like an API server plugin)
    which can be re-used in other add-ons.

## Branches
All official repositories should contain these three branches:
- `dev` Branch for active development and the default branch.
- `beta` Branch for beta testing and published on `beta.molview.org`
- `release` Branch for stable releases and published on `molview.org`

Optionally, a `gh-pages` branch can be used to publish generated documentation.
Generated documentation should always be generated from the `release` branch.
Documentation can optionally be stored in a GitHub wiki.

## Release cycle
This chapter covers the release cycle workflow for the MolView project,
in particular for the core repository. Less critical repositories may use
less strict rules as long as they meet the deployment requirements.

### When commits are pushed to the dev branch
1. Pass all automated tests (recommended but not required)
2. Execute the build process successfully (highly recommended but not required)

### When a milestone is finished
1. Release a potential release candidate
2. Pass all automated tests successfully
3. Execute the build process successfully
4. Merge the `dev` branch into the `beta` branch
5. Publish a `vX.X.0-beta` version (increment minor version)

### When an issue appears in the beta branch
1. Freeze `release` branch until this issue is resolved
2. Report bug in GitHub issue tracker
3. Review bug (add to milestone if there are multiple pending bugs)
4. Solve issue (2 options)
    - Small patches by maintainers
        1. Patch bug directly in the `beta` branch
    - Large patches (which require multiple commits)
        1. Patch bug in separate branch called `issue-GITHUB_ISSUE_NUMBER`
        2. Manually merge the patch into the `beta` branch
            (or using a pull-request when collaborating with multiple developers)
5. Publish `vX.X.0-beta.X` or `vX.X.0-rc.X` version in the `beta` branch
    (increment beta or release candidate version)
6. Merge `beta` branch back into the `dev` branch

### When the beta version has proven to be stable
1. Publish `vX.X.0-rc` version (release candidate)

### When the release candidate is ready for its final release
1. Merge `beta` branch into the `release` branch
2. Release `vX.X.0` version

### When an issue appears in the release branch
1. Report bug in GitHub issue tracker
2. Decide whether the issue is fatal for the stable version
    - Either fix issue in the beta branch (which should also contain the issue)
    - Or apply a **hotfix:**
        1. Patch bug in separate branch called `hotfix-GITHUB_ISSUE_NUMBER`
        2. Manually merge the hotfix into the `release` branch
            (or using a pull-request when collaborating with multiple developers)
        3. Merge the `release` branch into the `beta` branch and the `dev` branch.
        4. Release `vX.X.X` version (increment patch level)
