![](https://daffodil.apache.org/assets/themes/apache/img/apache-daffodil-logo.png)

# Apache Daffodil VS Code Extension development

## Build and run as a developer 

* Clone the project [https://github.com/apache/daffodil-vscode.git](https://github.com/apache/daffodil-vscode.git)
* Open the project folder in VS Code.
* Run `yarn` to update the local dependencies.
* Press `F5` (or launch "Extension" under the "Run and Debug" pane) to build and launch the extension in another VS Code window.
* In that newly loaded window, named "sampleWorkspace", you can then debug schema files using the local version of the extension.

The local Apache Daffodil VS Code Extension downloads and caches the Apache Daffodil Debugger corresponding to the latest extension release. If you want to test a _local_ version of the Apache Daffodil Debugger, you need to:
* add `"useExistingServer": true` to the configuration in your `launch.json` in the sample workspace;
* launch the backend debugger locally, using a launch configuration like below:
    ```json
    {
      "type": "scala",
      "name": "DAPodil",
      "request": "launch",
      "mainClass": "org.apache.daffodil.debugger.dap.DAPodil",
      "args": []
    }
    ```
    This will start the debug adapter and await a connection from the Apache Daffodil VS Code Extension (usually on TCP port 4711); and
* debug your schema file, as long as it has the `useExistingServer` setting above.

## Running the automated test suite

The Apache Daffodil VS Code Extension comes with an automated test suite.  Run it as follows:

```shell
yarn test
```

## Reviewing and verifying dependency bot updates

For GitHub CI action updates (pull requests that start with **Bump actions/...**), make sure the affected workflows still operate as expected (they are automatically CI tested).  GitHub CI actions update workflow YAML files, and are part of the CI infrastructure and not a code dependency.  These should be relatively quick and easy to assess compared to code dependencies.

If the updates are not GitHub CI action updates, then additional scrutiny is required.  When reviewing and verifying dependency bot updates that are part the software supply chain being distributed, please use the following checklist:

- [ ] **Do all automated continuous integration checks pass?**
- [ ] **Is the update a patch, minor, or major update?**
- [ ] **Is the license still compatible with ASF License Policy?**
- [ ] **Have any changes been made to LICENSE/NOTICE files that need to be incorporated?**
- [ ] **Have any transitive dependencies been added or changed?**

---
