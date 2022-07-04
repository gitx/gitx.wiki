# How To Build (deprecated)

At least Xcode 10.1 is required to build, so you might want to look at [prebuilt versions](https://github.com/gitx/gitx/releases).

Follow these steps to build the app & command-line tool:

```sh
git clone --recursive https://github.com/gitx/gitx.git
cd gitx

git submodule update --init --recursive
cd External/objective-git
script/bootstrap
script/update_libgit2

cd ../..

# for a debug build
Scripts/build.py debug

# …or for a release build:
# 
#   Scripts/build.py release
```

Subdirectory `build/Release` will contain `GitX.app` and the command-line executable `gitx`, as well as `ObjectiveGit.framework` (see below).    You can move that directory to wherever you want to install it (including leaving it where it is).

## Troubleshooting

### FileExistsError not defined

If the `./build.py release` step gives you this error:

    NameError: global name 'FileExistsError' is not defined

You need to install and run python in version 3 instead of 2:

    brew install python3
    python3 ./build.py release

### fatal: reference is not a tree

If you get an error like this when trying to run `git submodule update --init --recursive`
```
fatal: reference is not a tree: f06bbdd6daf94f090bef084fa7d4df53c2e303eb
Unable to checkout 'f06bbdd6daf94f090bef084fa7d4df53c2e303eb' in submodule path 'objective-git'
```
Try running the command `git submodule sync`, and then try updating the submodules again.  Furthermore, if the submodule update command issues errors, running it again may resolve these and allow it to succeed.


### Unable to build, not found: -lcrypto. (Mojave 10.14.6)

If you get an error like this be sure to install openssl `brew install openssl`