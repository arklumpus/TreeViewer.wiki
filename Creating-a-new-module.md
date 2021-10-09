![#f03c15](https://via.placeholder.com/12/f03c15/000000?text=+) **Note**: This documentation has not yet been updated to reflect the UI changes in TreeViewer v2.0.0. Most of the information and the tutorials is still relevant, but be aware that buttons etc. may be in a different place than what is described here! ![#f03c15](https://via.placeholder.com/12/f03c15/000000?text=+) 

TreeViewer modules can be created easily using the `Module creator` function, which is accessible from the `Edit` menu of the main window.

When the `Module creator` menu item is clicked, the program will restart and open the Module creator window.

<p align="center">
    <img src="ModuleCreator.png" height=300>
</p>

In this window, you will first have to choose which kind of module you want to create, by clicking on the corresponding button. While this choice is not binding, selecting the right kind of module will load a code template that will make it much easier to author the module. After you click on the button, the window will update to feature a source code editor containing a template for the kind of module that you selected.

<p align="center">
    <img src="ModuleCreatorCode.png" height=300>
</p>

You can then start editing the source code to create the module. A description of how the various kinds of modules should be authored is available in the page about [[module templates|Module templates]].

Opening the `Manual preview` tab shows a preview of the manual for the module, which is generated automatically based on the module and on documentation comments (see the page [[Documenting modules]]).

<p align="center">
    <img src="ModuleCreatorManual.png" height=300>
</p>

To finish coding the module and test it, click on the `OK` button at the bottom of the window. This will close the Module creator window and open TreeViewer, loading your newly created module.

If you are happy with how the module works, you can export it as a `module.json.zip` file from the Module manager window: select the `Module manager...` item from the `Edit` menu, then find your module among the list of loaded modules and export it using the `Export...` option from the `Module` menu.

If you would like to make some changes to the module code, you should use again the `Module creator...` option from the `Edit` menu. Again, this will cause the program to restart and open with the Module creator window. Here, instead of choosing a template to start creating a new module from scratch, you can expand the `Recent Files` list to locate the module you were working with earlier and click on the `Open` button. This loads the source code of the module, so that you can continue working on it.

Note that if you close TreeViewer without exporting your module, the module will not be loaded again when you re-open the program. To recover and re-load the module, you will have to open the Module creator window and locate it in the `Recent Files` section.

If you close the Module creator window by clicking on the "Cancel" button, the new module will be discarded (but autosaves and manual saves will be preserved in the Recent files) and TreeViewer will open as normal.

The typical workflow for creating a new module is as follows:

1. If you wish to create a Further transformation or Plot action module, start by creating a Custom script that performs the action.

2. Create the new module and debug it using fixed parameter values (note that you _can_ set breakpoints in the Module creator window, and this may help immensely when tracking down bugs).

3. Alter the module to allow users to change parameter values (if this is applicable).

4. Inspect the automatically generated documentation and amend it where necessary.

5. Export the module as a `module.json.zip` file.

6. If you believe that your module could be of general interest to other people, contact the owners of this repository to inquire about including it in the module repository.

Furthermore, if you wish to develop a new module, it might be helpful to look at the source code for an existing module of the same type as the module you wish to create. The source code for the modules included in the Module repository is available [here](https://github.com/arklumpus/TreeViewer/tree/main/src/Modules).

A description of the module templates can be found in the [[relevant page|Module templates]].