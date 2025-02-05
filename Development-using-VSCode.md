# Setup:
Microsoft "C/C++" extension works well out of the box. You can also use `clangd` if IntelliSense has issues finding references.
To use `clangd` inside VSCode you may follow [this guide](https://clangd.llvm.org/installation).

## Running and Debugging Tests from VSCode UI:
When using VSCode you can run and debug tests directly from the UI. The Extension `CMake Tools` by Microsoft is required. 
Add the following to your `settings.json` in the `.vscode` directory. This snippet configures CTest to filter tests with the prefix `hyriseTest`: 

```json
"cmake.ctestArgs": [
    "-R", "hyriseTest.*",
],
```


For debugging, also add this to your specific `launch.json` configuration. This makes sure that when a specific test is started via ‘Debug Test’ only this tests is run: 

```json
"program": "${cmake.testProgram}",
"args": [ "${cmake.testArgs}" ],
```


## Example configuration files:
A `settings.json` using `clangd`. Adjust the paths accordingly:
```
{
    // Use clangd instead of intelliSense
    "C_Cpp.intelliSenseEngine": "disabled",
    "C_Cpp.autocomplete": "disabled",

    "clangd.path": "/opt/homebrew/Cellar/llvm@15/15.0.7/bin/clangd",
    "clangd.arguments": [
       "--compile-commands-dir=${workspaceFolder}/cmake-build-debug",
    ],
    "clangd.fallbackFlags": [
      "-I/opt/homebrew/Cellar/llvm@15/15.0.7/include/c++/v1",
      "-I/opt/homebrew/Cellar/boost/1.86.0_2/include",
      "-I${workspaceFolder}/**",
    ],
    "editor.inlayHints.enabled": "on",

    // Configure cmake tools for automatic test discovery.
    "cmake.cmakePath": "/opt/homebrew/bin/cmake",
    "cmake.buildDirectory": "${workspaceFolder}/cmake-build-debug",
    "cmake.sourceDirectory": "${workspaceFolder}",
    "cmake.generator": "Unix Makefiles",
    "cmake.configureArgs": ["-DCMAKE_BUILD_TYPE=Debug"],
    "cmake.buildArgs": [],
    "cmake.parallelJobs": 0,
    "cmake.configureOnOpen": true,
    "cmake.ctestArgs": [
        "-R", "hyriseTest.*", ""
    ],
}
```

For debugging a test via the VSCode Test Explorer this `launch.json` could also be helpful:

```
{
  "version": "1.0.0",
  "configurations": [
    {
      "name": "Debug Single Test",
      "type": "cppdbg",
      "request": "launch",
      "program": "${cmake.testProgram}",
      "args": [ "${cmake.testArgs}" ],
      "stopAtEntry": false,
      "cwd": "${workspaceFolder}",
      "environment": [],
      "externalConsole": true,
      "MIMode": "lldb",

      "logging": {
        "moduleLoad": true,
        "trace": true,
        "engineLogging": true,
        "programOutput": true,
        "exceptions": true
      }
    }
  ]
}
```
