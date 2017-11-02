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

***
    no such package 'toolchain': BUILD file not found on package path

We specify `--crosstool_top=//toolchain:emscripten` in the `.bazelrc`. Package `toolchain` doesn't yet exist. 
We fix it by creating a directory and empty BUILD file in it.

***
    no such target '//toolchain:emscripten': target 'emscripten' not declared in package 'toolchain'
    defined by .../toolchain/BUILD

The package `toolchain`, exists, but it doesn't define `emscripten` target. Let's make things simple for now by defining an empty filegroup:

    # toolchain/BUILD
    package(default_visibility = ['//visibility:public'])

    filegroup(name = "emscripten")

***
    The crosstool_top you specified was resolved to '//toolchain:emscripten',
    which does not contain a CROSSTOOL file.

Currently we don't specify `CROSSTOOL` file as an input of any rule, bazel just assumes that whatever you set `--crosstool_top` to, there will be a `CROSSTOOL` file in that package. Let's add an empty one.

***
    Could not read the crosstool configuration file 'CROSSTOOL
    file .../toolchain/CROSSTOOL', because of an incomplete protocol 
    buffer (Message missing required fields: major_version, minor_version,
    default_target_cpu)

Bazel reads content of the `CROSSTOOL` file but is not pleased. Let's add only those required fields.

***
    # toolchain/CROSSTOOL
    major_version: "1"
    minor_version: "0"
    # Legacy, deprecated field, that hlopko@ should finally remove.
    default_target_cpu: "asmjs"

***
    No toolchain found for cpu 'asmjs'. Valid cpus are: []

In the `.bazelrc` we specify `--crosstool_top` and `--cpu`. In the most advanced case we would also specify `--glibc` and `--compiler`, forming a triplet based on which bazel selects the `toolchain` from CROSSTOOL. In the case of full triplet, the error message would be `No toolchain found for --cpu='asmjs' --compiler='emscripten' --glibc='unknown'. Valid toolchains are: []`. Let's fix it by adding `toolchain` section into `CROSSTOOL`:

    # toolchain/CROSSTOOL
    # ...
    toolchain {
        toolchain_identifier: "asmjs-toolchain"
        host_system_name: "i686-unknown-linux-gnu"
        target_system_name: "asmjs-unknown-emscripten"
        target_cpu: "asmjs"
        target_libc: "unknown"
        compiler: "emscripten"
        abi_version: "unknown"
        abi_libc_version: "unknown"
    }

With this bazel will correctly consume the triplet. If we insist on providing only `--cpu`, we need to add the defaults:

    # toolchain/CROSSTOOL
    # ...
    default_toolchain {
        cpu: "asmjs"
        toolchain_identifier: "emscripten-asmjs"
    }

`toolchain_identifier`s from `default_toolchain` and `toolchain` must match. There is no other use for these fields.

***
    The specified --crosstool_top '//toolchain:emscripten' is not a valid cc_toolchain_suite rule

Bazel finally discovered that our `--crosstool_top` doesn't point to the `cc_toolchain_suite` rule. Fix:

    # toolchain/BUILD
    # ...
    cc_toolchain_suite(
        name = "emscripten",
        toolchains = {
             "asmjs|emscripten": ":asmjs_toolchain",
        },
    )

Magically looking `toolchains` attribute just maps cpu and compiler values to cc_toolchains. This is needed to map what BUILD file sees with what is in the CROSSTOOL. We have no `cc_toolchain` yet as bazel reminds us right away.

***
    The label '//toolchain:asmjs_toolchain' is not a cc_toolchain rule

Now we come to the important milestone. We need to define `cc_toolchain` targets for all toolchains in the CROSSTOOL. This is where we need to specify all the files that the toolchain consists of, so bazel can correctly setup the sandbox. Let's start with all empty toolchain.

    # toolchain/BUILD
    # ...
    filegroup(name = "empty")
    cc_toolchain(
        name = "asmjs_toolchain",
        all_files = ":empty",
        compiler_files = ":empty",
        cpu = "asmjs",
        dwp_files = ":empty",
        dynamic_runtime_libs = [":empty"],
        linker_files = ":empty",
        objcopy_files = ":empty",
        static_runtime_libs = [":empty"],
        strip_files = ":empty",
        supports_param_files = 0,
    )

***
    .../BUILD:1:1: C++ compilation of rule '//:helloworld.js' failed (Exit 1)
    src/main/tools/linux-sandbox-pid1.cc:421: 
        "execvp(toolchain/DUMMY_GCC_TOOL, 0x11f20e0)": No such file or directory
    Target //:helloworld.js failed to build

At this point bazel is happy enough to try to compile things. At the time of writing this wiki page we were in the process of updating the old, legacy way of specifying toolchains in the CROSSTOOL using fields like `compiler_flag` or `linker_flag`. Bazel inspected all the tools defined by the CROSSTOOL and used them to initialize what we call feature configuration. Let's talk about that later. To more forward, we need to give bazel little bit more information about the toolchain by describing tools that it can use.

    # toolchain/CROSSTOOL
      tool_path {
          name: "gcc"
          path: "emcc.sh"
      }
      tool_path {
          name: "ld"
          path: "emcc.sh"
      }
      tool_path {
          name: "ar"
          path: "/bin/false"
      }
      tool_path {
          name: "cpp"
          path: "/bin/false"
      }
      tool_path {
          name: "gcov"
          path: "/bin/false"
      }
      tool_path {
          name: "nm"
          path: "/bin/false"
      }
      tool_path {
          name: "objdump"
          path: "/bin/false"
      }
      tool_path {
          name: "strip"
          path: "/bin/false"
      }

