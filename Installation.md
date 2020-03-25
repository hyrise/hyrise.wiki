# Building Hyrise

The preferred way of installing Hyrise for benchmarking or development purposes on current Linux or macOS systems is a native installation. The provided scripts make installation seamless. We also offer to run Hyrise via a precomposed Docker container.

## Get the Hyrise Source Code 

1. Clone the repository: `git clone --recursive git@github.com:hyrise/hyrise.git`
2. Enter the Hyrise directory: `cd hyrise`


## Alternative 1: Native Setup
You can install the dependencies on your own or use the install_dependencies.sh script (**recommended**), which installs all of the therein listed dependencies and submodules.
The install script was tested under macOS High Sierra and Ubuntu 19.04 (apt-get).

See [dependencies](https://github.com/hyrise/hyrise/blob/master/DEPENDENCIES.md) for a detailed list of dependencies to use with `brew install` or `apt-get install`, depending on your platform. As compilers, we generally use the most recent version of clang and gcc (Linux only). Please make sure that the system compiler points to the most recent version or use cmake accordingly. 
Older versions may work, but are neither tested nor supported.

### Example
1. Let the install script handle Hyrise's dependencies: `./install_dependencies.sh`
2. Create the build directory: `mkdir cmake-build-debug && cd cmake-build-debug`
3. Generate Makefiles: `cmake ..` <!-- (TODO: Funktioniert das mit OS X? Sollten wir den Default auf /opt/... setzen?
Edit Nils: Ich bin mir ziemlich sicher, dass das nicht out of the box für OS X funktioniert. Zu mindest war das bei mir vor 4 Wochen der Fall. Vielleicht oben der Hinweis, dass auf Mac OS X nicht der systemeigene clang compiler unterstützt wird. Und hier der Hinweis, dass wenn der link zum systemeigenen compiler nicht überschrieben wurde `-DCMAKE_C_COMPILER=/usr/local/opt/llvm@6/bin/clang -DCMAKE_CXX_COMPILER=/usr/local/opt/llvm@6/bin/clang++` als flags verwendet werden müssen) -->
4. Build the Hyrise Console: `make hyriseConsole -j [#Threads]`
5. Leave the build directory: `cd ..`

These are the steps to build the debug version of Hyrise. This has all the features, but has more sanity checks and less compiler optimizations than the release version. For the release version, add `-DCMAKE_BUILD_TYPE=Release` to your cmake command. 

## Alternative 2: Setup using Docker
To get all dependencies of Hyrise in a docker image, run
```
docker-compose build
```

You can start the container via
```
docker-compose run --rm hyrise
```

Inside of the container, run `./install_dependencies.sh` to download the required submodules.