Let's say that for some reason we need to configure our C++ toolchain in Bazel. This is currently quite a frustrating task. To quote one of many:

> This is a fabulously difficult project that causes hardened engineers to stare blankly at screens in defeat.

Hopefully this wiki page will improve the situation. I'll try to do this the incremental, one error at time way.

# Goal

We have our C++ application that we already build with gcc, clang, and msvc. We need to build it with emscripten as well. We want to be able to run:

    bazel build --config=asmjs test/helloworld.js

and we expect to get our application built using [emscripten](https://kripken.github.io/emscripten-site/) targeting [asm.js](http://asmjs.org/).

# Workspace

We'll start with an empty bazel workspace - empty WORKSPACE and BUILD files. To be able to use `--config` likewe desire to, we need to add `.bazelrc`:

    # .bazelrc
    
    # We will use new CROSSTOOL file for our toolchain
    build:asmjs --crosstool_top=//toolchain:emscripten
    # Since emscripten can target both asmjs and web assembly,
    # we'll use --cpu as differentiator. We will not configure 
    # web assembly toolchain in this tutorial though.
    build:asmjs --cpu=asmjs
    # Bazel uses internal tools many of which are written in 
    # C++ (such as `process-wrapper`). Therefore we still need a sane
    # C++ toolchain for these tools.
    build:asmjs --host_crosstool_top=@bazel_tools//tools/cpp:toolchain


This is our application:

    // helloworld.cc
    #include <stdio.h>
    
    int main() {
      printf("Hello, World!\n");
      return 0;
    }

And the corresponding entry in the BUILD file:

    # BUILD
    cc_binary(
        name = "helloworld.js",
        srcs = ["helloworld.cc"],
    )


# Configuring C++ toolchain

Now we'll repeatedly run `bazel build --config=asmjs helloworld.js`, showing the error message, fixing the problem, and trying again.

    no such package 'toolchain': BUILD file not found on package path

We specify `--crosstool_top=//toolchain:emscripten` in the `.bazelrc`. Package `toolchain` doesn't yet exist. 
We fix it by creating a directory and empty BUILD file in it.

    no such target '//toolchain:emscripten': target 'emscripten' not declared in package 'toolchain'
    defined by .../toolchain/BUILD

The package `toolchain`, exists, but it doesn't define `emscripten` target. Let's make things simple for now by defining an empty filegroup:

    # toolchain/BUILD
    filegroup(name = "emscripten")

And we proceed to the next error.

    The crosstool_top you specified was resolved to '//toolchain:emscripten',
    which does not contain a CROSSTOOL file.

Currently we don't specify `CROSSTOOL` file as an input of any rule, bazel just assumes that whatever you set `--crosstool_top` to, there will be a `CROSSTOOL` file in that package. Let's add an empty one.
