
|<div style="width:200px"></div>|<div style="width:250px"></div>|
|:---|---|
|Introduction to the<br>**Apache Daffodil Extension** <br>for <br>**Visual Studio Code**<br><br>|![](images/new_users/VSCode_Extension0.png)|


|<div style="width:160px"></div>|<div style="width:325px"></div>|
|:---|---|
|**The Mission:<br>Make Daffodil Coding & Debugging Easier**<br><br><br><br>The Command Line Interface with existing Daffodil debugging capability is non\-intuitive and difficult to master<br><br><br><br><br><br><br><br>|![](images/new_users/VSCode_Extension4.png)|


|<div style="width:200px"></div>|<div style="width:205px"></div>|
|:---|---|
|**The Solution:<br>Integrate Daffodil with VS Code**<br><ul><li>Source Level Debugging</li><li> Breakpoints</li><li>Single Stepping</li><li>Syntax Highlighting</li><li>Context Aware Code Completion Assistance</li><li>Data view & Location Tracking</li><li>Interactive Infoset Viewing</li></ul>|![](images/new_users/VSCode_Extension1.png)|



|<div style="width:200px"></div>|<div style="width:205px"></div>|
|:---|---|
|**The How:**<br><br><br><br><br><br><ul><li>VS Code plug\-in extension</li><li>DAPodil interface server</li><li>Ωedit \& Data Editor</li><li>Apache Daffodil w/ integrated Debugger</li></ul><br><br><br><br>|![](images/new_users/VSCode_Extension4x.png)|



|<div style="width:200px"></div>|<div style="width:205px"></div>|
|:---|:---|
|**The Caveats:**<br><br><br><br><ul><li>No new functionality has been added to Daffodil’s integrated debugger</li><li>VS Code simply provides a simpler\, more intuitive user interface</li><li>Not all debugger capabilities are available via VS Code\.</li></ul>|<ul><li>The code being executed within Daffodil is a parser that it constructed based upon the provided schema\.</li><li>There is  ***not***  a one\-to\-one correspondence between the schema structure and that of the parser.  This means that there is  ***not***  a one\-to\-one correspondence between the lines in the schema and what Daffodil executes when the user asks the debugger to “step”.</li><li>There will be instances where the “step” does not result in movement of the indicator showing current location within the schema\.  This is similar to\, but more exaggerated than\, debugging code compiled with optimization enabled\.</li><li>Additionally\, data shown in the infoset may appear in chunks and/or may be removed when the parser backtracks if a parse branch is found to be incorrect\.</li></ul>|

**Don’t worry if you’re new to IDE use and don’t know what any of this means\. We’ll cover it in detail later\.**


|<div style="width:200px"></div>|<div style="width:205px"></div>|
|:---|:---|
|**IDE Basics**<br><br>Integrated Development Environment<br>A single program that integrates all the steps of software development<ul><li>***Editing***</li><li>Compiling</li><li>Execution</li><li>Debugging</li><li>Version Control</li></ul>|![](images/new_users/Basic_1.png)|

|<div style="width:200px"></div>|<div style="width:205px"></div>|
|:---|:---|
|**IDE Basics**<br><br>Integrated Development Environment<br>A single program that integrates all the steps of software development<ul><li>Editing</li><li>***Compiling***</li><li>Execution</li><li>Debugging</li><li>Version Control</li></ul>|![](images/new_users/Basic_2.png)|

|<div style="width:200px"></div>|<div style="width:205px"></div>|
|:---|:---|
|**IDE Basics**<br><br>Integrated Development Environment<br>A single program that integrates all the steps of software development<ul><li>Editing</li><li>Compiling</li><li>***Execution***</li><li>Debugging</li><li>Version Control</li></ul>|![](images/new_users/Basic_3.png)|

