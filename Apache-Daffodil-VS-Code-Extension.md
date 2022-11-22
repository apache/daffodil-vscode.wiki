![](https://daffodil.apache.org/assets/themes/apache/img/apache-daffodil-logo.png)

# Apache Daffodil VS Code Extension

This is a Visual Studio Code (VS Code) extension which enables the interactive debugging of Data Format Description Language (DFDL) schema parsing using [Apache Daffodil](https://daffodil.apache.org/).  DFDL, also known as Daffodil, is a data modeling language used to describe file formats.  The DFDL modeling language is a subset of XML Schema Definition (XSD).  Just as file formats are rich and complex, so is the modeling language to describe them.  Developing DFDL schemas can be a huge challenge, requiring a lot of iterative development, and testing.  The purpose of these tools are to ease the burden on DFDL schema developers, enabling them to develop high quality, high resolution DFDL schemas, in less time.  Developing the tools for VS Code seems the natural choice as VS Code is free, open source, cross-platform, well-maintained, extensible, and ubiquitous in the developer community.

## Current tools bundled in the Apache Daffodil VS Code Extension

### Daffodil Syntax Highlighting

The DFDL modeling language is rich and complex.  Developers using modern IDEs expect some degree of built-in language support for the language they are developing in, and DFDL should be no different.  The Apache Daffodil VS Code Extension provides syntax highlighting to improve the readability and context of the text in addition to feedback to the developer indicating at least the structure and code appear syntactically correct.

### Daffodil Schema Code Completion

The Apache Daffodil VS Code Extension provides code completion, also known as “Intellisense”, offering context-aware code segment predictions that can dramatically speed up schema development by reducing keyboard input, reduce memorization by the developer, and reduce typos.

### Daffodil Data Parse Debugger

The Apache Daffodil VS Code Extension provides a Daffodil parse debugger which enables the developer to carefully control the execution of a Daffodil file parse.  Given a DFDL schema and a target data file, the developer can step through the execution of a parse line by line, or until the parse reaches some developer-defined line, known as a break point, in the schema.  What is particularly helpful is that the developer can watch the parsed output, known as the "infoset", as it’s being created by the parser, and see where the parser is parsing in the data file.  This enables the developer to quickly discover and correct issues, improving DFDL schema development and testing cycles.

### Daffodil Data Editor

The Apache Daffodil VS Code Extension provides an integrated data editor as a new experimental feature that is currently under heavy development.  It is akin to a hex editor, but tuned specifically for challenging Daffodil use cases.  It is designed from scratch to handle virtually any sized file, well beyond the limits of VS Code’s standard text editor, and of course it can handle non-text data just as well as text data.  It will have support for setting Daffodil debugger breakpoints on offsets *in the data file* in addition to the line positions in the DFDL schema.  It will handle non-standard byte sizes, non-aligned bytes, and the Least Significant Byte (LSB) can be the first or last bit in a byte.  As an editor designed for Daffodil developers by Daffodil developers, features of the tool can evolve quickly to address the specific needs of the Daffodil community.

## Prerequisites

This guide assumes you have VS Code and a Java Runtime Environment (Java 11 or greater) installed.

* [Install VS Code](https://code.visualstudio.com/download)
* [Install Java Runtime 11 or greater](https://docs.oracle.com/goldengate/1212/gg-winux/GDRAD/java.htm#BGBFJHAB)

For *development*, there are some additional prerequisites that are required for building the Apache Daffodil VS Code Extension:

* [Install SBT 0.13.8 or higher](https://www.scala-sbt.org/1.x/docs/Setup.html)
* [Install Node 10 or higher](https://nodejs.org/en/download/)
* [Install Yarn](https://yarnpkg.com/getting-started/install)

## Installing the Apache Daffodil VS Code Extension

The Apache Daffodil VS Code Extension is available in the [Visual Studio Code Extension Marketplace](https://marketplace.visualstudio.com/vscode).

The latest `.vsix` (the file extension used for VS Code extensions) file can also be downloaded from the [releases page](https://github.com/apache/daffodil-vscode/releases) and installed by either:

  * using the "Extensions: Install from VSIX" command from within VS Code by opening the Command Palette (Mac = Command+Shift+P, Windows/Linux = Ctrl+Shift+P), and typing `vsix` to bring up the command and pointing it at the downloaded `.vsix` file; or
  * on the command-line via `code --install-extension <path-to-downloaded-vsix-file>`.

![](https://user-images.githubusercontent.com/1545372/130599778-03228007-df80-4593-8504-e1bf69943c68.gif)

## Debugging a DFDL schema using the Apache Daffodil VS Code Extension's bundled Daffodil Data Parse Debugger

### Debug configuration

Debugging a schema needs both the schema to use and a data file to parse. Instead of having to select the schema and the data file each time from a file picker, a "launch configuration" can be created, which is a JSON description of the debugging session.

![]( https://user-images.githubusercontent.com/1545372/130598508-ed4ac8df-ec93-4f45-8ef8-d2668234aff6.gif)

To create the launch profile:

1. Select `Run -> Open Configurations` from the VS Code menubar. This will load a `launch.json` file into the editor. You may have existing `configurations`, or it may be empty.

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

This default configuration will prompt you to select the DFDL schema and data files.  If desired, the "program" and "data" elements can be mapped specifically to your files to avoid being prompted each time.

📝 Note: Use `${workspaceFolder}` for files in the VS Code workspace and use absolute paths for files outside of the workspace.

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

### Launch a DFDL Parse debugging session

Using the launch profile above you'll see a `DFDL parse: My Data` menu item at the top of the `Run and Debug` pane (Command-Shift-D). Then press the `play` button to start the debugging session.

![](https://user-images.githubusercontent.com/1545372/130599643-cb4b7aba-7dda-46de-8166-762c79336d58.gif)

In the Terminal you'll see log output from the DFDL debugger backend service.  If something isn't working as expected, check the output in this Terminal window for hints.

The schema file will also be loaded in VS Code and there should be a visible marking at the beginning where the debugger has paused upon entry to the debugging session. Control the debugger using the available VS Code debugger controls such as `setting breakpoints`, `removing breakpoints`, `continue`, `step over`, `step into`, and `step out`.

### Other options for launching a DFDL Parse debugging session

* **Option 1:**
  * Open up the schema file you wish to debug
  * From inside the file open the Command Palette (Mac = Command+Shift+P, Windows/Linux = Ctrl+Shift+P)
  * Once the command Palette is opened start typing `Daffodil Debug:`
    * Option 1 = `Daffodil Debug: Debug File` - This will allow for the user to fully step through the schema (WIP), once fully completed will produce a infoset to a file named `SCHEMA-infoset.xml` which it then opened as well.
    * Option 2 = `Daffodil Debug: Run File` - This will just run the schema through producing the infoset to a file named `SCHEMA-infoset.xml`.

* **Option 2:**
  * Open up the schema file you wish to debug
  * Click the play button in the top right, you will get two options:
    * Option 1 = `Debug File` - This will allow for the user to fully step through the schema (WIP), once fully completed will produce a infoset to a file named `SCHEMA-infoset.xml` which it then opened as well.
    * Option 2 = `Run File` - This will just run the schema through producing the infoset to a file named `SCHEMA-infoset.xml` which it then opened as well.

## Custom DFDL Debugger views

### Infoset tools

Find the infoset tools from the command menu (Mac = Command+Shift+P, Windows/Linux = Ctrl+Shift+P)

![](https://user-images.githubusercontent.com/1545372/130602144-29df81f1-b397-48be-be01-dc7eeaf1eccc.gif)

### Inputstream Hex Viewer

Find the hex view from the command menu (Mac = Command+Shift+P, Windows/Linux = Ctrl+Shift+P)

![hex-view](https://user-images.githubusercontent.com/1545372/130602743-14b9a29e-6c1e-44d9-b1d6-80ccacaca6e3.gif)

## Enable experimental features in the Apache Daffodil VS Code Extension

To enable the Apache Daffodil VS Code Extension experimental features, from the command menu start typing 'daffodil', then select `Daffodil Debug: Enable Experimental Features`, then select `Yes`.

![](https://user-images.githubusercontent.com/2205472/203111897-241aa221-91f7-41e2-951c-6006a5e82815.gif)

### Data Editor

Ωedit is being integrated as the experimental data editor in the Apache Daffodil VS Code Extension.  Once experimental features are enabled, find the Data Editor in the command menu by typing 'omega', then select `OmegaEdit: Data Editor`.

![](https://user-images.githubusercontent.com/2205472/203114858-a256a21e-0400-414f-b2ad-9fe9bf6580e5.png)

After selecting a file to edit, a Data Editor tab will appear.

![](https://user-images.githubusercontent.com/2205472/203124466-f8fa1772-e915-482b-b0a2-6d621da15334.png)

As of v1.2.0, this experimental feature is far from functional, but will be improving over time.

## Common errors and solutions

1. Wrong JDK.  Be sure you're running Java 11.

On MacOS, using Homebrew:

```shell
# Install Java 11 from a macOS terminal
brew install java11
```

Add change `JAVA_HOME` in your ~/.zshrc or equivalant:

```shell
# Java 11
export JAVA_HOME=/usr/local/Cellar/openjdk@11/11.0.12
```

Be sure `code` is in your `PATH` by following the instructions [here](https://code.visualstudio.com/docs/setup/mac).

With `JAVA_HOME` set to the Java 11 install, run `code` in your shell terminal.

## Reporting problems and requesting new features

If problems are encountered or new features are desired, create tickets [here](https://github.com/apache/daffodil-vscode/issues).

## Getting help

If you need additional help or guidance on using Daffodil and its tooling, please engage with our community on our [mailing lists](https://daffodil.apache.org/community/) and/or review the [archives](https://lists.apache.org/list.html?users@daffodil.apache.org).

## Additional resources

* [Daffodil VS Code Extension Wiki](https://github.com/apache/daffodil-vscode/wiki)
* [Daffodil VS Code Extension Roadmap](https://github.com/apache/daffodil-vscode/wiki/Roadmap-for-the-Apache-Daffodil-VS-Code-Extension)
* [Apache Daffodil Repository](https://github.com/apache/daffodil)

---
