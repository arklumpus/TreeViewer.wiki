<p align="center">
<img src="https://raw.githubusercontent.com/arklumpus/TreeViewer/main/Icons/Program/Banner.svg" height="300" />
</p>

![#f03c15](https://via.placeholder.com/12/f03c15/000000?text=+) **Note**: This documentation has not yet been updated to reflect the UI changes in TreeViewer v2.0.0. Most of the information and the tutorials should still be relevant, but be aware that buttons etc. may be in a different place than what is described here! ![#f03c15](https://via.placeholder.com/12/f03c15/000000?text=+) 

**TreeViewer** is a cross-platform program to draw phylogenetic trees. It is based on a "modular" approach, in which small modules are used to perform individual actions (such as computing the coordinates of the nodes of the tree, or drawing the tree branches) that together contribute to the final plot.

This Wiki contains general information on how to use TreeViewer, a few examples, and instructions on how to contribute to the program by creating new modules.

Download the latest release of TreeViewer for your operating system from [the program's website](https://treeviewer.org).

* [[Introduction]]
    * [[The interface]]
    * [[The process]]
    * [[Modules]]
* [[Workload examples]]
    * [[Drawing a tree highlighting support values]]
    * [[Displaying character states on a tree]]
    * [[Displaying BLAST scores]]
    * [[Working with large trees from the command‐line interface]]
    * [[Drawing taxon images]]
    * [[Drawing an alignment with the tree]]
    * [[Plotting the age distributions in a time‐calibrated tree]]
* [[Command‐line interface]]
* [[Developer's guide]]
    * [[Custom formatters]]
    * [[Custom scripts]]
    * [[Creating a new module]]
        * [[Module templates]]
        * [[Defining parameters]]
            * [[Global settings]]
            * [[Module parameters]]
        * [[Documenting modules]]
* [[Glossary]]