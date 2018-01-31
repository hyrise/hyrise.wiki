# Using a custom compiler and standard library

If you have installed a newer version of clang via homebrew, you need to manually specify the paths to compiler and standard library for cmake by setting four environment variables, for example by passing them as arguments.

```
-DCMAKE_C_COMPILER=/usr/local/Cellar/llvm/5.0.0/bin/clang -DCMAKE_CXX_COMPILER=/usr/local/Cellar/llvm/5.0.0/bin/clang++ -DCMAKE_EXE_LINKER_FLAGS=-L/usr/local/Cellar/llvm/5.0.0/lib -DCMAKE_SHARED_LINKER_FLAGS=-L/usr/local/Cellar/llvm/5.0.0/lib
```

# macOS libTBB linking issue
When I tried to build Opossum on macOS with libTBB, I always got the error `ld: library not found for -ltbb` even though I installed libTBB via `brew`. I found the solution [here](https://github.com/mikepurvis/ros-install-osx/issues/4#issuecomment-136903583).

Execute:

1. `xcode-select --install`
1. `xcode-select -p`
1. `sudo xcode-select -s /Library/Developer/CommandLineTools`