|<div style="width:200px"></div>|<div style="width:205px"></div>|
|:---|:---|
|**IDE Basics**<br><br>Integrated Development Environment<br>A single program that integrates all the steps of software development<ul><li>Editing</li><li>Compiling</li><li>Execution</li><li>***Debugging***</li><li>Version Control</li></ul>|![](images/new_users/Basic_4.png)|

|<div style="width:200px"></div>|<div style="width:205px"></div>|
|:---|:---|
|**IDE Basics**<br><br>Integrated Development Environment<br>A single program that integrates all the steps of software development<ul><li>Editing</li><li>Compiling</li><li>Execution</li><li>Debugging</li><li>***Version Control***</li></ul>|![](images/new_users/Basic_5.png)|



|<div style="width:200px"></div>|<div style="width:205px"></div>|
|:---|:---:|
|Install VS Code<br><br><br><br><ul><li>Free and built on open source</li><li>Available for Windows, Linux, macOS and web browsers</li></ul><br><br><br>|<br>*Click Image for Download Page:*[![Supported platforms](images/new_users/VSCode_Install.png "Download VS Code Here")](https://code.visualstudio.com/Download)|




|<div style="width:200px"></div>|<div style="width:205px"></div>|
|:---|:---|
|**Installing the Daffodil Extension**<br><br><ol><li>***In VS Code, click on the Extensions Icon.*** <br>![](img/VSCode_Extension16.png)</li></ol><br><br><br><br><br><br>|![](images/new_users/Extension_Install_1.png)|


|<div style="width:200px"></div>|<div style="width:205px"></div>|
|:---|:---|
|**Installing the Daffodil Extension**<br><br><ol><li>In VS Code, click on the Extensions Icon</li><li>***Then enter “daffodil” in the search box***</li><br><br><br><br></ol>|![](images/new_users/Extension_Install_2.png)|


|<div style="width:200px"></div>|<div style="width:205px"></div>|
|:---|:---|
|**Installing the Daffodil Extension**<br><br><ol><li>In VS Code, click on the Extensions Icon.</li><li>Then enter “daffodil” in the search box</li><li>***Click on the Apache Daffodil tile***</li><br><br><br>|![](images/new_users/Extension_Install_3.png)|


|<div style="width:200px"></div>|<div style="width:205px"></div>|
|:---|:---|
|**Installing the Daffodil Extension**<br><br><ol><li>In VS Code, click on the Extensions Icon.</li><li>Then enter “daffodil” in the search box</li><li>Click on the Apache Daffodil tile</li><li>***Click on the***  `Install` ***button***</li><br><br>|![](images/new_users/Extension_Install_4.png)|


|<div style="width:200px"></div>|<div style="width:205px"></div>|
|:---|:---|
|**Installing the Daffodil Extension**<br><br><ol><li>In VS Code, click on the Extensions Icon.</li><li>Then enter “daffodil” in the search box</li><li>Click on the Apache Daffodil tile</li><li>Click on the Install button</li><li>***Upon installation, the*** `Install` ***button will be replaced by*** `Disable` ***&*** `Uninstall` ***buttons***</li></ol>|![](images/new_users/Extension_Install_5.png)|


|<div style="width:200px"></div>|<div style="width:205px"></div>|
|:---|:---:|
|***Configuring for First Use***<br>*Create a working directory*<br><ul><li>Sample data file</li><li>Sample schema file</ul><br><br><br>*[Free sample schemas here](https://github.com/DFDLSchemas)*|![](images/new_users/VSCode_Extension18.png)*This example uses a Daffdile logo saved as a PNG file*|


|<div style="width:200px"></div>|<div style="width:205px"></div>|
|:---|:---|
|***Configuring for First Use***<br>*Open the working directory*<br><br><br><ol><li>Click `File`</li><li>Click `Open Folder`</li><li>Navigate to & Select your folder<br><br><br></ol></li><br><br>|![](images/new_users/Open_Folder.png)|

Note that if you wind up working on multiple DFDL projects in different folders, you will need to configure **each folder** with its own launch.json file


|<div style="width:200px"></div>|<div style="width:205px"></div>|
|:---|:---|
|***Configuring for First Use***<br>*Configuring Launch.json file*<br><br><ul><li>Open the *Launch Config Wizard*<ul><li>Press `Ctrl` + `Shift` + `P`</li><li>In the search bar that opens, begin entering: "Daffodil"</li><li>When the list shows `Daffdodil Debug: Configure launch.json`, select it</li></ul></li></ul>|![commandpalletedaff](https://github.com/user-attachments/assets/a9ad737b-2feb-4c77-a7af-b2191f5b59fd)|
|<ul><li>The Launch Config Wizard will open in a new tab.</li></ul><br><br><br><br><br><br>|![](images/new_users/Launch_Config_0.png)|

Note that the debugger **should** run with the **default settings**. You may simply scroll down to the bottom of the configuration wizard and click the `SAVE` button, then close the wizard.<br>If you run into a problem, the most likely problem is that you have not yet opened a working folder/directory. If VS Code opens settings.json instead of launch.json make sure that you have created and opened the intended folder/directory. The second most likely culprit is a port conflict and you can simply reopen the configuration wizard and change the port settings and save the new configuration. 

|<div style="width:200px"></div>|<div style="width:205px"></div>|
|:---|:---|
|***Configuring for First Use***<br>*Launch Config Wizard*<br><br><ul><li>Launch config: The file can hold multiple configurations.</li><ul><p>1. Enter a name for the new configuration<br>&emsp;&emsp;&emsp;or<br>2. Select a previous configuration from the drop-down list</p>|![](images/new_users/Launch_Config.png)|



|<div style="width:200px"></div>|<div style="width:205px"></div>|
|:---|:---|
|***Configuring for First Use***<br>*Launch Config Wizard*||
|*Main Schema File/Input Data File*<br>The input files can be hard coded into the configuration by clicking the `Browse` button and navigating to the file and clicking on it|![](images/new_users/Input_Files.png)|

Leave the `${command:AskForSchemaName}`/`${command:AskForDataName}` values and you will be prompted for the file names each time you execute a parse. *This option can be useful if you will be testing with a variety of input files, rather than running the same files repeatedly*



|<div style="width:200px"></div>|<div style="width:205px"></div>|
|:---|:---|
|***Configuring for First Use***<br>*Launch Config Wizard*||
|*Root Element*<br>For simple schemas, this field may be left set to `undefined` |![](images/new_users/Root_Element.png)|



|<div style="width:200px"></div>|<div style="width:205px"></div>|
|:---|:---|
|***Configuring for First Use***<br>*Launch Config Wizard*||
|*Debugger Settings*<br><ul><li>Port - Port used for communication between VS Code & Daffodil Debugger.</li><li>Log File - Specify name & locaion of the log file.</li><li>Log Level - specify the level of information to be logged.</li><li>Use Existing Server - *ignore* - Used only for backend server developers</li><li>Stop On Entry - Essentially sets a breakpoint on the first line.</li><li>Trace - logging of internal communications</li></ul>|![](images/new_users/Debugger_Settings.png)|




|<div style="width:200px"></div>|<div style="width:205px"></div>|
|:---|:---|
|***Configuring for First Use***<br>*Launch Config Wizard*||
|*Classpath*<br><ul><li>Complex schemas often require multiple locations and JAR files. The debugger needs to know where to find these additional files</li></ul>*Infoset*<ul><li>Infoset Format - Select XML or JSON for the ouput</li><li>Output Type - store output to a file or stream to console</li><li>Output Infoset Path - specify the location for the output file</li></ul>|![](images/new_users/Debugger_Settings_2.png)|



|<div style="width:200px"></div>|<div style="width:205px"></div>|
|:---|:---|
|***Configuring for First Use***<br>*Launch Config Wizard*||
|<ul><li>Open Data Editor - Display contents of file being parsed. Defaults to Hex, but many configurable settings. Tracks position in file and allows modification of data.</li><li>Open Infoset Diff View - Can show the difference between output results of the current and previous parse.</li><li>Open Infoset View - Displays the partial resulting output of the file parsing. Note that parser often backtracks when portions of the parse are determined to be incorrect.</li></ul>|![](images/new_users/Open_Options.png)|


|<div style="width:200px"></div>|<div style="width:205px"></div>|
|:---|:---|
|***Configuring for First Use***<br>*Launch Config Wizard*<br>TDML Options||
|<ul><li>Drop down list of valid TDML Actions.</li><li>Desired filename for the TDML file.</li><li>Simple description of the TDML file contents/actions.</li><li>Desired location of the TDML file.</li></ul>|![](images/new_users/TDML_Action.png)|


|<div style="width:200px"></div>|<div style="width:205px"></div>|
|:---|:---|
|***Configuring for First Use***<br>*Launch Config Wizard*<br>Data Editor Configuration||
|<ul><li>Omega-edit port - allows user to specify which port will be used for communication between VS Code & the backend server.</li><li>Name/location of the log file which records communication between VS Code and the backend server.</li><li>Drop down list of the valid log levels.</li></ul>|![](images/new_users/Data_Editor_Settings.png)|

|<div style="width:200px"></div>|<div style="width:205px"></div>|
|:---|:---|
|***Configuring for First Use***<br>*Launch Config Wizard*||
|Don't forget to save your configuration settings!<br><br>If you have a problem saving your settings, verify that you have opened a valid working folder.|![](images/new_users/Save.png)|
|||

|<div style="width:200px"></div>|<div style="width:205px"></div>|
|:---|:---|
|***Debugging for the first time for Visual Studio Code***<br><ul><li>Click on the run and debug button on left hand column<ul><li>***Click on green arrow***</li><li>When the list shows `Daffdodil Debug: Configure launch.json`, select it</li></ul>|![commandpalletedaff](https://github.com/user-attachments/assets/a9ad737b-2feb-4c77-a7af-b2191f5b59fd)|


|<div style="width:200px"></div>|<div style="width:205px"></div>|
|:---|:---|
|***Debugging for the first time for Visual Studio Code***||
|Click on the run and debug button on left hand column<br><br>***Click on green arrow***</li><br><br><br><br></ol>|![](<img width="825" height="466" alt="{FBF498F1-4172-49FA-99D8-1DD1095B3334}" src="https://github.com/user-attachments/assets/015357ec-ba32-4901-9cf8-30ad014abe57" />)|


|<div style="width:200px"></div>|<div style="width:250px"></div>|
|:---|---|
|***Debugging for the first time for Visual Studio Code*** <br><br> 1.) Click on the run and debug button on left hand column. <br><br> 2.)Click on green arrow. <br><br>|
(</li></ul>|![commandpalletedaff](https://github.com/user-attachments/assets/a9ad737b-2feb-4c77-a7af-b2191f5b59fd)|
|<ul><li>|

|<div style="width:200px"></div>|<div style="width:250px"></div>|
|:---|---|
|It will prompt a dialog box <br> After the webpack has successfully compiled. Click on Debug Anyway <br><br>|
(<img width="618" height="192" alt="image" src="https://github.com/user-attachments/assets/816fee83-7e23-42e2-beab-9b68639899e1" />)|

|<div style="width:200px"></div>|<div style="width:250px"></div>|
|:---|---|
|Type Ctrl + Shift + P, and type configure launch.json <br> Under main schema file and input data file, click on browse and select the corresponding files. Example Schema files: https://github.com/DFDLSchemas/PNG/tree/master/src/main/resources/com/mitre/png/xsd <br><br>|
(<img width="898" height="352" alt="image" src="https://github.com/user-attachments/assets/e0471063-b37f-4788-9fb2-9a8affa6eaa6" />)|

|<div style="width:200px"></div>|<div style="width:250px"></div>|
|:---|---|
|After selecting the files, click on the green arrow to start debugging. <br><br>|
(<img width="720" height="323" alt="image" src="https://github.com/user-attachments/assets/e235cd1d-3be5-4452-b054-ef0b6b26de29" />)|

|<div style="width:200px"></div>|<div style="width:250px"></div>|
|:---|---|
|This will open up the data editor and the infoset files. <br><br>|
(<img width="720" height="323" alt="image" src="https://github.com/user-attachments/assets/40adf752-04be-4437-a7db-b0d502560ee6" />)|

|<div style="width:200px"></div>|<div style="width:205px"></div>|
|:---|:---|
|***Configure launch.json to generate a TDML file.***<br><br>|![](https://github.com/apache/daffodil-vscode/assets/72815523/e81a3b1d-00d2-4c47-95d6-7aa11ba7b340)|

|<div style="width:200px"></div>|<div style="width:205px"></div>|
|:---|:---|
|Run the debug extension, and choose a dfdl schema and data file. Make sure the language mode is DFDL.<br><br>|![](https://github.com/apache/daffodil-vscode/assets/72815523/ca016de7-1223-45f9-aefe-82f4bf214741)|

|<div style="width:200px"></div>|<div style="width:205px"></div>|
|:---|:---|
|Press the continue button to produce the infoset.<br><br>|![](https://github.com/apache/daffodil-vscode/assets/72815523/ac864cd6-0476-4f1e-a1cf-4e819b92e7d5)|

|<div style="width:200px"></div>|<div style="width:205px"></div>|
|:---|:---|
|When the infoset generates, a temporary TDML schema will generate.<br><br>|![](https://github.com/apache/daffodil-vscode/assets/72815523/13d530bb-f630-460b-8050-558d9bb587df)|

|<div style="width:200px"></div>|<div style="width:205px"></div>|
|:---|:---|
|Close all windows except the DFDL schema window.  Click “Copy TDML File” in the dropdown.<br><br>|![](https://github.com/apache/daffodil-vscode/assets/72815523/60d2f50e-763e-474d-b231-1e1a4fd75eee)|

|<div style="width:200px"></div>|<div style="width:205px"></div>|
|:---|:---|
|Enter a name for the TDML file, click “Save TDML File. <br><br>|![](https://github.com/apache/daffodil-vscode/assets/72815523/89408741-e28e-459c-bf98-a9ca373230cf)|

|<div style="width:200px"></div>|<div style="width:205px"></div>|
|:---|:---|
|Close the DFDL schema in the editor window.  Click the explore tab to verify file is in project folder. <br><br>|![](https://github.com/apache/daffodil-vscode/assets/72815523/850b7203-8ef6-465e-80a3-f79ea518f263)|

|<div style="width:200px"></div>|<div style="width:205px"></div>|
|:---|:---|
|Click on the explore tab to display the file view. Select a TDML file.  <br><br>|![](https://github.com/apache/daffodil-vscode/assets/72815523/652a3e45-fcf8-4dca-b206-32cd8d40b40e)|

|<div style="width:200px"></div>|<div style="width:205px"></div>|
|:---|:---|
|After the TDML file opens, select the “Execute TDML” option from the dropdown.  <br><br>|![](https://github.com/apache/daffodil-vscode/assets/72815523/b1b82a81-6866-44c4-b89b-4d1c235c87a5)|

|<div style="width:200px"></div>|<div style="width:205px"></div>|
|:---|:---|
|Quickly select a test case and description.  <br><br>|![](https://github.com/apache/daffodil-vscode/assets/72815523/2418ce3e-d5ed-4168-8551-c5295e717928)|

|<div style="width:200px"></div>|<div style="width:205px"></div>|
|:---|:---|
|The DFDL schema and a new infoset will utilize the values from the TDML file.   <br><br>|![](https://github.com/apache/daffodil-vscode/assets/72815523/a85b2ce5-5e27-42aa-ad23-0c35f1356759)|
