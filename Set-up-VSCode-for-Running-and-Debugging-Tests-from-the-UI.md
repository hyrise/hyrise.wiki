# Setup:
Microsoft "C/C++" extension works well out of the box. Sadly, IntelliSense can have problems resolving all references [this](https://code.visualstudio.com/docs/cpp/customize-default-settings-cpp) documentation can prove very helpful in resolving them. If you are using clang as your compiler you can switch to clangd in this scenario. clangd is part of the LLVM project and offers the same features as IntelliSense via a VSCode extension (also called 'clangd').
To use clangd inside VSCode you may follow [this guide](https://clangd.llvm.org/installation).

## Running and Debugging Tests from VSCode UI:
When using VSCode you can run and debug tests directly from the UI. The extension `CMake Tools` by Microsoft is required. It is part of the 'C/C++ Extension Pack' provided by Microsoft. 
Add the following to your `settings.json` in the `.vscode` directory. This snippet configures CTest to only show tests with the prefix `hyriseTest`: 

```json
"cmake.ctestArgs": [
    "-R", "hyriseTest.*",
],
```


For debugging, also add this to your specific `launch.json` configuration. This makes sure that when a specific test is started via the ui option ‘Debug Test’ only this specific test is run: 

```json
"program": "${cmake.testProgram}",
"args": [ "${cmake.testArgs}" ],
```
In the 'Testing' tab of the activity bar (also called 'Test Explorer'), you can then start and debug a test via the two rightmost options, as can be seen in the following screenshot:

![grafik](https://github.com/user-attachments/assets/c03a8f66-f0e4-431e-b505-ab265a020345)

You may only want to use this to run single testcases and use the cli to run all tests, as the UI calls the binary once for each test. You can speed this up by running all tests in one call and in parallel by adding the following config. This however has some issues if you try to run too many tests, as the generated command exceeds the kernel size limit for commands, because it includes the names of all tests to be run.

```json
"cmake.ctest.allowParallelJobs": true
```

To run all tests from the cli use the following command in your build directory:

```sh
LSAN_OPTIONS=suppressions=resources/.lsan-ignore.txt ASAN_OPTIONS=strict_string_checks=1:detect_stack_use_after_return=1:check_initializat
ion_order=1:use_odr_indicator=1:strict_init_order=1:detect_leaks=1 ./hyriseTest
```


## Example configuration files:
A `settings.json` using `clang` with the `clangd` extension on MacOS. The `clangd.fallbackFlags` can be used when clangd's automatic discovery fails. Adjust all of the paths accordingly: 
```json
{
    "C_Cpp.intelliSenseEngine": "disabled",
    "C_Cpp.autocomplete": "disabled",

    "clangd.path": "/opt/homebrew/Cellar/llvm@16/16.0.6_1/bin/clangd",
    "clangd.arguments": [
       "--compile-commands-dir=${workspaceFolder}/cmake-build-debug",
    ],
    "clangd.fallbackFlags": [
      "-I/opt/homebrew/opt/llvm@16/include/c++/v1", 
      "-I/opt/homebrew/Cellar/boost/1.86.0_2/include",
    ],
    "editor.inlayHints.enabled": "on",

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

```json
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
