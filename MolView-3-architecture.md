MolView 3 architecture
======================
This document contains details concerning the MolView 3 architecture. MolView 3
is the next major version of MolView which includes many improvements regarding
internal architecture and future scalability.

Table of Contents
=================
1. [Ideology](#ideology)
    - [Purpose](#purpose)
    - [User interface](#user-interface)
2. [User Interface design](#user-interface-design)
    - [Wireframes](#wireframes)
    - [Control panel](#control-panel)
    - [Search panel](#search-panel)
    - [View container](#view-container)
    - [Dialogs](#dialogs)
    - [Toasts](#toasts)
    - [Guided tour](#guided-tour)
3. [New technologies](#new-technologies)
4. [SCM and git](#scm-and-git)
    - [Version numbering](#version-numbering)
    - [GitHub issue tracker](#github-issue-tracker)
    - [Repositories](#repositories)
    - [Branches](#branches)
    - [Git workflow](#git-workflow)
5. [Backend](#backend)
6. [Add-ons](#add-ons)
7. [Legal policy](#legal-policy)
8. [Official domains](#official-domains)

## Ideology
Over the past year a lot of features have been added to MolView. This has caused
the core to get messed up over time. The MolView 3 core will be rewritten entirely
focused on providing an clean API for add-ons so that all actual tools can be
developed independently from the core. This will hopefully make the core more
durable and scalable. It will also enable other programmers and tinkerers to
develop their own add-ons. Just like the [KISS principle], MolView 3 is pointed
at avoiding unnecessary confusion or complexity.

### Purpose
I believe that in order to rethink the architecture we first have to redefine the
purpose of MolView. Moreover because this has never really been defined properly.

I'd like to think of MolView as a program for non-experts to view data from
experts. MolView is intended for, as its name suggests, viewing (and not reading)
stuff related to molecules. In MolView 2.x you can also construct molecules by
drawing a structural formula, this is called drug design. Future versions
of MolView might also contain tools to model and display [reaction dynamics].
To bring all these features to the user, MolView also requires a bit of [computational
chemistry]. I expect that this subject will be of more importance in the future.

Thus MolView has three main fields of interest:

1. [Molecular graphics]: enable the user to find and view complex data in an intuitive way
2. [Molecular modeling]: enable the user to perform complex molecular modeling easily
3. [Computational chemistry]: enable the user to use computational chemistry without
    having to face its complexity (mainly trough molecular graphics and molecular modeling)

### User interface
As MolView 3 will have a fully rewritten core and architecture, it will also have
a redesigned user interface. The main reason for this is scalability. The current
design is not bad at all but it does not provide much extra space for new tools.
The new design will be focused on solving this problem. The next chapter contains
information about which elements and layouts will be used.
The [Material Design] guidelines are to be used as inspiration for the user interface
design. There are however a few MolView specific design rules:

1. **Animations:** where Material Design focuses on animations to make the user interface
    more understandable, MolView focuses on responsiveness and usability as the
    MolView 3 user interface will be designed for frequent usage. Therefore
    animations will be reduced to a minimal or even left out in MolView as they
    slow down the user experience.
2. **Color:** the design of MolView has evolved from a very dark
    design over a year ago to a much lighter design right now. This trend will
    be continued in MolView 3. While shades of white will be used for background
    colors and shades of black for foreground colors, bright colors like red,
    green, blue, yellow and orange will be added to apply meaning to the user
    interface. Therefore there will be no primary color in the user interface
    like orange in older versions of MolView.
3. **Transparency:** MolView 3 will only use transparency for one purpose:
    uniting different superposed user interface components so that the user
    does not get the feeling of leaving one part of the application for another.
    This composition should only be applied if the different components do clearly
    have something in common like a dialog and the default application view.
4. **Hover effects:** hover effects are commonly left out in modern designs as they
    do not work on touch devices. But even so, MolView will still be using it as
    it provides feedback for users with a mouse pointer. In contrast to many
    application which do use hover effects, hover styles in MolView will be
    clearly visible so that they can truly enhance the comprehensibility
    of the users interface.
5. **Borders and shadows:** borders and shadows are used to separate different
    user interface elements. Until now, borders have been used more because they
    provide a crisp and flat separation whereas shadows can make the application
    appear more blurry. In MolView 3, shadows will be used more extensively
    in order to add emphasis to focused or top-level elements (combined with transparency)
    Borders, and more preferably color contrast, will continue to be used as
    separation between user interface elements. A shadow should have a slightly
    different hue than the surrounding colors while a border should be colored
    with a strongly deviating hue.

## User Interface design
This chapter contains information about the elements and layouts used in the
user interface design.

### Wireframes

### Control panel

#### Main-menu
The main-menu is intended for all actions which concerns something else than
just what you are doing inside MolView. Therefore the main-menu will contain
all file actions like saving and loading data in the Cloud (like Google Drive
and Dropbox) or on your local machine. It will likely contain the tools for
embedding views (which is a core element)

#### Quick access toolbar
#### Ribbon
##### Sub tabs
##### Context tabs
##### Start tab
#### Tab page
##### Tab page groups
##### Tab page widgets

### Search panel

### View container
#### View components
#### View compositions
#### View event handling

### Dialogs

### Toasts

### Guided tour

## New technologies
### Shadow DOM
### CSS normalization
### Event normalization
### ES6 and Traceur
### Web manifest
### Go language

## SCM and git
A number of things with respect to SCM and git will change in MolView 3. These changes
include the way the project is managed, how it is divided into repositories and
how these repositories are structured.

### Version numbering
Until now, the MolView versioning system has not been well defined. Versions
below MolView 2 have not been tracked using git at all. MolView 3 will introduce
[semantic versioning]. This means each version has three numbers
(just like in MolView 2.x, but this time with strict rules)
Version tags will contain the text `vMAJOR.MINOR.PATCH`:

1. **MAJOR** version when there are incompatible API changes
2. **MINOR** version when there are backward compatible API changes
3. **PATCH** version when there are backward compatible bug fixes

In this case the API refers to everything directly related to building add-ons
and modules (more about add-ons and modules later)
All MolView repositories should honor this numbering system so we can handle
add-on and module dependencies smoothly.

### GitHub issue tracker
Starting with MolView 3, I want to fully exploit the power of the GitHub issue tracker.
A recap of it's most important features:
- **Issue listing and discussion:** you can view a list of all issues for each
   repository. If you are a GitHub member, you can help solving these issues by
   commenting about your own test results or possible solutions.
- **Milestones:** issues can be assigned to milestones. When a milestone is completed
   the `dev` branch is pulled to the `beta` branch, tagged as minor beta version
   and released as beta version (more about branches later)
- **Commit keywords:** using commit message keywords issues can be closed
   automatically. This way milestone progress and issue state is kept
   up-to-date without extra work.

### Repositories
The MolView 3 core is stored in the `molview/molview` repository. All
handwritten documentation is stored in `molview/molview.wiki` and all
generated documentation will be published using GitHub pages on `docs.molview.org`
The official MolView blog is stored in `molview/molview-blog`. News updates,
tutorials and articles will be posted to this Jekyll blog. All add-ons, libraries
and datasets should be stored in separate repositories. All these repositories
should follow the naming conventions defined below except when the repository
has a special name for itself (like MolPad and Splot)
- `mva-*` MolView Add-on (unique set of features integrated in the UI)
- `mvl-*` MolView Library (set of functions imported by multiple add-ons)
- `mvd-*` MolView Data (dataset stored on the MolView static data server)

### Branches
All official repositories should contain these three branches:
- `dev` Branch for active development and the default branch.
- `beta` Branch for beta testing and published on `beta.molview.org`
- `release` Branch for stable releases and published on `molview.org`

Optionally, a `gh-pages` branch can be used to publish generated documentation.
Generated documentation should always be generated from the `release` branch.
Handwritten documentation should aways be stored in a GitHub wiki.

### Git workflow
There are a couple of rules to define how the git branches should be utilized.
These rules are defined in this section.

**When commits are pushed to the dev branch:**

1. It's highly recommended but not required to pass all automated tests before committing
2. The build script must exit successfully before the push is accepted

**When a milestone is finished:**

1. The `dev` branch should be merged into the `beta` branch
2. All automated tests must pass before the merge can be completed
3. A new minor version should be released (reset patch level)

**When a bug is detected in the beta branch:**

1. Freeze `release` branch until this issue is resolved
2. Report bug in GitHub issue tracker
3. Review bug (add to milestone if there are multiple pending bugs)
4. Solve issue (2 options)
    - Small patches by admins
        1. Fix bug in the `beta` branch
        2. Merge `beta` branch back into the `dev` branch
    - Large patches (requiring multiple commits)
        1. Fix bug in separate branch called `issue-GITHUB_ISSUE_NUMBER`
        2. Create pull-request to merge the issue branch into the `beta` branch
        3. Repository admin reviews pull-requests
        4. Pull-request is closed and issue branch is deleted
5. Release patched version in `beta` branch

**When the beta branch has proven to be stable:**

1. The `beta` branch should be merged into the `release` branch
2. The API docs should be regenerated and published online

## Add-ons
### API wrappers
### Nested Add-ons
### Dependencies
### Distribution

## Backend
### Serving HTML content
### Versioning
### Caching

## Legal policy

## Official domains

- `static.molview.org` object storage for all static resources
- `cod.molview.org` domain for custom COD mirror
- `api.molview.org` domain for all server-side APIs (contains beta and release APIs)
- `app.molview.org` domain for the deployment of the release core
- `beta.molview.org` domain for the deployment of the beta core
- `docs.molview.org` domain for all (auto-generated) documentation
- `blog.molview.org` domain for the official MolView blog
- `www.molview.org` domain for the MolView frontpage
- `molview.org` redirected to `www.molview.org`
- `molview.com` redirected to `www.molview.org`

[KISS principle]: http://en.wikipedia.org/wiki/KISS_principle
[reaction dynamics]: http://goldbook.iupac.org/R05170.html
[molecular graphics]: http://goldbook.iupac.org/MT06970.html
[molecular modeling]: http://goldbook.iupac.org/MT06971.html
[computational chemistry]: http://goldbook.iupac.org/CT06952.html
[material design]: http://www.google.com/design/spec/material-design/introduction.html#introduction-goals
[semantic versioning]: http://semver.org/
