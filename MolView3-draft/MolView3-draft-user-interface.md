[cards]: http://www.google.com/design/spec/components/cards.html

# User Interface
This document contains information about the elements and layouts which are used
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

# Dialogs
# Notifications
# Guided tour

# View container
## View components
## Component contexts
## Layout assembly
## Small screens
