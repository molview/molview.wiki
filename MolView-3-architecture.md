MolView 3 architecture
======================
This document contains details concerning the MolView 3 architecture. MolView 3
is the next major version of MolView which includes many improvements regarding
internal architecture and future scalability.

Table of Contents
=================
1. [Ideology](#ideology)
    - [Purpose](#purpose)
    - [User Interface](#user-interface)
2. [User Interface design](#user-interface-design)
    - [Wireframes](#wireframes)
    - [Control panel](#control-panel)
    - [Search panel](#search-panel)
    - [View container](#view-container)
    - [Dialogs](#dialogs)
    - [Toasts](#toasts)
    - [Guided tour](#guided-tour)
3. [Core features](#core-features)
4. [Infrastructure](#infrastructure)
5. [Add-on API](#add-on-api)
6. [Project management](#project-management)
    - [Version numbering](#version-numbering)
    - [GitHub issue tracker](#github-issue-tracker)
    - [Repositories](#repositories)
    - [Branches](#branches)
    - [Git workflow](#git-workflow)
7. [Continuous Integration](#continuous-integration)
8. [Code style guide](#code-style-guide)
9. [Official domains](#official-domains)

[KISS principle]: http://en.wikipedia.org/wiki/KISS_principle
[reaction dynamics]: http://goldbook.iupac.org/R05170.html
[molecular graphics]: http://goldbook.iupac.org/MT06970.html
[molecular modeling]: http://goldbook.iupac.org/MT06971.html
[computational chemistry]: http://goldbook.iupac.org/CT06952.html
[material design]: http://www.google.com/design/spec/material-design/
[cards]: http://www.google.com/design/spec/components/cards.html
[semantic versioning]: http://semver.org/
[Piwik]: http://piwik.org/
[JSDoc]: http://usejsdoc.org/
[JSDoc3 Bootstrap]: https://github.com/alivedise/jsdoc3-bootstrap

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

1. [Molecular graphics]: enable the user to explore complex data in an intuitive way
2. [Molecular modeling]: enable the user to perform complex molecular modeling easily
3. [Computational chemistry]: enable the user to use computational chemistry without
    having to face its complexity (mainly trough molecular graphics and molecular modeling)

### User Interface
As MolView 3 will also have a redesigned user interface. The main reason for this
is scalability. The current design is not bad at all but it does not provide much
extra space for new tools. The new design will be focused on solving this problem.
The next chapter contains information about which elements and layouts will be used.
The [Material Design] guidelines are to be used as inspiration for the user interface
design. There are however a few MolView specific design rules:

1. **Animations:** while Material Design focuses on animations to make the user
    interface more understandable, MolView focuses on responsiveness and usability
    as the MolView 3 user interface will be designed for frequent usage. Therefore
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
This chapter contains information about the elements and layouts which are used
in the MolView 3 user interface design.

- **Control panel:** provides access to all tools.
    - **Main-menu:** intended for all primary data sharing features including
        loading, saving, exporting, embedding and presenting data.
    - **Quick access toolbar:** intended for quick access to core features including
        - **Undo/redo tools:** all significant changes to the view data are recorded
            and you navigate trough these changes using the undo and redo tool
            (layout changes are not recored, instead the right views are
            automatically opened when navigating back to different view data)
        - **Search tool:** provides access to a separate search page
    - **Ribbon:** tabbar containing tabs which provide access to a tool panel.
        - **Start tab:** the first tab is called the *Start* tab. This tab contains
            all tools you need to find your way around in MolView. The start tab
            includes tools to manage and launch add-ons, edit your local settings
            and view interactive add-on documentation.
        - **Child-tab:** tabs can be connected to other tabs as child-tabs.
            Child-tabs are hidden by default but can be accessed using built-in
            buttons in the parent tab. Child-tabs have a different design than
            parent tabs.
        - **Tab context:** tabs defined by add-ons are only displayed when the
            defined context is active. While it is possible to bind tabs to the
            global context, most tabs are only useful for certain views. The sketch
            tab for example, is only useful when a small molecule is currently loaded.
        - **Tool panel groups:** widgets inside tool panels are organized using
            groups. Each group should have its own label and groups a specific
            category of tools.
    - **Notification bar:** main bar for all notifications. Notifications will
        generally be displayed using small pop-up messages. The notification
        bar can additionally contain permanent notifiers like an icon that
        indicates if your work has been saved to the cloud.
- **Search page:** this page covers the entire application with a search interface.
    You can only access this page using the search tool in the quick access toolbar.
    - **Return button:** button to return to the main application view. This
        button has a fixed position in the top-left corner of the screen.
    - **Primary text input:** input field for search queries. This element is displayed
        next to the return button and has a fixed position. As you enter your query,
        a list of possible records from various databases is displayed below this
        text entry (this list has a static position) If the text input is empty,
        a list of recent queries is displayed below the text input.
    - **Cards:** all other information in the search page is displayed using [cards].
        - **Dataset card:**
        - **Advanced search card:**
        - **Record preview card:**
        - **Record detail card:**
        - **Data collection card:**

### Dialogs
### Notifications
### Guided tour

### View container
#### View components
##### Layout composition
##### Event handling
#### Layout assembly
#### Small screens

## Core features
### CSS normalization
### Event normalization
### ES6 and Traceur
### Web manifest
### Localization
### Data storage
### Pseudo users
#### Playback user interaction
#### Team collaboration
### Client-side storage
### Data hub

### Analytics
Google Analytics will be replaced with [Piwik].

### Browser navigation
The native browser navigation can be used to navigate between different data entries
and to show and hide dialogs (which is particularly useful on small devices with
a built in return button such as Android devices) Dialogs have a unique ID which
is contained in the URL as a fragment identifier.

### Sharing information
You can share information by providing an identifier in the URL.
There are two kinds of identifiers:
1. Database index for a certain data record
2. File ID of a cloud hosted JMV file (JSON MolView data)

## Infrastructure
### Piwik
### CloudFlare
### Object storage
#### Updating data
#### Versioning
### API server
#### Dokku
#### Deployment
#### Versioning
#### Depreciation
#### Caching
### Application domain

### JSDoc
The [JSDoc3 Bootstrap] template for [JSDoc] will be used to publish documentation,
which is formatted using the JSDoc3 format, on `docs.molview.org`.

## Add-on API
### API adapters
### Add-on nesting
### Dependencies
### Distribution
### Data repositories

## Project management
This chapter describes the project management changes under MolView 3.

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
The MolView 3 core is stored in the `molview/molview` repository. All repository
specific documentation will be stored in the `*.wiki` repository provided by
GitHub (like `molview/molview.wiki`) However, documentation should be written
alongside the associated code as much as possible, so that it is also useful for
developers who dig trough the code. This in-line documentation will be published
on `docs.molview.org` using an HTML documentation generation program.
The official MolView Blog is based on Jekyll and stored in `molview/molview-blog`.

In order to keep all remaining repositories well organized we distinguish three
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

### Branches
All official repositories should contain these three branches:
- `dev` Branch for active development and the default branch.
- `beta` Branch for beta testing and published on `beta.molview.org`
- `release` Branch for stable releases and published on `molview.org`

Optionally, a `gh-pages` branch can be used to publish generated documentation.
Generated documentation should always be generated from the `release` branch.
Documentation can optionally be stored in a GitHub wiki.

### Git workflow
This chapter covers the git workflow used inside the MolView project,
in particular for the core repository. Less critical repositories may use
less strict rules as long as they meet the deployment requirements.

#### When commits are pushed to the dev branch
1. Pass all automated tests (recommended but not required)
2. Execute the build process successfully (highly recommended but not required)

#### When a milestone is finished
1. Release a potential release candidate
2. Pass all automated tests successfully
3. Execute the build process successfully
4. Merge the `dev` branch into the `beta` branch
5. Publish a `vX.X.0-beta` version (increment minor version)

#### When an issue appears in the beta branch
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

#### When the beta version has proven to be stable
1. Publish `vX.X.X-rc` version (release candidate)

#### When the release candidate is ready for its final release
1. Merge `beta` branch into the `release` branch
2. Release `vX.X.0` version

#### When an issue appears in the release branch
1. Report bug in GitHub issue tracker
2. Decide whether the issue is fatal for the stable version
    - Either fix issue in the beta branch (which should also contain the issue)
    - Or apply a **hotfix:**
        1. Patch bug in separate branch called `hotfix-GITHUB_ISSUE_NUMBER`
        2. Manually merge the hotfix into the `release` branch
            (or using a pull-request when collaborating with multiple developers)
        3. Merge the `release` branch into the `beta` branch and the `dev` branch.
        4. Release `vX.X.X` version (increment patch level)

## Continuous Integration
### Gulp
### Travis-CI

## Code style guide
- JavaScript
- SCSS
- Go

## Official domains
This chapter contains a summary of all official domains that will be used to publish
MolView 3.

- `piwik.molview.org` Piwik server for usage analytics
- `static.molview.org` Object storage with S3 compatible API
- `api.molview.org` API server (contains all supported API versions)
- `app.molview.org` Endpoint for the release core
- `beta.molview.org` Endpoint for the beta core
- `docs.molview.org` All (auto-generated) documentation
- `blog.molview.org` Official MolView blog
- `www.molview.org` MolView homepage
- `molview.org` redirected to `www.molview.org`
- `molview.com` redirected to `www.molview.org`
