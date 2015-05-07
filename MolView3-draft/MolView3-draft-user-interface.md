[tabs]: http://www.google.com/design/spec/components/tabs.html
[card]: http://www.google.com/design/spec/components/cards.html
[list]: http://www.google.com/design/spec/components/lists.html
[toasts]: http://www.google.com/design/spec/components/snackbars-toasts.html
[grid list]: http://www.google.com/design/spec/components/grid-lists.html
[data table]: http://www.google.com/design/spec/components/data-tables.html
[whiteframe]: http://www.google.com/design/spec/layout/structure.html#structure-whiteframes

# User Interface
This document contains information about the elements and layouts which are used
in the MolView 3 user interface.

## Control panel
The control panel provides access to all tools and is shown at the top of the
page. The control panel contains a number of elements:

- **Main-menu:** drawer menu for all primary data sharing features
    including loading, saving, exporting, embedding and presenting data
- **Quick access tray:** button strip for quick access to primary core features
    - **Search:** provides access to the [search layer](#search-layer)
    - **Undo/redo:** all significant changes to the view data are recorded.
        You can navigate trough these changes using the undo and redo buttons
        (layout changes are not recored, instead the right views are
        automatically opened when navigating back to different view data)
- **Ribbon:** bar containing [tool tabs](#tool-tabs)

## Tool tabs
Tool tabs are [tabs] containing a specific set of tools.

**Start tab:** the first tab is called the *Start* tab. This tab contains
all tools you need to find your way around in MolView. The start tab
includes tools to manage and launch add-ons, edit your local settings
and view interactive add-on documentation.

**Sub-tab:** child tabs can be used to organize tools which do not fit in the
primary tab. Sub-tabs can be accessed using built-in buttons in the primary tab.

**Tab context:** tabs defined by add-ons are only displayed when the
specified add-on context is active. While it is possible to bind tabs to
the global context, most tabs are only useful for certain views. The sketch
tab for example, is only useful when a small molecule is loaded.

**Tool panel groups:** widgets inside tool panels are organized using
groups. Each group has its own label and groups a specific category of tools.

## Search layer
The search layer is a separate interface layer in MolView containing all search
tools. You can access this layer using the search tool in the quick access toolbar.
The primary search component is the search box. The search box is always
displayed in the top-left corner of the screen and contains four main elements:

1. **Return button:** button to return to the main application view
2. **Search domain button:** button to edit the current search domain
3. **Search input:** input field for [search queries](#search-queries)
4. **Autocomplete list:** list of suggestions for the search query
5. **Tool tray:** button strip for accessing search tools
    - **Clear search input:** utility tool for quickly erasing the search keywords
        (you have to click it twice to erase the dataset directives)
    - **Sorting options:** modify how search results are sorted and displayed
        (table/grid, pagination/infinite scroll, quick details)
    - **Archive search query:** save the current search query (and search results)
        to the search archive. The search archive is saved in your browser and
        can be synced with all files you edit in MolView

Based on the search query entered in the search input a number of other
components is displayed. All basic components are described below.

### Search domains card

| **Purpose** | Show list of search domains (categories and datasets)
|------------:|:----------------------------------------------------------------
| **Layout**  | Title, [list]
| **Shown**   | When the search domain is unspecified
| **Where**   | Below the search box
| **Style**   | [Card], [whiteframe],
| **Sizes**   | Medium, portrait

### Search methods card

| **Purpose** | Show list of search methods for the specified search domain
|------------:|:----------------------------------------------------------------
| **Layout**  | Title, logo, description, links, [list]
| **Shown**   | When the search method is unspecified
| **Where**   | Below the search box
| **Style**   | [Card], [whiteframe],
| **Sizes**   | Medium, portrait

### Complex search sheet

| **Purpose** | Provide generic interface for complex dataset search queries
|------------:|:----------------------------------------------------------------
| **Layout**  | Header, search widget stack, submit button
| **Shown**   | When a complex search query is edited
| **Where**   | Below the search box
| **Style**   | Transparent division
| **Sizes**   | Large, portrait

### Record preview tile

| **Purpose** | Preview records using minimal uniquely identifiable content
|------------:|:----------------------------------------------------------------
| **Layout**  | Headline (uniquely identifiable), record ID, body, view/details button
| **Shown**   | When a search query is executed and a list of records is found
| **Where**   | In a [grid list] below the search box
| **Style**   | [Whiteframe], centered title
| **Sizes**   | Small, portrait (thumbnail oriented) or landscape (summary oriented)

### Record suggestion card

| **Purpose** | Display basic information about a single data record
|------------:|:----------------------------------------------------------------
| **Layout**  | Thumbnail, record title, record ID, description, view/details button
| **Shown**   | When the search query matches a single record
| **Where**   | Next to (to leave space for the autocomplete) or below the search box
| **Style**   | [Card], [whiteframe]
| **Sizes**   | Medium, landscape

### Record table

| **Purpose** | Show specific information from a lot of records
|------------:|:----------------------------------------------------------------
| **Layout**  | Record ID, title (uniquely identifiable), selected data columns
| **Shown**   | When a search query is executed and a list of records is found
| **Where**   | Below the search box
| **Style**   | [Data table], horizontal row borders
| **Sizes**   | Large, portrait

### Record detail card

| **Purpose** | Display homogeneous information fragment of a data record
|------------:|:----------------------------------------------------------------
| **Layout**  | Detail title, homogeneous (simplified) piece of content, expand button
| **Shown**   | When record details are requested
| **Where**   | Below the search box together with other record detail cards
| **Style**   | [Card], [whiteframe]
| **Sizes**   | Medium, portrait

### Record sorting box

| **Purpose** | Provide quick interface for sorting collections of records
|------------:|:----------------------------------------------------------------
| **Layout**  | Title, columns containing sort options, close button
| **Shown**   | When the sort tool is activated
| **Where**   | Below the search box, above the record collection
| **Style**   | [Whiteframe]
| **Sizes**   | Medium, landscape

## Search queries
Search queries consist of three parts.

1. **Search domain:** dataset which will be searched.
    - Name of a database or dataset: *RCSB*, *PubChem compounds*
    - Search category: *proteins*, *compounds*
    - All data: search trough all datasets at once
2. **Search method:** the function which is used to search the data inside the
    domain, full text search is the default search method
3. **Search parameters:** input values required for the specified search method,
    search methods containing multiple parameters usually edited using a
    [complex search sheet](#complex-search-sheet).

**Search query syntax:** `.$domain.$method: $defaultValue $key=$value`

**Examples**
- **Search for benzene in all datasets:** `.all.fulltext: q=benzene` or `benzene`
- **Super structure search:** `.pubchem-compounds.super-structure: cid=241`
- **Launch RCSB advanced search:** `.rcsb.advanced:`

# Dialogs
Each dialog has a unique ID (snail case name) Dialog titles use big typography.
Dialog action buttons are displayed at the bottom right corner and are the only
way to close a dialog. Dialogs must always have some padding to distinguish them
from external pages on small screens.
Dialogs should only be used when strictly necessary to keep the user interface
intuitive and attract the users attention.

**Use dialogs:**
- Unavoidable choices
- Steps in a complex procedure
- User preferences and explicit settings
- For a big control widget such as the table of elements

**Do not use dialogs:**
- Advanced tools (use sub-tabs when possible)
- To display read-only information (avoid read-only information altogether)

# Notifications
MolView 3 displays notifications using [toasts]. Toasts are displayed in the
bottom right corner of the screen so that they are in the way of other content
as little as possible. Choices which can be avoided can also be displayed using
this notification system. There are four kinds of notifications:

1. **Progress:** (key color green) progress of a process (using a progress bar)
2. **Information:** (key color blue) information (and a related action)
3. **Warning:** (key color yellow) non-critical malfunctions
4. **Error:** (key color red) critical malfunctions

Notifications have a dark background color. Notifications do not use icons.
The notification key color is used for foreground elements such as text, buttons,
a progress bar or a spinner.

# Guide
In order to get new users started, MolView 3 has a fully integrated guide which
acts as a manual and a tutorial at the same time. The guide aims at demonstrating
features by providing a step-by-step explanation of how to use them and the ability
to execute those steps while reading the guide. In the future the guide may be used
for other purposes than explaining the user interface itself. The guide should not
be used to explain extensive background information.

The guide is divided into small sections which are organized using chapters.
Chapters can be nested if necessary. The guide contains an introduction chapter
by default. Add-ons can add their own chapter to introduce their features to the
user. Each chapter has a unique ID (snail case name) and an ordered list of
sections and sub chapters.


## Layout
When opened, the guide is displayed as a pop-up at the bottom left corner of the
screen. It displays one section at a time. You can navigate between sections using
a next and previous buttons. The header of the section contains the section title
and the section path. You can click the chapters in the section path to go to the
chapter index or you can click the home button to go to the guide main index.

## Manual sections
1. **Title:** section title, displayed in the section header, must be unique in
    the parent chapter
2. **Goal description:** a couple of lines describing what you are about to learn
    in this section and why that is important
3. **Steps list:** each step describes an action which is required to achieve
    the section goal, on small screens only one step is shown at a time
    - **Explanation:** a small block of text describing what has to be done to
        complete the step and what the expected result is
    - **Action:** a number of parameters describing the required interaction with
        the user interface to detect when the user has executed this step, this
        will also be used to highlight the target element

# View container
## View components
## Component contexts
## Layout assembly
## Small screens
