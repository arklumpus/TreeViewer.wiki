![#f03c15](https://via.placeholder.com/12/f03c15/000000?text=+) **Note**: This documentation has not yet been updated to reflect the UI changes in TreeViewer v2.0.0. Most of the information and the tutorials should still be relevant, but be aware that buttons etc. may be in a different place than what is described here! ![#f03c15](https://via.placeholder.com/12/f03c15/000000?text=+) 

The interface of TreeViewer is designed with three kinds of end-users in mind:

* First time users, who should be able to produce a reasonably good-looking plot by just clicking a few buttons in an intuitive way.
* Advanced users, who will fine-tune the plot settings to achieve specific results.
* Very advanced users who are comfortable with writing code, who can take full advantage of the scripting capabilities of TreeViewer.

To assist first time users, _Action_ modules are provided to create the most common kinds of tree plots. Furthermore, the modules the that read the tree files also try to "suggest" the most appropriate modules to draw the tree, in order to produce a reasonable plot out of the box.

For advanced users, the settings for each module are arranged in logically connected groups, sensible defaults are provided, and the effect of each setting is clearly explained in the module manuals (which are accessible from the interface in multiple ways).

# The main window

The following image shows a screenshot of the interface of the main window of TreeViewer on Windows.

<p align="center">
<img src="Screenshot.png">
</p>

The interface should be essentially identical on other platforms (with the exceptions that on platforms that use a global app menu, such as macOS, the "File", "Edit" and "Help" menus will appear in the global menu, rather than in the window). Depending on which modules have been installed, there could be more or fewer buttons displayed.

<img src="Settings.svg" align="right" width="250">

## The "Settings" panel

The panel on the left side of the window contains settings for the modules that are currently enabled. In particular, it contains:

1. The list of attachments.
2. The setting for the _Transformer_ module.
3. The list of currently active _Further transformation_ modules with the related settings.
4. The settings for the _Coordinates_ module.
5. The list of currently active _Plot action_ modules.
6. A button used to select the background colour.

### Attachments

Attachments represent additional data that is not included in the tree file proper. For example, an attachment could be used to include data about character states for the tips, BLAST scores for the sequences that were used to build the tree, or even image files. The data contained in the attachments is available to the various modules that can use it in various ways.

<img src="AddAttachment.png" align="right" width="180">

The green "+" button can be used to add a new attachment. This opens a system dialog that can be used to select a file to attach, and then shows the "Add attachment" window (on the right here) that is used to choose the name of the attachment. In most cases, leaving the advanced options to the default settings is recommended, unless the file being attached is positively huge (see the [[Developer's guide]] for more information).

Attachments show up as paperclips below the "Attachments" heading. Clicking on an attachment opens a menu with an option to export the attachment to a file or to delete it.

Note that when an attachment is added to the tree, it becomes completely independent of the attachment file that was selected. Thus, it is possible to use attachments to create self-contained tree files with additional data.

### Module settings

<img src="AddPlottingModule.png" align="right" width="180">

The settings for the various modules that have been enabled can be shown by clicking on the black arrow button next to each module. The specific settings that are available for each module will change depending on the module (see the page about [[modules|Modules]] for more information). The blue "?" button next to each module opens the manual for each specific module, which contains details on how the various settings affect the final result of the plot.

The green "+" buttons can be used to add new _Further transformation_ or _Plot action_ modules. Clicking on them opens a window (similar to the one shown on the right) that can be used to select the new module to add to the plot. The red "-" buttons can be used to remove modules that have been added to the plot.

The blue up/down arrow buttons next to the modules are used to reorder the modules. For _Further transformation_ modules, this determines the order in which the modules are executed; for example, if one module re-roots the tree and another adds an attribute to the last common ancestor of some taxa, the results may differ if the execution order of the module changes.

For _Plot action_ modules, this determines the order in which the plot elements are drawn: the element at the top of the list is drawn first (and thus appears _behind_ following elements), while the element at the bottom is drawn last (and thus appears _in front of_ the preceding elements). For example, if a "Scale axis" module is being used, this should most likely be the first module in the list, so that the axis appears behind the tree and not in front of it.

## The "Actions" panel

<p align="center">
<img src="Actions.png" height="120">
</p>

The panel at the top-center of the window contains buttons that can be used to activate the _Action_ modules. These modules can do all sorts of things, e.g. changing the plot actions to show the tree in a "Rectangular" or "Circular" style, reading a tree from the system's clipboard, or searching for nodes with specific attributes.

Some of these actions are available even when no tree has been opened (e.g. the "Paste tree" button works in this case), while others require a tree to have been opened (e.g. the "Rooted style" button does nothing if a tree has not been opened).

## The "Selection" panel

The panel on the right of the window are only shown when a node has been selected in the tree (by clicking on it). It can be closed and reopened (as long as a node is still selected) by clicking on the grey arrow button that spans the whole height of the window.

<img src="Selection.svg" align="right" width="250">

The upper part of the panel shows information about the selected node. This includes:

1. A Newick representation of the selected node.
2. A list of the Names of the leaves (terminal nodes) that descend from the node that has been selected (this list is selectable, thus these names can be easily copied and pasted in other programs).
3. The list of attributes for the selected node.

The list of attributes shows the name of all the attributes that have been defined for the node, as well as their value. Three attributes are always defined for any node: "Name", "Length" and "Support". If no value has been specified for a node's Name, it will appear as empty. If no value has been specified for the Length or Support attributes, the value will be "Not-a-Number" (NaN).

The pencil button next to the attributes can be used to change the value of the attribute. After clicking on it, it will be replaced by a green tick (✓) button and a red cross (✗) button. Clicking on the red cross cancels the operation, while clicking on the green tick confirms the new value for the attribute.

Attribute values are changed by adding an instance of the "Change attribute" _Further transformation_ module to the plot; this means that if the value of an attribute needs to be changed again, it might be better to edit the settings for the module that has already been added, rather than changing it again using the pencil button (which would add _another_ module). Similarly, the easiest way to set an attribute back to its original value is to delete the module that was added to change it.

<img src="NewAttribute.png" align="right" width="200">

The green "+" button can be used to add a new attribute to the node. After clicking on it, a new window will open, with the option to specify the name of the new attribute and its value (which can be either a text string, or a number). The new attribute is added by adding an instance of the "Add attribute" _Further transformation_ module to the plot. Existing attributes cannot be deleted from the tree (unless a custom script is used to do it, but this is discouraged), but attributes that have been added in this way can be deleted by removing the module that was used to add the attribute.

## The "Selection actions" panel

<img src="SelectionActions.png" align="right" width="180">

The bottom part of the panel on the right of the window contains buttons that can be used to activate the _Selection action_ modules. These modules perform actions on the selected node, either directly (e.g. the "Copy node" button copies the selected node to the system's clipboard), or by enabling other modules (e.g. the "Toggle carton" button enables the "Cartoon node" _Further transformation_ module and sets it to act on the selected node).

Depending on the node that has been selected, some of these actions may not be available, and the corresponding button will be grayed out (e.g. if the root node is selected, the "Re-root tree" button will be disabled).

## The tree plot interface

<img src="TreePlot.png" align="right" width="250">

The rest of the window is taken up by the tree plot interface. This includes the actual tree plot and the zoom bar.

The tree plot can be moved around by clicking and holding the left mouse button and moving the mouse; the zoom level can be adjusted by using the mouse wheel (or the equivalent touchpad gesture on laptops, e.g. two-finger scroll), the zoom slider, or the number spin box at the bottom of the window. The "Fit" button adjusts the zoom factor and the position of the plot in order to fit everything in the available space. Note that the zoom level and plot position have no effect on the exported plot.

In the tree plot, nodes can be selected by clicking on them (the cursor shape will change into a hand when this is possible). The selected nodes will be highlighted (by default in light blue, but this can be changed).

# The "Load autosave" window

TreeViewer automatically saves the tree that is being worked on (by default every 10 minutes, but this can be changed), as well as any custom script that is being edited. The "Load autosave" window (accessible from the "Autosaves..." item of the "File" menu) can be used to recover these automatically saved files.

<p align="center">
<img src="LoadAutosave.png" height="300">
</p>

The window is divided in two sections: the section about "Autosaved trees" contains the tree files that have been autosaved, while the section about "Autosaved code" contains the custom scripts.

For each tree, the path to the original file is displayed (regardless of whether that file still exists or not), as well as the time when the tree was autosaved and the size of the autosave file. The "Open" button can be used to open the autosave file in TreeViewer, while the "Delete" button deletes it. Autosave files are grouped by day, and the "Delete all" button can be used to delete all the autosave files from a specific day. Finally, the "Delete all" button next to "Autosaved trees" can be used to delete _all_ autosaved trees.

For each custom script, the type of the script is displayed, as well as the name of the module parameter for which the script was used and the number of saved files in that script's history. The "View" button opens the file in a read-only code editor, so that the source code can be recovered and saved elsewhere, if necessary. The code editor's save history function is enabled, making it possible to view the various files in the history of the script. The "Delete" and "Delete all" buttons work similarly as those for trees.

# The "Preferences" window

The "Preferences" window contains general settings for TreeViewer and for some modules. These settings are persistent (i.e. their value sticks after the program is closed and opened again) and apply to all windows and plots. The window is accessible from the "Preferences..." item of the "Edit" menu.

<p align="center">
<img src="Preferences.png" height="200">
</p>

The settings that are available in this window depend on what modules are installed (and details on what each setting does are available in the module manuals); however, the following items determine the behaviour of the whole application and are always present:

* **Autosave frequency**

    This setting determines how often TreeViewer automatically saves the tree file that is currently open. The default is 10 minutes. Note that only the latest autosave is preserved, in order to avoid wasting disk space.

* **Draw simple trees after opening them**

    If this check box is checked, when a "simple" tree file is opened (i.e. a tree file that only contains trees, without any information about TreeViewer modules), it is automatically drawn using the default settings (i.e. in "Rectangular style" if the tree is rooted, or in "Unrooted style" if it is unrooted). You may want to disable this before opening a huge tree that would be too computationally expensive to draw as is.

* **Background colour**

    Not to be confused with the button with the same name next to the "Plot elements" header in the main window, this button determines the background colour of the plot area (i.e. the bluish area that surrounds the tree plot).

* **Selection colour**

    This setting determines the base colour that is used to highlight selected nodes (the actual colour that is used is obtained by blending this colour with the background colour of the plot).

* **Module repository**

    This setting specifies the URL of the module database repository. You can change this to use a custom/offline module repository.

* **Check for updates**

    At most once a day, when it is opened, TreeViewer can check for updates. This setting determines what kind of updates are notified to the user. If the value is "Do not check", the program does not check for updates. If the value is "Only for TreeViewer", the user is only notified if an update is available for the program. If the value is "For TreeViewer and any installed module", the user is notified if an update is available for the program or for any of the modules that are currently installed. If the value is "For TreeViewer and all modules", (the default) the user is also notified whenever the module database repository contains a module that is currently not installed.

The "OK" button saves the settings that have been changed, while the "Cancel" button discards all changes; the "Reset all to default" button resets the value of every setting to its default.

# The "About" window

The "About" window contains information about TreeViewer and its licence, and can be opened using the "About..." item of the "Help" menu.

<p align="center">
<img src="About.png" height="200">
</p>

This window also contains a link to the GitHub repository for TreeViewer and a button to manually check for updates (useful e.g. if the automatic check for updates is disabled).

# The "Module manager" window

The "Module manager" window can be used to display information about the installed modules, to load or install new modules, and to uninstall modules. It can be opened using the "Module manager..." item of the "Edit" menu.

<p align="center">
<img src="ModuleManager.svg" height="300">
</p>

As in the main window, on macOS and other platforms the "Module" menu may be displayed on the global menu, rather than on the window.

This window contains the following elements:

1. Module type selector.
2. Module list.
3. Module details.

Since displaying all the installed modules in a single page would make it hard to find a specific module, the Module manager separates the modules according to their type; different tabs can be selected using the module type selector, and each tab will contain details about a single type of modules.

The module list contains a list of all the modules of the selected type that have been installed. For each module, it displays the name (in bold), the last three digit groups of the module's ID, and the author. Clicking on a module in the module list selects it and shows its details in the module detail panel.

<img src="ModuleDetails.svg" align="right" width="280">

The module details contains more information about the selected module. These include:

1. The name of the module.
2. The full ID of the module.
3. The version number and the author.
4. A symbol indicating whether the signature of the source code of the module has been verified.
5. A brief description of the module.
6. The module's manual.
7. The module's source code.

The symbol next to the version number and author of the module indicates whether the source code of the module has been signed with an approved signature. If the module has a verified signature, it will appear as a green tick (✓), otherwise it will appear as a red cross (✗). A valid signature indicates that the module has been approved by the maintainers of the program and that it has not been tampered with on its course to the user. Using unverified modules may cause similar harm to the computer as running software originating from untrustworthy sources.

The selector within the module details can be used to switch between showing the manual for the module and the module's source code. When the source code tab is enabled, the raw source code is shown, without syntax highlighting; however, a small button appears next to the "Source code" header that, when clicked, opens a separate window showing the source code with syntax highlighting.

In addition to showing details about the installed modules, the module manager can be used to temporarily load modules, to install new modules, or to uninstall them. These actions can be performed by using the entries in the "Module" menu.

The "Load from source..." item temporarily loads a module from a C# source code (`.cs`) file. The module is loaded and can be used until the program is closed. The "Load..." item also does the same thing, but loads the module from a compressed `.json.zip` module file. These module files can include a signature for the module; they can be downloaded e.g. from the [module databse repository](https://github.com/arklumpus/TreeViewer/tree/main/Modules).

The "Install..." item installs a module from a compressed `.json.zip` module file. The difference between this action and the "Load..." item is that, once it is installed, a module is reloaded every time the program starts.

The "Uninstall..." item uninstalls the selected module. The module will still be available until the program is closed, but the next time that TreeViewer is opened, it will not load the uninstalled module.

The "Export..." item exports the selected module as a `.json.zip`. If you wish, you can provide a private key file that will be used to sign the source code of the module (see the [[Developer's guide]] for more details). 

The "Load from repository..." and "Install from repository..." items both open the "Module repository" window, which can be used to install or load modules from the module repository whose address is specified in the general preferences for the program.

When installing a module from a `.json.zip` file (either a local file, or from the repository), a message box may be shown, asking whether the user wants to install the external reference files as well. These are additional libraries that are necessary for the module to work as expected. In most cases it is a good idea to reply "yes" to this question (see the [[Developer's guide]] for more information).

# The "Module repository" window

The "Module repository" window is very similar to the "Module manager" window. However, instead of showing information about the modules that have been installed, this window shows information about the modules that are available in the module repository database, but have not been installed. It can therefore happen that the "Module repository" window say that no module is available; this simply means that all the available modules have already been installed.

<p align="center">
<img src="ModuleRepository.png" height="300">
</p>

In this window, a small circle highlights module types for which a new or updated module is available. If a new module is available, an orange circle is shown next to the module type and next to the module's short ID in the module list. If an update for the module is avaiable, the circle is blue. If, for a certain module type, both an update and a new module are available, the circle next to the module type is split between orange and blue.

This window does not show the manual for the module; instead, it directly shows the source code. The "Load" or "Install" button at the bottom of the window (depending on which command was used to open the window) can be used to perform the respective action.

# Formatter windows

Formatter windows are used to convert the value of an attribute on the tree into "something" that can be displayed (e.g. the text of a label, the colour of a branch, or the size of a node shape).

TreeViewer uses three kinds of formatters:

* The string formatter is used to convert an attribute to a text string for display (e.g. as a label on the tree).

* The number formatter is used to convert an attribute to a number (e.g. to be used as the size for a node shape, or as the thickness for a branch).

* The colour formatter is used to convert an attribute to a colour (e.g. to be used as the colour for a branch or node shape).

The settings for each formatter can be specified using the corresponding "Formatter window".

The three kinds of formatter windows look similar to each other; the top half of the window contains settings that can be used to change the behaviour of the formatter, while the bottom half contains a source code editor defining the actual code that is used to convert the attribute value (which can be changed to obtain a [[custom formatter|Custom formatters]]).

## The "String formatter" window

The "String formatter" window is used to convert the value of an attribute into a text string. 

<p align="center">
<img src="StringFormatter.svg" height="180">
</p>

The options that are available depend on the attribute type (which in the case of the string formatter is defined outside of the string formatter window).

If the attribute is already a String, no option is available and the formatter returns the value itself of the attribute.

If the attribute is a Number, the formatter returns a text representation of the number (e.g. the number `123.56789` could be represented as `"123.6"`). The available options include the number of decimal or significant digits, the minimum value of the number that will be returned, and the maximum value. If the value of the attribute is lower or higher than the minimum or maximum, no text is returned.

## The "Number formatter" window

The "Number formatter" window is used to convert the value of an attribute into a number.

<p align="center">
<img src="NumberFormatter.svg" height="180">
</p>

The options that are available consist in the name of the attribute that is used to obtain the number, the attribute type, and the default value.

If the attribute type that is selected is "Number", the formatter returns the attribute value itself. If the attribute type is "String", the formatter tries to interpret the string value as a number (e.g. the string `"1e-4"` would be interpreted as the number `0.0001`).

The default value is used if the node does not actually have the specified attribute, or if the attribute value is invalid or of the wrong type (e.g. if the selected attribute type is "Number", but the actual value for the attribute is a text string).

## The "Colour formatter" window

The "Colour formatter window is used to convert the value of an attribute into a colour.

<p align="center">
<img src="ColourFormatter.svg" height="180">
</p>

The available options include the name of the attribute, the attribute type, and the default colour.

If the attribute type that is selected is "String", the formatter tries to parse the attribute as a [CSS colour string](https://developer.mozilla.org/en-US/docs/Web/CSS/color_value) (e.g. `"red"`, `"#FF0000"` or `"rgb(255, 0, 0)"` would all correspond to the red colour).

If the attribute type that is selected is "Number", there additional options that can be set, consisting in the minimum value, maximum value and a colour gradient. The formatter will then determine the position of the attribute value between the minimum and maximum, and translate it into a position on the colour gradient.

The default value is used if the node does not actually have the specified attribute, or if the attribute value is invalid or of the wrong type (e.g. if the selected attribute type is "Number", but the actual value for the attribute is a text string).

