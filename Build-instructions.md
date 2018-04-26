# How To Build

Follow these steps to build the app & executable:

```sh
git clone --recursive https://github.com/gitx/gitx.git
cd gitx

git submodule update --init --recursive
cd External/objective-git
script/bootstrap
script/update_libgit2

cd ../..

# for personal releases
Scripts/build.py build debug

# …or for official releases:
# 
#   Scripts/build.py build release
```

Subdirectory `build/Release` will contain `GitX.app` and the command-line executable `gitx`, as well as `ObjectiveGit.framework` (see below).    You can move that directory to wherever you want to install it (including leaving it where it is).

## Troubleshooting

### No module named argh

If the `./build.py build release` step gives you this error:

    Traceback (most recent call last):
      File "./build.py", line 3, in <module>
        import argh
    ImportError: No module named argh

You need to install the python `argh` package:

    $ pip install argh   # may need to `sudo` depending on your python installation

(If you need to install pip, follow these instructions: https://pip.readthedocs.io/en/stable/installing/)

### agvtool requires XCode

If the `./build.py build release` step gives you this error:

    xcode-select: error: tool 'agvtool' requires Xcode, but active developer directory '/Library/Developer/CommandLineTools' is a command line tools instance


You need to install the full XCode app and switch `xcode-select` to it (source: https://github.com/fastlane/fastlane/issues/6786#issuecomment-257000732):

    $ sudo xcode-select -switch /Applications/Xcode.app/

### FileExistsError not defined

If the `./build.py build release` step gives you this error:

    NameError: global name 'FileExistsError' is not defined

You need to install and run python in version 3 instead of 2:

    brew install python3
    python3 ./build.py build release

### Library not Loaded:

If you get this error when trying to run `gitx`:

    $ gitx
    dyld: Library not loaded: @rpath/ObjectiveGit.framework/ObjectiveGit
      Referenced from: [...]/gitx
      Reason: image not found

That's because the `@rpath` for `gitx` needs to point at the directory containing  `ObjectiveGit.framework`, and it doesn't by default.  You can fix it using `install_name_tool`, e.g.:

    $ install_name_tool -add_rpath @loader_path gitx                          # path to the directory gitx resides in
    $ install_name_tool -add_rpath /path/to/the/build/release/directory gitx  # absolute path

### fatal: reference is not a tree

If you get an error like this when trying to run `git submodule update --init --recursive`
```
fatal: reference is not a tree: f06bbdd6daf94f090bef084fa7d4df53c2e303eb
Unable to checkout 'f06bbdd6daf94f090bef084fa7d4df53c2e303eb' in submodule path 'objective-git'
```
Try running the command `git submodule sync`, and then try updating the submodules again.  Furthermore, if the submodule update command issues errors, running it again may resolve these and allow it to succeed.