This page list a few project ideas, but we are open to new proposals you might have. Do you have an awesome idea you want to implement for Bazel? Please [get in touch with us](mailto:bazel-core@googlegroups.com)!

_Note: All descriptions below assume some familiarity with Bazel. We encourage you to first read the documentation on our website ([bazel.build](https://bazel.build)) and try Bazel on a small project. Additionally, we collected a list of [easy to fix bugs](https://github.com/bazelbuild/bazel/labels/good%20first%20issue) that would make for a good first [contribution](https://bazel.build/contributing.html) to bazel!_

# Ideas for Google Summer of Code 2019

_Note: As of 2019-02-06, it is not yet known whether or not Bazel as an Organization will participate in GSoC 2019. We list the ideas in anticipation of getting a spot._

## Sandboxing on Windows

* **Description**: Bazel on Linux already supports various ways to run actions in a sandbox (`linux-sandbox`, `processwrapper-sandbox`). We want to support sandboxing on Windows too.

    Design and implement a way to execute actions in a sandbox on Windows, and integrate it with Bazel.

    We recommend using Microsoft Build Accelerator's [example project](https://github.com/Microsoft/BuildXL/tree/master/Public/src/Demos/ReportAccesses) as the foundation.

* **Related issue**: https://github.com/bazelbuild/bazel/issues/5136
* **Knowledge prerequisite**: Experience with C/C++ and Windows API programming. Knowing Java is a plus, knowing [Detours](https://github.com/Microsoft/Detours) or the aforementioned [Microsoft Build Accelerator example project](https://github.com/Microsoft/BuildXL/tree/master/Public/src/Demos/ReportAccesses) and its inner workings is a big plus.
* **Mentor**: laszlocsomor (at google.com)

## Starlark language

* **Description**: [Starlark](https://github.com/bazelbuild/starlark/) language was designed for Bazel. The language has now a specification, 3 implementations (in Java, in Go, in Rust), and is used outside Bazel.

    The goal of this project is to ensure the different implementations are in sync. This includes creating a common test suite, identifying and resolving corner-cases, suggesting changes to the language specification. It would be useful to compare the performance of the implementations (to find performance issues) and improve the interpreter in Java.

* **Prerequisites**: good testing skills, experience with compilers, knowledge of Java (knowing some Go or Rust is a plus).
* **Mentor**: laurentlb (at google.com)

## Static type checker for Starlark

* **Description**: [Starlark](https://github.com/bazelbuild/starlark/) language was designed for Bazel. The language uses a dynamic type system. However, it is possible to do (partial) type checking statically, in some cases. Static types can be useful for catching errors early as well as for refactoring, linter, code completion.
* **Prerequisites**: experience with type systems and type inference, knowledge of Go.
* **Mentors**: laurentlb, lpino (at google.com)

---

# Older ideas

_Note: As of 2019-02-06, some of these ideas may be out-of-date. We still leave them here for inspiration. If you are interested in working on them, please contact us!_

## Code completion for .bzl files

* **Description**: Standalone binary that provides code completion for [Skylark files](https://bazel.build/versions/master/docs/skylark/.html) (.bzl). Input of the binary is a .bzl file and a location. Output is a list of possible completions. The main use-case is to provide completions for editors and IDEs. You can find the code for AST, parser and evaluation [here](https://github.com/bazelbuild/bazel/tree/master/src/main/java/com/google/devtools/build/lib/syntax/). There is also a [standalone interpreter](https://github.com/bazelbuild/bazel/blob/master/src/main/java/com/google/devtools/skylark/Skylark.java) which is a good example of use of the API.
* **Knowledge prerequisite**: Experience with Java. Some knowledge of Python is a plus. Some familiarity with the concept of [AST](https://en.wikipedia.org/wiki/Abstract_syntax_tree).
* **Mentor**: laurentlb (at google.com)

## Refactoring tools for .bzl files

* **Description**: Standalone binary able to do code transformations on [Skylark files](https://bazel.build/versions/master/docs/skylark/concepts.html) (.bzl). We can for example build an equivalent of [go fix](https://golang.org/cmd/fix/) (automatically update old source files to use the new API). We can also build a tool to do custom transformations (e.g. rename symbol `foo` to `bar` in a file). This can be used on the command-line, for large changes across a code base, as well as integrated in editors and IDEs. We currently have code to parse and pretty-print BUILD files, see [here](https://github.com/bazelbuild/buildifier). We'd like to extend the code to handle all bzl files (in particular function bodies). With this, it should be possible to do AST-based code transformations.
* **Knowledge prerequisite**: Experience with Go. Some knowledge of Python is a plus. Some familiarity with the concept of [AST](https://en.wikipedia.org/wiki/Abstract_syntax_tree).
* **Mentor**: laurentlb (at google.com)

## Improved visualization of `bazel query`

* **Background**: [bazel query](https://bazel.build/versions/master/docs/query.html) is used to query the dependency graph of your build. It is possible to render the graph in an image ([see this blog post](https://www.kchodorow.com/blog/2015/04/24/have-you-ever-looked-at-your-build-i-mean-really-looked-at-your-build/)), but it's a bit limited. In particular, this is not useful for larger graphs.
* **Description**: We could build a graphical and/or interactive visualization of the graph. The goal is to provide a representation of the dependency graph, that is useful even for larger graphs. Ideally, this should be cross-platform.
* **Knowledge prerequisite**: Experience with Java. Knowledge of graph algorithms. Experience with UI development.
* **Mentor**: laurentlb (at google.com)

## Support more languages

* **Description**: One of the goals of Bazel is to support many languages. It would be great to have a first-class support of new languages and make sure they can mix together (e.g. compile C# and F# together, or use C from OCaml).
* **Knowledge prerequisite**: Familiarity with other languages, their compilation model and their best practices.
* **Mentor**: laurentlb (at google.com), dslomov (at google.com)

## Implement IDE integration

* **Description**: Bazel has the API for integrating with IDEs (https://bazel.build/blog/2016/06/10/ide-support.html), and integration with some IDEs is already implemented (http://ij.bazel.build/, http://tulsi.bazel.build/, https://github.com/bazelbuild/e4b). But we need more! One commonly asked for integration is with Visual Studio, also Eclipse plugin needs some work.
* **Knowledge prerequisite**: Familiarity with one IDE and its plugin model.
* **Mentor**: dslomov (at google.com)

## Dynamic thread pool sizing

* **Description**: Bazel uses multiple threads to parallelize and speed up builds. Currently, the number of threads is static and set via a command line flag. This project should explore options to dynamically and adaptively set the number of threads depending on the workload, hardware, etc. For more information see the [discussion](https://groups.google.com/forum/#!topic/bazel-discuss/GrhD1I9Id1M) on bazel-discuss.
* **Knowledge prerequisite**: Benchmarking, Profiling, Performance Engineering
* **Mentor**: buchgr (at google.com), philwo (at google.com)