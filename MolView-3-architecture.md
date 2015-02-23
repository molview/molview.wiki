MolView 3 architecture
======================
Over the past year, more and more features have been added to MolView. This has
caused the MolView core to get a little messed up. In order to keep the MolView
core clean, we are going to rewrite it entirely. The new core will be focussed
on providing an API for add-ons so that all actual tools can be developed
independently from the core. This will also enable other programmers and
tinkerers to develop their own add-on. This document contains the full
description of the new MolView 3 architecture proposal.

## SCM and git
A number of things with respect to SCM and git will change in MolView 3. These changes
include the way tasks are managed, how MolView is divided into repositories and
how these repositories are structured.

### GitHub issue tracker

### Repositories
The MolView 3 core is stored in the `molview/molview` repository. All
handwritten documentation is stored in `molview/molview.wiki` and all
generated documentation will be published using GitHub pages on `docs.molview.org`
The official MolView blog is stored in `molview/molview-blog`. News updates,
tutorials and articles will be posted to this Jekyll blog. All modules and
add-ons should be stored in separate repositories using these naming conventions:
- `mvm-*` MolView Module
- `mva-*` MolView Add-on

### Branches
All official repositories should contain these three branches:
- `dev` Branch for active development and the default branch.
- `beta` Branch for beta testing and published on `beta.molview.org`
- `release` Branch for stable releases and published on `molview.org`

Optionally, a `gh-pages` branch can be used to publish generated documentation.
Generated documentation should always be generated from the `release` branch.
Handwritten documentation should aways be stored in a GitHub wiki.

### Git workflow
There are a couple of rules to define how the git branches should be utilized:
1. Pushes to the `dev` branch are only accepted if all automated tests succeed.
2. The `dev` branch should be merged into the `beta` branch when a milestone is reached
3. The `beta` branch can be merged into the `release` branch after a sufficient ammount of time
4. If a bug is detected in the `beta` branch, it should be reported in the GitHub
   issue tracker and added to a milestone. Until the milestone is completed and merged
   into the `beta` branch, the `beta` branch may not be merged into the`release` branch.
