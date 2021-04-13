# Documenting Modules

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
><img src="data:image/png;base64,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" height="210" align="right"/>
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