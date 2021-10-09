![#f03c15](https://via.placeholder.com/12/f03c15/000000?text=+) **Note**: This documentation has not yet been updated to reflect the UI changes in TreeViewer v2.0.0. Most of the information and the tutorials is still relevant, but be aware that buttons etc. may be in a different place than what is described here! ![#f03c15](https://via.placeholder.com/12/f03c15/000000?text=+) 

TreeViewer automatically generates documentation for modules, including the module name, author, version and description, as well as a list of all the parameters defined in the module.

It is possible to customise this documentation, adding e.g. more detailed descriptions for the module parameters or examples by using XML comments.

When the module is compiled, lines of code starting with three slashes `///` will be joined together and parsed as an XML document. The elements in this XML document will be used to augment the default documentation.

For example, the following module code:

```CSharp
using System;
using System.Collections.Generic;
using PhyloTree;
using TreeViewer;
using VectSharp;

namespace @NamespaceHere
{
    /// <summary>
    /// The summary is a brief description of what the module does, which complements the module's
    /// `HelpText`.
    ///
    /// This text will be shown at the beginning of the manual, just after the module author, version
    /// and help text.
    /// </summary>
    /// 
    /// <description>
    /// The description of the module appears at the bottom of the module's manual and can describe in
    /// more detail how the module works or provide examples.
    /// </description>

    public static class MyModule
    {
        public const string Name = "A name for your module.";
        public const string HelpText = "A very short description for your module.";
        public const string Author = "Your name";
        public static Version Version = new Version("1.0.0");
        public const ModuleTypes ModuleType = ModuleTypes.Plotting;

        public const string Id = "@GuidHere";

        public static List<(string, string)> GetGlobalSettings()
        {
            return new List<(string, string)>()
            {
                
            };
        }

        public static List<(string, string)> GetParameters(TreeNode tree)
        {
            return new List<(string, string)>()
            {

            };
        }

        public static bool OnParameterChange(object tree, Dictionary<string, object> previousParameterValues, Dictionary<string, object> currentParameterValues, out Dictionary<string, ControlStatus> controlStatus, out Dictionary<string, object> parametersToChange)
        {
            controlStatus = new Dictionary<string, ControlStatus>();
            parametersToChange = new Dictionary<string, object>();
            return false;
        }

        public static Point[] PlotAction(TreeNode tree, Dictionary<string, object> parameterValues, Dictionary<string, Point> coordinates, Graphics graphics)
        {
            Point topLeft = new Point();
            Point bottomRight = new Point();

            return new Point[] { topLeft, bottomRight };
        }
    }
}
```

Will produce the following XML code:

```XML
<summary>
The summary is a brief description of what the module does, which complements the module's
`HelpText`.

This text will be shown at the beginning of the manual, just after the module author, version
and help text.
</summary>

<description>
The description of the module appears at the bottom of the module's manual and can describe in
more detail how the module works or provide examples.
</description>
```

TreeViewer will search the XML document for some predefined elements, and if they are found it will include the contents of the elements in the manual it generates. The manual is generated in Markdown format, and accordingly the documentation included in the XML comments will be treated as Markdown code.

The Markdown code generated as the manual for the module code above is:

```Markdown
# A name for your module.

<img src="data:image/png;base64,..." height="210" align="right"/>

### _Version 1.0.0, by Your name_

**Description**: A very short description for your module.

**Module type**: Plotting

**Module ID**: `@GuidHere`


 The summary is a brief description of what the module does, which complements the module's
 `HelpText`.

 This text will be shown at the beginning of the manual, just after the module author, version
 and help text.
 


 The description of the module appears at the bottom of the module's manual and can describe in
 more detail how the module works or provide examples.
```

Note that the Markdown source contains the module type logo encoded as a base64 image. This produces the following module manual:

># A name for your module.
>
><img src="https://raw.githubusercontent.com/arklumpus/TreeViewer/main/Icons/Templates/PlotActionTemplate.svg" height="210" align="right"/>
>
>### _Version 1.0.0, by Your name_
>
>**Description**: A very short description for your module.
>
>**Module type**: Plotting
>
>**Module ID**: `@GuidHere`
>
>
> The summary is a brief description of what the module does, which complements the module's
> `HelpText`.
>
> This text will be shown at the beginning of the manual, just after the module author, version
> and help text.
> 
>
>
> The description of the module appears at the bottom of the module's manual and can describe in
> more detail how the module works or provide examples.
 

The elements that can be defined in XML comments are the following:

* `<summary></summary>`: text that is shown at the beginning of the manual, just below the module author and before any module parameters. You can use this to briefly describe the module.

* `<description></description>`: this text is shown at the bottom of the manual, after any module parameters. You can use this space to provide more detailed information about the module and examples. You should probably start this with a Markdown header, otherwise it might be confusing for users.

* `<param></param>`: this element is used to describe the function of a module parameter. Attributes of this element are used to select which parameter is being described and to override default visualisation options:
    * `name`: this attribute is used to select the parameter to which the `param` element applies. E.g. `<param name="Thickness:">`.

    * `display`: this attribute is used override the name of the parameter that is shown. E.g. `<param name="Thickness:" display="Branch thickness">` ensures that the parameter which appears as `Thickness:` in the interface is referred to as `Branch thickness` in the manual. By default, parameters are described in the manual based on their name, with any trailing spaces and colons (`:`) removed (thus, without the `display` override, the parameter would be shown as `Thickness`).

    * `default`: this attribute is used to override the way in which the default value for the parameter is shown. If you set this to an empty string, no default display will be shown.

    * `value-header`: this attribute is used to override the header of the "possible values" of the parameter.

    * `values`: this attribute is used to override the text describing the possible values of the parameter.

    The inner content of the `param` element contains the description of the parameter, which is placed after the parameter name, default value and possible values. If you do not like the way the default value and possible values are shown by default, you can set the `default` attribute and the `value-header` attribute so that these are not shown, and use the content of the `param` element to describe this information in a more suitable way.

If you wish to include images in the manual, you should embed them as base64 encoded elements. You can do include the base64 encoding of a file using the items from the `Edit` menu of the Module Creator window

Note that if you wish to include HTML elements in the documentation (currently, the only supported elements are the `<a>` element to create links, the `<img>` element to include images, and the `<p>` element to provide alignment information for images), you need to place the whole contents of the documentation element in a _CDATA section_. For example:

```
/// <description>
/// <![CDATA[
/// ## Further information
/// The module picks the children of the selected node and drafts them on the parent node. For example, consider the tree
/// `((a,(b,(c,d))),e);`:
/// 
/// <p align="center">
/// <img height="300" src="data:image/svg+xml;base64,...">
/// </p>
///
/// If the LCA of `b`, `c` and `d` (highlighted in the tree) is selected as the subject of this module, then its two
/// direct children (`b` and `(c,d)`) are pruned off of it and grafted on its parent, so that they become siblings of
/// `a`:
///
/// <p align="center">
/// <img height="300" src="data:image/svg+xml;base64,...">
/// </p>
/// 
/// ]]>
/// </description>
```

**Important note**: to avoid issues with text being mistaken for HTML code, there **must** be an **empty line** after any HTML code block. This line cannot even contain a single whitespace (` `). For example, in the code above, the line below the first `</p>` is empty and does not even contain the single whitespace after the `///`.