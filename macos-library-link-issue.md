When I tried to build Opossum on macOS with libTBB, I always got the error `ld: library not found for -ltbb` even though I installed libTBB via `brew`. I found the solution [here](https://github.com/mikepurvis/ros-install-osx/issues/4#issuecomment-136903583).

Execute:

1. `xcode-select --install`
1. `xcode-select -p`
1. `sudo xcode-select -s /Library/Developer/CommandLineTools`

