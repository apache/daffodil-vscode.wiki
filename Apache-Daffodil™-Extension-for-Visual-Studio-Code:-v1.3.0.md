![](images/asf-daffodil-logo.svg)

# Apache Daffodil™ Extension for Visual Studio Code

The Apache Daffodil™ Extension for Visual Studio Code is an extension to the Microsoft® Visual Studio Code (VS Code) editor which enables Data Format Description Language (DFDL) syntax highlighting, code completion, and the interactive debugging of DFDL Schema parsing operations using [Apache Daffodil™](https://daffodil.apache.org/).

DFDL is a data modeling language used to describe file formats.  The DFDL language is a subset of eXtensible Markup Language (XML) Schema Definition (XSD).  Just as file formats are rich and complex, so is the modeling language to describe them.  Developing DFDL Schemas can be challenging, requiring a lot of iterative development, and testing.

The purpose of Apache Daffodil™ Extension for Visual Studio Code is to ease the burden on DFDL Schema developers, enabling them to develop high quality, DFDL Schemas, in less time.  VS Code is free, open source, cross-platform, well-maintained, extensible, and ubiquitous in the developer community.  These attributes align well with the Apache Daffodil™ project and the Apache Daffodil™ Extension for Visual Studio Code.

## Bundled Tools in the Apache Daffodil™ Extension for Visual Studio Code

### [DFDL Syntax Highlighting](https://github.com/apache/daffodil-vscode/wiki/Apache-Daffodil%E2%84%A2-Extension-for-Visual-Studio-Code:-v1.3.0#set-the-editor-to-dfdl-mode)

DFDL is rich and complex.  Developers using modern code editors expect some degree of built-in language support for the language in which they are developing, and DFDL should be no different.  The Apache Daffodil™ Extension for Visual Studio Code provides syntax highlighting to improve the readability and context of the text.  In addition, the syntax highlighting provides feedback to the developer indicating the structure and code appear syntactically correct.

### [DFDL Schema Code Completion](https://github.com/apache/daffodil-vscode/wiki/Apache-Daffodil%E2%84%A2-Extension-for-Visual-Studio-Code:-v1.3.0#dfdl-schema-authoring-using-code-completion)

The Apache Daffodil™ Extension for Visual Studio Code provides code completion, also known as “Intellisense”, offering context-aware code segment predictions that can dramatically speed up DFDL Schema development by reducing keyboard input, memorization by the developer, and typos.

### [Daffodil Data Parse Debugger](https://github.com/apache/daffodil-vscode/wiki/Apache-Daffodil%E2%84%A2-Extension-for-Visual-Studio-Code:-v1.3.0#debugging-a-dfdl-schema-using-the-apache-daffodil-extension-for-visual-studio-codes-bundled-daffodil-data-parse-debugger)

The Apache Daffodil™ Extension for Visual Studio Code provides a Daffodil Data Parse Debugger which enables the developer to carefully control the execution of Apache Daffodil™ parse operations.  Given a DFDL Schema and a target data file, the developer can step through the execution of a parse line by line, or until the parse reaches some developer-defined location, known as a break point, in the DFDL Schema.  What is particularly helpful is that the developer can watch the parsed output, known as the "infoset", as it’s being created by the parser, and see where the parser is parsing in the data file.  This enables the developer to quickly discover and correct issues, improving DFDL Schema development and testing cycles.

### [Data Editor](https://github.com/apache/daffodil-vscode/wiki/Apache-Daffodil%E2%84%A2-Extension-for-Visual-Studio-Code:-v1.3.0#data-editor-1)

<img width="800" src="images/DE-brief.png" alt="Data Editor">

The Apache Daffodil™ Extension for Visual Studio Code provides an integrated data editor.  It is akin to a hex editor, but tuned specifically for challenging Daffodil use cases.  As an editor designed for Daffodil developers by Daffodil developers, features of the tool will evolve quickly to address the specific needs of the Daffodil community.

### [Daffodil Test Data Markup Language (TDML)](https://github.com/apache/daffodil-vscode/wiki/Apache-Daffodil%E2%84%A2-Extension-for-Visual-Studio-Code:-v1.3.0#tdml-support)

The Apache Daffodil™ Extension for Visual Studio Code provides TDML support. TDML is a way of specifying a DFDL schema, input test data, and expected result or expected error/diagnostic messages, all self-contained in an XML file. A TDML file is often useful just to ask a question about how something in DFDL works. For example, when uploading files to the daffodil users mailing list, it may be easier to upload a zip file containing a TDML file, the DFDL Schema file, the input data file, and, optionally, the infoset file. Sending this file to the users mailing list will allow other users to unpack your zip file and run your test case. It becomes even easier if you have multiple test cases. It allows for a level of precision that is often lacking, but also often required when discussing complex data format issues. As such, providing a TDML file along with a bug report is the absolutely best way to demonstrate a problem. You can read more about TDML [here](https://daffodil.apache.org/tdml/) on the Apache Daffodil™ website.

# Prerequisites

This guide assumes VS Code and a Java Runtime Environment (Java 8 or greater) are installed.

* [Install VS Code](https://code.visualstudio.com/download)
* [Install Java Runtime 8 or greater](https://docs.oracle.com/goldengate/1212/gg-winux/GDRAD/java.htm#BGBFJHAB)
* On Linux, glibc 2.31 or greater is required

# Installing the Apache Daffodil™ Extension for Visual Studio Code

The Apache Daffodil™ Extension for Visual Studio Code can be installed using one of two methods.

## Option 1: Install the Apache Daffodil™ Extension for Visual Studio Code From the Visual Studio Code Extension Marketplace

The Apache Daffodil™ Extension for Visual Studio Code is available in the [Visual Studio Code Extension Marketplace](https://marketplace.visualstudio.com/vscode).

## Option 2: Install the Latest .Vsix File From the Apache Daffodil™ Extension for Visual Studio Code Release Page

The latest `.vsix` (the file extension used for VS Code extensions) file can also be downloaded from the Apache Daffodil™ Extension for Visual Studio Code [releases page](https://github.com/apache/daffodil-vscode/releases) and installed by either:

  * Using the command-line via `code --install-extension <path-to-downloaded-vsix-file>`; or
  * Using the "Extensions: Install from VSIX" command from within VS Code by opening the Command Palette (Mac = Command+Shift+P, Windows/Linux = Ctrl+Shift+P), and typing `vsix` to bring up the command and pointing it at the downloaded `.vsix` file.

<details open>
<summary>

# DFDL Schema Authoring Using Code Completion
</summary>
<br>

## Set the Editor to "dfdl" mode

Since DFDL Schema files end with `.xsd` (XML Schema Definition or XSD), the editor needs to be informed specifically that DFDL mode is desired over the more general XML mode.  The mode is selected in the status bar at the bottom of the editor window.

## DFDL Schema Authoring Features

Auto suggest is triggered using `control space` or typing the beginning characters of an item.  Typing one or more unique characters will further limit the results.

📝 **NOTE:** Intellisense is *context aware*, so there is no need to begin a block with `<`, just start typing the tag name and code completion will automatically handle it as appropriate.

Code completion can be used to add a schema block, with just a couple of keystrokes.  Code completion can make short work out of completing a DFDL Format Block, offering context-sensitive suggestions attribute values.

The `>` or `/` characters are used to close XML tags.  Use `tab` to select an item from the drop down and to exit double quotes.

Code completion supports creating self-defined `dfdl:complextypes` and `dfdl:simpleTypes`.

The `tab` key can be used to complete an auto-complete item within an XML tag. After auto-complete is triggered, typing the initial character or characters will limit the suggestion results. Inside an XML tag a `space` or `carriage return` will trigger a list of context sensitive attribute suggestions.


![image](https://user-images.githubusercontent.com/72815523/233675278-db394389-30b3-4925-aa70-3167fdcb6826.png)

Install the Apache Daffodil VS Code Extension from the VS Code Marketplace.

![image](https://user-images.githubusercontent.com/72815523/233675615-96ff35d2-16a3-487d-9c31-4d2dc50f31cb.png)

Open a schema file in the editor and set the language mode located in the bottom right corner to dfdl. 

![image](https://user-images.githubusercontent.com/72815523/233675776-91f00665-c274-45d6-b280-534dbf6df80c.png)

Click the language in the bottom right of the status bar or type Ctrl+Shift+p and enter 'language mode', then select dfdl from the list of available languages.

![image](https://user-images.githubusercontent.com/72815523/233676375-931f82ee-3ec3-4bac-8563-f6aa09d077d2.png)

Press ctrl+space in the empty editor window. The XML version declaration should appear as the only choice. Select that choice by pressing the enter key.

![image](https://user-images.githubusercontent.com/72815523/233676482-7fc8bb0d-b214-4697-910a-a67143c602d8.png)

Press ctrl+space again and the schema choice will show. Press enter to accept the schema choice.

![image](https://user-images.githubusercontent.com/72815523/233676701-aec092f3-34ed-42c9-bb4b-38f336d2f87e.png)

Select nul, or one of the other choices in the choice list. If you select nul for no namespace, you will need to backspace over the null character to remove it. If you want to type in a different namespace choice, remove null and type in your namespace choice followed by a colon ‘:’. 
If you select a namespace option here, it will be used throughout the schema as a namespace prefix to standard XML elements. The dfdl namespace prefix will automatically be added to dfdl elements.  After selecting or writing in a namespace option, press the tab key to move to the end of the schema tag block.

![image](https://user-images.githubusercontent.com/72815523/233676809-d4ca872e-ab47-4279-b90d-080d84f19493.png)

At the end of the schema tag block, you can type ‘>’ to auto-end the schema block. Intellisense will place the end tag character on the schema open tag block, create the schema closing tag, and position the cursor between the tags.

![image](https://user-images.githubusercontent.com/72815523/233676930-901b8369-5b06-42e3-a163-b409b43371c3.png)

Press ctrl+space to get a list of element type choices available within the schema tags. Select a choice and press enter.

![image](https://user-images.githubusercontent.com/72815523/233677182-d04a34aa-d767-4f5e-8aac-e9dac8bcafc3.png)

Attributes can be supplied in the sequence open tag. To get a list of attribute choices press space at the cursor position. Intellisense will open a menu that allows a selection of an attribute. If the attribute has predetermined choices a list of those will appear after the attribute is selected.

![image](https://user-images.githubusercontent.com/72815523/233677268-9a3cdd48-f34c-4f9c-9398-a19ae58e610f.png)

The separator attribute doesn’t have a specific list of choices. The comma was manually entered to provide a value to the field. Press tab to exit the double quotes. The cursor will be positioned immediately after the ending double quote.

![image](https://user-images.githubusercontent.com/72815523/233677348-25dd34e1-5dad-4598-ac64-be2a00ece488.png)

Type space again to choose another attribute, or type / to create a self-closing tag. After typing a slash to close the tag, the cursor will be positioned at the end of the tag. Press enter to continue on the next line.

![image](https://user-images.githubusercontent.com/72815523/233677447-16fdd7c2-e219-4e4f-b2f4-1d73c93f2a5b.png)

Press ctrtl+space to get a list of element choices.

![image](https://user-images.githubusercontent.com/72815523/233677530-0dcb823e-00e5-4faa-b46e-d3aecd63daf0.png)

A tag can also be closed by typing ‘>’ at the cursor position after the tag.

![image](https://user-images.githubusercontent.com/72815523/233677621-7165170c-b519-4c5d-a863-4c46311a9b14.png)

Closing a tag with a ‘>’ will normally result in a closing tag on a new line and the cursor positioned between the two tags. (If an open tag is split over multiple lines, the closing tag is not moved to the next line. This behavior can be changed based on community input).

![image](https://user-images.githubusercontent.com/72815523/233677700-6a991a1c-cdcc-4e49-b858-fd4050b8d6e1.png)

Press ctrl+space on the empty line to get a list of element choices available between tags.

![image](https://user-images.githubusercontent.com/72815523/233677788-b2b4a70a-9a21-4325-ab54-d3d03d7bcbec.png)

Select a choice by pressing enter. In this example the element tag with the attribute name was selected and a value for name entered. Press tab to exit the double quotes after entering a name value. The name attribute doesn’t have a specific list of choices.

![image](https://user-images.githubusercontent.com/72815523/233677861-355ba812-13e0-4fc9-b69b-2ddc9174ad34.png)

Type ctrl+space to get a list of attribute choices for the element tag.

![image](https://user-images.githubusercontent.com/72815523/233677953-c18457ca-fabd-4db5-9a3f-7939dcb20fc6.png)

Selecting an attribute that has predetermined choices will supply a list of those choice. Select an item from the list and press enter. End the tag with ‘>’ to get a closing tag on a new line with the cursor positioned between the tags.

![image](https://user-images.githubusercontent.com/72815523/233678044-36d10937-190c-4a18-89b6-e3f324478ba0.png)

On the new line press ctrl+space to get a list of element choices for the element tag. 

![image](https://user-images.githubusercontent.com/72815523/233678136-d666f8f1-1144-4bfa-ae1d-f66cc364a5c9.png)

Select a choice and press ctrl+space to get list of choices for the selected annotation tag set.

![image](https://user-images.githubusercontent.com/72815523/233678219-84bfd78f-807e-42d4-8c18-e7a38437f86d.png)

Select a choice and press ctrl+space to supply a list of choices available in the appinfo tag set.

![image](https://user-images.githubusercontent.com/72815523/233678327-a3187b07-40cc-4d5d-97ec-3d467595f611.png)

Select a choice by pressing enter.

![image](https://user-images.githubusercontent.com/72815523/233678437-c70f43d6-3c6b-49d1-a42f-a3571353555a.png)

The discriminator test dfdl attribute doesn’t have a specific list of choices. Press tab to exit the double quotes. The cursor will be positioned immediately after the ending double quote.

![image](https://user-images.githubusercontent.com/72815523/233679069-cc5973d3-06cd-4a41-994a-2c8ccb3a7a3f.png)

To add additional attributes to an existing element tag, position the cursor within the opening tag, press ctrl+space, or space to get a list of attribute choices for that tag.

![image](https://user-images.githubusercontent.com/72815523/233679162-37b78d10-10dc-4316-86d1-1460d760e58d.png)

Adding a new line anywhere in the schema and pressing ctrl+space will provide a list of choices available between the tags at the current position.

![image](https://user-images.githubusercontent.com/72815523/233679238-443cc4d2-c0a6-45df-87b3-8ed5db3b185a.png)

If a closing tag is deleted or missing, type ‘>’ to re-add the closing tag at the cursor position.

![image](https://user-images.githubusercontent.com/72815523/233679358-b873ebde-b8f4-4715-a259-481dbbeea175.png)

The closing tag will be re-added and cursor will be placed at the end of the line.

XPath expressions can be code completed.

## Known Issues With Code Completion

1. The Apache Daffodil™ Extension for Visual Studio Code uses a clunky method to auto complete curly braces within quotes. It is anticipated that this will be better addressed in the future. The auto complete method blocks suggestions while typing between the beginning quote, opening curly brace and the closing curly brace, ending quote.
</details>

<details open>
<summary>

# Debugging a DFDL Schema Using Data Parse Debugger
</summary>
<br>

## Debug Configuration
Debugging a DFDL Schema needs both the DFDL Schema to use and a data file to parse. Instead of having to select the DFDL Schema and the data file each time from a file picker, a "launch configuration" can be created, which is a JSON description of the debugging session.

A launch configuration can be created using the Launch Wizard or done manually through the ./vscode/launch.json file

### Launch Wizard Configuration
The launch wizard can be accessed two ways, either from the edit window when editing a DFDL schema file as shown below

![image](https://github.com/apache/daffodil-vscode/assets/131286323/e0f00513-f4d0-4422-9aef-0cbce919f8c4)

Or it can be accessed through the Command Palette (Ctrl + Shift + P) and search for `Configure launch.json`
![image](https://github.com/apache/daffodil-vscode/assets/131286323/ed4f9c86-4724-4bf2-a57a-bd6d10305370)

A new tab will be created with the Launch Config Wizard

![image](https://github.com/apache/daffodil-vscode/assets/131286323/38bf5b2d-5d8c-4104-bb18-51137670f042)

![image](https://github.com/apache/daffodil-vscode/assets/131286323/03f8ca56-fb49-4065-b08b-0988ba49ba3c)

Here you can create or edit Daffodil Debugger Config Settings
 
The drop down under `Launch Config` will allow you to create a new config and name it or you can select an already created config from the drop down.
 
The `Daffodil Debugger Classpath` is for additional classpaths that you would like the debugger to retrieve files from. Use ${workspaceFolder} for files in the VS Code workspace, and use absolute paths for files outside of the workspace. 

Under the `Data` section, you can specify an absolute path to the data input file or leave it as a command and the debugger will ask you each time you run it.

The `Debug Server` specifies the port that the debug server should be running on.

The `Infoset Format` gives the user the ability to have their infosets generated as a XML or JSON format.

The `Infoset Output Type` gives the user the ability to specify a destination for their infoset file being a file placed at the path given by the user, printed out in console, or none for no output of an infoset. 

The three checkboxes will open each of the additional views upon running the debugger, those are the
 
`Hex View` – Shows daffodil schema in a datafile-hex view 

`Infoset Diff View` – Shows a side-by-side diff of the previous and current infoset file
 
`Infoset View` – Shows the infoset file being created in real time as the debugger runs 

The `TDML Action` section allows the user to specify whether a TDML file should be generated, appended to the end of a previously created TDML file, or should not be created. 

If set to generate or append, a TDML file name, description, and file path must be given. 

Under `Program`, an absolute path can be given to the DFDL schema file leave it as a command and the debugger will ask you each time you run it.

The `Stop On Entry` checkbox will make the debugger automatically pause after launching. This allows the user to set breakpoints before running the file through.

The `Trace` checkbox enables the logging of the Debug Adapter Protocol.

Under `Data Editor Settings`, there is configurations for [Omega Edit](https://github.com/ctc-oss/omega-edit), here you can specify the port, log file location, and log level.

The `Use Existing Server` check box will enable a connection to a Debug Adapter Protocol (DAP) Server

Once all configurations have been completed, they can be saved and a launch.json file will be created.

### Manual Launch Configuration

1. Select `Run -> Open Configurations` from the VS Code menubar. This will load a `launch.json` file into the editor. There may be existing `configurations`, or it may be empty.

2. Press `Add Configuration...` and select the `Daffodil Debug - Launch` option.

Once the `launch.json` file has been created it will look something like this

```json
{
  "type": "dfdl",
  "request": "launch",
  "name": "Ask for file name",
  "program": "${command:AskForProgramName}",
  "stopOnEntry": true,
  "data": "${command:AskForDataName}",
  "infosetOutput": {
    "type": "file",
    "path": "${workspaceFolder}/infoset.xml"
  },
  "debugServer": 4711
}
```

This default configuration will prompt the user to select the DFDL Schema and data files.  If desired, the "program" and "data" elements can be mapped specifically to the user's files to avoid being prompted each time.

📝 Note: Use `${workspaceFolder}` for files in the VS Code workspace, and use absolute paths for files outside of the workspace.

```json
{
  "type": "dfdl",
  "request": "launch",
  "name": "DFDL parse: My Data",
  "program": "${workspaceFolder}/schema.dfdl.xsd",
  "stopOnEntry": true,
  "data": "/path/to/my/data",
  "infosetOutput": {
    "type": "file",
    "path": "${workspaceFolder}/infoset.xml"
  },
  "debugServer": 4711
}
```

## Launch a DFDL Parse Debugging Session

Using the launch profile above a `DFDL parse: My Data` menu item at the top of the `Run and Debug` pane (Command-Shift-D) will display. Then press the `play` button to start the debugging session.

In the Terminal, log output from the DFDL debugger backend service will display.  If something is not working as expected, check the output in this Terminal window for hints.

The DFDL Schema file will also be loaded in VS Code and there should be a visible marking at the beginning where the debugger has paused upon entry to the debugging session. Control the debugger using the available VS Code debugger controls such as `setting breakpoints`, `removing breakpoints`, `continue`, `step over`, `step into`, and `step out`.

## Other Options for Launching a DFDL Parse Debugging Session

* **Option 1:**
  * Open the DFDL Schema file to debug
  * From inside the file open the Command Palette (Mac = Command+Shift+P, Windows/Linux = Ctrl+Shift+P)
  * Once the command Palette is opened start typing `Daffodil Debug:`
    * Option 1 = `Daffodil Debug: Debug File` - This will allow for the user to fully step through the DFDL Schema.  Once fully completed, it will produce an infoset to a file named `SCHEMA-infoset.xml` which it then opens as well.
    * Option 2 = `Daffodil Debug: Run File` - This will run the DFDL Schema, producing the infoset to a file named `SCHEMA-infoset.xml`.

* **Option 2:**
  * Open the schema file to debug
  * Click the play button in the top right, two options will be provided:
    * Option 1 = `Debug File` - This will allow for the user to fully step through the schema (WIP).  Once fully completed, it will produce a infoset to a file named `SCHEMA-infoset.xml` which it then opens as well.
    * Option 2 = `Run File` - This will run the DFDL Schema, producing the infoset to a file named `SCHEMA-infoset.xml` which it then opens as well.

## Custom DFDL Debugger Views

### Infoset Tools

Find the infoset tools from the command menu (Mac = Command+Shift+P, Windows/Linux = Ctrl+Shift+P)

### Inputstream Hex Viewer

Find the hex view from the command menu (Mac = Command+Shift+P, Windows/Linux = Ctrl+Shift+P)

</details>


<details open>
<summary>

# Data Editor
</summary>
<br>


This version of the Apache Daffodil™ Extension for Visual Studio Code includes a new Data Editor.  To use the Data Editor, open the VS Code command palette and select `Daffodil Debug: Data Editor`.

<img width="800" src="images/DE-cmd-palette.png"/>

A notification message will appear that informs where the Data Editor will write its logs to.  If problems happen, check this log file for clues.

<img width="400" src="images/DE-log-notification.png"/>

Once the extension is connected to the server, the bottom left corner of the Data Editor shows the version of the Ωedit server powering the editor, and the port its connected to.  Hovering over the filled circle shows the CPU load average, the memory usage of the server in bytes, the server session count, the server uptime measured in seconds, and the round trip latency measured in milli-seconds.

<img width="800" src="images/DE-heartbeat.png"/>

After selecting a file to edit, there will be a table with controls at the top of the Data Editor.

<img width="800" src="images/DE-top-controls.png"/>

The first section of the table is called `File Metrics` and it contains the path of the file being edited, its initial size in bytes, and the size as the file is being edited.  When changes are committed, the `Save` button will become enabled, allowing the changes to be saved to file.

<img width="400" src="images/DE-filemetrics.png"/>

The second section of the table is called `Search`, and it allows for Searching of byte sequences in the given `Edit Encoding`.  If the `Edit Encoding` can be case-insensitive, a `Case Insensitive` checkbox will be displayed allowing for that option to be enabled.  The found sequences can be examined using the `Prev` and `Next` buttons found in this section.  Found sequences can also be replaced in the given `Edit Encoding` by filling in a replacement sequence.  Currently *all* the sequences will be replaced.

<img width="800" src="images/DE-search.png"/>
<br/>
<img width="800" src="images/DE-replace.png"/>

The third section of the table is called `Settings`, and it allows for toggling the `Byte Edit Mode` from `Single` to `Multiple`.

In `Single` byte edit mode, individual bytes may be *deleted*, *inserted* (to the left or to the right of the selected byte), and *overwritten* in the `Ephemeral Edit Window` that appears when a byte in the `Physical` or `Logical` viewports is clicked.  Mouseover the buttons of the `Ephemeral Edit Window` to determine what each button does.  Mouseover the `Input Box` and it will show the byte offset position in the selected `Address Radix`.  Buttons will become enabled or disabled depending on whether there is valid input in the `Input Box` or not.  Values entered in the `Input Box` must match the format set by the byte display radix when editing bytes in the `Physical` viewport or be in Latin-1 (8-bit ASCII) format when editing bytes in the `Logical` viewport.

<img width="800" src="images/DE-SBM.png"/>

In `Multiple` byte edit mode, a segment of bytes is selected from either the `Physical` or `Logical` viewports, then the selected segment of bytes is edited in the `Edit` viewport using the selected `Edit Encoding`.  Once editing of the selected segment is completed, the `Commit` button is pressed, and the edited segment replaces the selected segment

<img width="800" src="images/DE-MBM.png"/>

Byte addresses can be expressed in hexadecimal, decimal, or octal.  The selected `Address Radix` is also what is used entering an offset into the `Offset` input.  If an offset was entered in the `Offset` input and the `Address Radix` is changed, the offset will automatically be converted into the selected radix.

<img width="800" src="images/DE-offset-hex.png"/>
<br/>
<img width="800" src="images/DE-offset-dec.png"/>

In `Single` byte edit mode, byte editing can be done in the `Physical` viewport, or the `Logical` viewport.  The `Physical` viewport shows the bytes as they are stored in the file and can be represented in `Hexadecimal`, `Decimal`, `Octal`, or `Binary` depending on the `Byte Display Radix`.  The `Logical` viewport always shows the bytes as `Latin-1`.  The `Data View` shows the integer and floating point values of the bytes starting at the selected address. The values in the `Data View` will be expressed in the selected `Endianness` (`Little` or `Big`).

<img width="800" src="images/DE-SBM-oct.png"/>
<img width="800" src="images/DE-SBM-bin.png"/>

In `Multiple` byte edit mode, byte editing can only be done in the `Edit` viewport using a selection of bytes from the `Physical` or `Logical` viewports.  The `Edit` viewport shows the bytes represented in `Hexadecimal`, `Binary`, `ASCII`, `Latin-1`, `UTF-8`, or `UTF-16LE` (UTF-16 Little Endian), depending on the `Edit Encoding`.  Once the editing of that segment is done, the `Commit` button is pressed, and the edited segment replaces the selected segment in the `Physical` and `Logical` viewports.

Regardless of the `Byte Edit Mode`, changes can be Undoed and Redone using the `Undo` and `Redo` buttons.  The `Revert All` button will revert all changes made to the file since it was opened in the Data Editor.

<img width="200" src="images/DE-EditEncoding.png"/>
<img width="800" src="images/DE-MBM-UTF-8.png"/>

The Data Editor supports light and dark modes.  The mode is determined by the VSCode theme.  If the VSCode theme is set to a light theme, the Data Editor will be in light mode.  If the VSCode theme is set to a dark theme, the Data Editor will be in dark mode.

<img width="800" src="images/Theme-selection.png"/>
<img width="800" src="images/DE-light-theme.png"/>

### Data Editor Launch Settings

Users can update the settings for the Data Editor using the launch config file (`.vscode/launch.json`). The way to add these settings is by doing something like:

```json
{
    "version": "0.2.0",
    "configurations": [
        {
            ...
            "dataEditor": {
                "port": 9001,
                "logFile": "/tmp/dataEditor-9001.log",
                "logLevel": "debug"
            }
        }
    ]
}
```

If one or more of these items are not set, the items will be set to their default values. Below are the default values:

```json
"dataEditor": {
    "port": 9000,
    "logFile": "${workspaceFolder}/dataEditor-${omegaEditPort}.log",
    "logLevel": "info"
}
```

### Data Editor Limitations in v1.3.0

1. The current editing limit is 1,000,000 bytes.  This is due to the amount of memory it takes to encode and display all the bytes in the viewports.

2. Only one Data Editor instance can be opened at one time.

3. Viewport selections do not persist when they lose focus.  This is a limitation of implementing the display viewports using textarea elements.

4. Currently Replace will replace *all instances* of the given search pattern with the replacement pattern. 

As of v1.3.0, this feature is *minimally viable* and will be improving over time.  Expect these limitations to be removed in the next release.

📝 Note: The non-printable font being used (░) may appear different on different platforms and OS/font configurations.

</details>

<details open>
<summary>

# TDML Support
</summary>
<br>

To Generate a TDML file, use similar steps for Launching a DFDL Parse Debugging Session:
* Open the DFDL Schema file
* From inside the file, open the Command Palette (Mac = Command+Shift+P, Windows/Linux = Ctrl+Shift+P)
* Once the Command Palette is opened, select the `Daffodil Debug: Generate TDML` command
* From there, you will be asked to provide the input data file, the TDML test case name, the TDML test case description, and the location/name for the TDML file.

Once the Daffodil Parse has finished, an infoset and a TDML file will be created. The TDML file contains relative paths to the DFDL Schema file, input data file, and infoset file. When creating an archive for these files, preserve the directory structure in the archive.

To Append a new test case to an existing TDML file, use similar steps for Generating a TDML file:
* Open the DFDL Schema file
* From inside the file, open the Command Palette (Mac = Command+Shift+P, Windows/Linux = Ctrl+Shift+P)
* Once the Command Palette is opened, select the `Daffodil Debug: Append TDML` command
* From there, you will be asked to provide the input data file, the TDML test case name, the TDML test case description, and the TDML file

Once the Daffodil Parse has finished, an infoset will be created, and a test case will be added to the existing TDML file. The TDML test case name OR description can be shared between test cases, but no two test cases should share TDML test case names and descriptions. To create an archive for a TDML file with multiple test cases, the same guidelines for creating an archive from a TDML file created from a 'Generate TDML' operation should be followed. All DFDL schema files, input data files, the TDML file, and, optionally, the infosets should be added to the archive. Additionally, any directory structure should be preserved in the archive to allow for the relative paths in the TDML file to be resolved.

When running a zip archive created from another user, extract the archive into your workspace folder. If there is an infoset in the zip archive that you wish to compare with your infoset, make sure that the infoset from the zip archive is not located at the same place as the default infoset for the Daffodil Parse that will be run when executing a test case from the TDML file. This is because the Daffodil Parse run by executing the TDML test case uses the default location for its infoset and will overwrite anything that already exists there.

To Execute a test case from a TDML file, use the following steps:
* Open a DFDL Schema file
* From inside the file, open the Command Palette (Mac = Command+Shift+P, Windows/Linux = Ctrl+Shift+P)
* Once the Command Palette is opened, select the `Daffodil Debug: Execute TDML` command
* From there, you will be asked to provide the TDML file, TDML test case name, and TDML test case description

A Daffodil Parse will then be launched. The DFDL Schema file and input data file to be used is determined by the selected test case in the TDML file. The infoset that is generated from this parse can optionally be compared to an infoset included in the zip archive the TDML file was extracted from.

## Sample TDML File

A TDML file is comprised of Test Cases. Each test case describes a DFDL parse operation and points to the inputs and outputs of the DFDL parse operation.
Inputs - DFDL Schema file and input data file
Outputs - Infoset file

Additionally, each Test Case should be uniquely identified by the combination of its name and description. Currently, this is not enforced, and any duplications will never be selectable by the TDML Execute operation.

Below is a Sample TDML file with a single Test Case along with XPath expressions describing where each item can be found inside of a Test Case. 

```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<ns1:testSuite xmlns:ns1="http://www.ibm.com/xmlns/dfdl/testData" xmlns:ns2="http://www.ogf.org/dfdl/dfdl-1.0/" xmlns:ns3="urn:ogf:dfdl:2013:imp:daffodil.apache.org:2018:ext" xmlns:ns4="http://www.ogf.org/dfdl/dfdl-1.0/extensions" xmlns:xs="http://www.w3.org/2001/XMLSchema" xmlns:ns6="urn:ogf:dfdl:2013:imp:daffodil.apache.org:2018:int" suiteName="Default Test Case" defaultRoundTrip="onePass">
  <ns1:parserTestCase name="Default Test Case" root="file" model="png.dfdl.xsd" roundTrip="onePass" description="Generated by DFDL VSCode Extension">
    <ns1:document>
      <ns1:documentPart type="file">di4zg8Kie.png</ns1:documentPart>
    </ns1:document>
    <ns1:infoset>
      <ns1:dfdlInfoset type="file">png-infoset.xml</ns1:dfdlInfoset>
    </ns1:infoset>
  </ns1:parserTestCase>
</ns1:testSuite>
```
`/ns1:testSuite/ns1:parserTestCase/@model` contains the relative path to the DFDL Schema file. This path is relative to the location of the TDML file  
`/ns1:testSuite/ns1:parserTestCase/@name` contains the name of the Test Case  
`/ns1:testSuite/ns1:parserTestCase/@description` contains a description of the Test Case  
`/ns1:testSuite/ns1:parserTestCase/ns1:document/ns1:documentPart/text()` contains the relative path to the input data file. This path is relative to the location of the TDML file  
`/ns1:testSuite/ns1:parserTestCase/ns1:infoset/ns1:dfdlInfoset/text()` contains the relative path to the infoset file created with the parameters of this test case. This path is relative to the location of the TDML file  
</details>

# Reporting Problems and Requesting New Features

If problems are encountered or new features are desired, create tickets [here](https://github.com/apache/daffodil-vscode/issues).

# Getting Help

If additional help or guidance on using Daffodil and its tooling is needed, please engage with the community on [mailing lists](https://daffodil.apache.org/community/) and/or review the [archives](https://lists.apache.org/list.html?users@daffodil.apache.org).

# Additional Resources

* [Apache Daffodil™ Extension for Visual Studio Code Wiki](https://github.com/apache/daffodil-vscode/wiki)
* [Apache Daffodil Repository](https://github.com/apache/daffodil)

---
