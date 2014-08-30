.. contents:: Block description markup table of contents

The block description markup allows a user to specify a high level description of a block.
The description documents functionality, parameters, and other information used by the GUI
to render the block and configuration parameter window.
Check out the descriptive examples below:

-------------------------------------------------------------------------
Inline markup
-------------------------------------------------------------------------

Inline markup can be specified inside a C++ source.
The CMake function POTHOS_MODULE_UTIL will
parse the sources to find markup, convert the markup to JSON,
and build the JSON block documentation into the module to be retrieved at runtime.

::

    /***********************************************************************
     * |PothosDoc The Name of the Block
     *
     * A multi-line description of the block.
     * With more stuff on this line.
     *
     * And another paragraph can begin here.
     *
     * |category /My/Category
     * |keywords each word is searchable
     *
     * |param paramKey0[Parameter0 Name] A helpful description of parameter0.
     * The description may continue on to this line as well.
     * |default 0
     *
     * |param paramKey1[Parameter1 Name] A helpful description of parameter1.
     * This parameter will not be visible in the GUI's graph editor page.
     * |preview disable
     *
     * |param paramKey2[Parameter2 Name] A helpful description of parameter2.
     * This parameter demonstrates enumerated options.
     * |option [Option 1] 1
     * |option [Option 2] 2
     * |default 1
     *
     * |factory /path/in/the/block/registry(paramKey0, paramKey1)
     * |setter setParam1(paramKey1)
     * |setter setParam2(paramKey2)
     **********************************************************************/

^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
Parameter widget entry type
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

When not specified, the entry widget for a given property will appear as a line entry widget in the block properties panel. This can be modified with the "widget" option in the parameter description.

Example use of widget option:
::

     * |param title The title of the plot
     * |default "My title"
     * |widget StringEntry()

List of possible widget options:

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
ComboBox
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

ComboBox widget (aka drop-down) for displaying an enumerated set of options.
The list of options comes from the user provided fields: *"|option [Name] value"*.
If the user provides *"|option..."* fields, the ComboBox() widget will be automatically chosen.

**ComboBox(editable=true)**

Optional parameters: editable=true, or editable=false. When not specified editable is false.
When editable is true, the ComboBox can be edited by the user to provide custom values.

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
SpinBox
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
SpinBox
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~


* SpinBox(minimum=0, maximum=10)
* DoubleSpinBox(minimum=0.0, maximum=1.0, step=0.01, decimals=2)
* StringEntry()
* LineEdit()

^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
Calls: setter vs initializer
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

TODO

-------------------------------------------------------------------------
JSON markup
-------------------------------------------------------------------------

The JSON markup is the intermediate format that stores all of the block description information in a highly structured manner suitable as input to the GUI.

::

    {
        "args" : [
            "paramKey0",
            "paramKey1",
        ],
        "calls" : [
            {
                "args" : [
                    "paramKey1"
                ],
                "name" : "setParam1",
                "type" : "setter"
            },
            {
                "args" : [
                    "paramKey2"
                ],
                "name" : "setParam2",
                "type" : "setter"
            }
        ],
        "categories" : [
            "/My/Category"
        ],
        "docs" : [
            "A multi-line description of the block.",
            "With more stuff on this line.",
            "",
            "And another paragraph can begin here."
        ],
        "keywords" : [
            "each",
            "word",
            "is",
            "searchable"
        ],
        "name" : "The Name of the Block",
        "params" : [
            {
                "default" : "0",
                "desc" : [
                    "A helpful description of parameter0.",
                    "The description may continue on to this line as well."
                ],
                "key" : "paramKey0",
                "name" : "Parameter0 Name"
            },
            {
                "desc" : [
                    "A helpful description of parameter1.",
                    "This parameter will not be visible in the GUI's graph editor page."
                ],
                "key" : "paramKey1",
                "name" : "Parameter1 Name",
                "preview" : "disable"
            },
            {
                "default" : "1",
                "desc" : [
                    "A helpful description of parameter2.",
                    "This parameter demonstrates enumerated options."
                ],
                "key" : "paramKey2",
                "name" : "Parameter2 Name",
                "options" : [
                    {
                        "name" : "Option 1",
                        "value" : "1"
                    },
                    {
                        "name" : "Option 2",
                        "value" : "2"
                    }
                ]
            },
        ],
        "path" : "/path/in/the/block/registry"
    }
