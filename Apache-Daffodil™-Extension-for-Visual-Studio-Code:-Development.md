![](images/asf-daffodil-logo.svg)

# Apache Daffodil™ Extension for Visual Studio Code: Development

## Build Status

[![CI](https://github.com/apache/daffodil-vscode/actions/workflows/CI.yml/badge.svg)](https://github.com/apache/daffodil-vscode/actions/workflows/CI.yml)
[![nightly tests](https://github.com/apache/daffodil-vscode/actions/workflows/nightly.yml/badge.svg)](https://github.com/apache/daffodil-vscode/actions/workflows/nightly.yml)

## Prerequisites

## Requirements

For *development*, there are some additional prerequisites that are required for building the Apache Daffodil™ Extension for Visual Studio Code:

* [Install SBT 0.13.8 or higher](https://www.scala-sbt.org/1.x/docs/Setup.html)
* [Install Node 10 or higher](https://nodejs.org/en/download/)
* [Install Yarn](https://yarnpkg.com/getting-started/install)
* [Install pandoc](https://pandoc.org/installing.html)

## Suggestions

1. To automatically recompile code when it changes, run:

```shell
yarn watch
```

As `watch` runs, fix any problems that arise in the `Problems tab`.

2. Run the Apache Daffodil™ Extension for Visual Studio Code in debug mode.

![StartDebugMode](https://user-images.githubusercontent.com/98881959/152995881-982a321a-6926-460f-aa37-e4c3a5fa7dff.gif)

## Build the Apache Daffodil™ Extension for Visual Studio Code and Run It as a Developer 

* Clone the project [https://github.com/apache/daffodil-vscode.git](https://github.com/apache/daffodil-vscode.git)
* Open the project folder in VS Code.
* Run `yarn` to update the local dependencies.
* Press `F5` (or launch "Extension" under the "Run and Debug" pane) to build and launch the extension in another VS Code window.
* In that newly loaded window, named "sampleWorkspace", you can then debug schema files using the local version of the extension.

The local Apache Daffodil™ Extension for Visual Studio Code downloads and caches the Apache Daffodil™ Debugger corresponding to the latest extension release. If you want to test a _local_ version of the Apache Daffodil Debugger, you need to:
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

## Running the Automated Test Suite

The Apache Daffodil VS Code Extension comes with an automated test suite.  Run it as follows:

```shell
yarn test
```

### Testing Against a Specific Version of VS Code

By default, the test suite will use the earliest supported release of VS Code.  To test against any _specific_ version of VS Code (in this example, VS Code version 1.74.3), execute the test suite as follows, setting `DAFFODIL_TEST_VSCODE_VERSION` to the desired version:

```shell
DAFFODIL_TEST_VSCODE_VERSION=1.74.3 yarn test
```

Set `DAFFODIL_TEST_VSCODE_VERSION` to `stable` to use the latest stable release, or to `insiders` to use the latest (nightly) insiders build. 

### TLS Certificate Issues

HTTPS TLS certificates are verified by default.  When running the test suite in certain environments (e.g., company VPN that uses endpoint protection), TLS certificate verifications may fail with a self-signed certificate error.  If this is the case, either have node trust the endpoint protection certificate, or use one of these workarounds to disable the certificate verification:

```shell
NODE_TLS_REJECT_UNAUTHORIZED=0 yarn test
```

or

```shell
node ./out/tests/runTest.js --disable_cert_verification
```

**WARNING:** Do not `export NODE_TLS_REJECT_UNAUTHORIZED=0` into your environment as it will disable TLS certificate verification on _all_ node HTTPS connections done in that shell session.

## Building the Documentation

To build `docx` (Word formatted) documentation, from the top of the cloned repository, run:

```shell
cd docs && make all
```

## Reviewing and Verifying Dependency Bot Updates

For GitHub CI action updates (pull requests that start with **Bump actions/...**), make sure the affected workflows still operate as expected (they are automatically CI tested).  GitHub CI actions update workflow YAML files, and are part of the CI infrastructure and not a code dependency.  These should be relatively quick and easy to assess compared to code dependencies.

If the updates are not GitHub CI action updates, then additional scrutiny is required.  When reviewing and verifying dependency bot updates that are part the software supply chain being distributed, please use the following checklist:

- [ ] **Do all automated continuous integration checks pass?**
- [ ] **Is the update a patch, minor, or major update?**
- [ ] **Is the license still compatible with ASF License Policy?**
- [ ] **Have any changes been made to LICENSE/NOTICE files that need to be incorporated?**
- [ ] **Have any transitive dependencies been added or changed?**

## Monitoring Project Status

Milestone-level project status can be monitored using the [Projects tab](https://github.com/apache/daffodil-vscode/projects) in the [Project's GitHub repository](https://github.com/apache/daffodil-vscode).

---
