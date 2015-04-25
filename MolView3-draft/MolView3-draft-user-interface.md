[tabs]: http://www.google.com/design/spec/components/tabs.html
[card]: http://www.google.com/design/spec/components/cards.html
[list]: http://www.google.com/design/spec/components/lists.html
[grid list]: http://www.google.com/design/spec/components/grid-lists.html
[whiteframe]: http://www.google.com/design/spec/layout/structure.html#structure-whiteframes

# User Interface
This document contains information about the elements and layouts which are used
in the MolView 3 user interface.

## Control panel
The control panel provides access to all tools and is shown at the top of the
page. The control panel contains a number of elements:

- **Main-menu:** drawer/dropdown menu for all primary data sharing features
    including loading, saving, exporting, embedding and presenting data
- **Quick access toolbar:** toolbar for quick access to certain core features
    - **Undo/redo tools:** all significant changes to the view data are recorded.
        You can navigate trough these changes using the undo and redo tools
        (layout changes are not recored, instead the right views are
        automatically opened when navigating back to different view data)
    - **Search tool:** provides access to the [search layer](#search-layer)
- **Ribbon:** bar containing [tool tabs](#tool-tabs)
- **Notification bar:** bar for all notification tools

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
2. **Primary text input:** input field for [search queries](#search-queries)
3. **Autocomplete list:** list of suggestions for the search query
4. **Mini toolbar:** toolbar for accessing search tools like
    sorting search results and saving search queries

Based on the search query entered in the primary text input a number of other
components is displayed. All basic components are described below.

### Dataset card

| **Purpose** | Tell user about the presence of the dataset, provide basic tools
|------------:|:----------------------------------------------------------------
| **Layout**  | Logo/name, single line description, search/details button
| **Shown**   | When the primary text input is empty
| **Where**   | Below the search box
| **Style**   | [Card], [whiteframe], dataset specific color palette
| **Sizes**   | Small, portrait

### Dataset details card

| **Purpose** | Introduce user to the dataset, provide advanced search tools
|------------:|:----------------------------------------------------------------
| **Layout**  | Logo/name, extensive description, external links, search options
| **Shown**   | When the dataset card details button is clicked
| **Where**   | Below the search box
| **Style**   | [Card], [whiteframe]
| **Sizes**   | Large, portrait

### Complex search block

| **Purpose** | Provide generic interface for complex dataset search queries
|------------:|:----------------------------------------------------------------
| **Layout**  | Header, search widget stack, submit button
| **Shown**   | When a complex search query is edited
| **Where**   | Below the search box
| **Style**   | Transparent division
| **Sizes**   | Large, portrait

### Record preview tile

| **Purpose** | Preview data record using minimal uniquely identifiable content
|------------:|:----------------------------------------------------------------
| **Layout**  | Thumbnail, title (uniquely identifiable), record ID, view/details button
| **Shown**   | When a search query is executed and a list of records is found
| **Where**   | In a  [grid list] below the search box
| **Style**   | [Whiteframe] with extra small border radius
| **Sizes**   | Small, square (landscape for datasets without thumbnails)

### Record suggestion card

| **Purpose** | Display basic information about a single data record
|------------:|:----------------------------------------------------------------
| **Layout**  | Thumbnail, record title, record ID, description, view/details button
| **Shown**   | When the search query matches a single record
| **Where**   | Next to (to leave space for the autocomplete) or below the search box
| **Style**   | [Card], [whiteframe]
| **Sizes**   | Medium, landscape

### Record detail card

| **Purpose** | Display homogeneous information fragment from a data record
|------------:|:----------------------------------------------------------------
| **Layout**  | Detail title, homogeneous (simpified) piece of content, expand button
| **Shown**   | When the record preview/suggestion details button is clicked
| **Where**   | Below the search box together with other record detail cards
| **Style**   | [Card], [whiteframe] with extra small border radius
| **Sizes**   | Medium, portrait

## Search queries

# Dialogs
# Notifications
# Guided tour

# View container
## View components
## Component contexts
## Layout assembly
## Small screens
