# Frequently asked questions

Prefer using [StackOverflow with the `bazel` tag](http://stackoverflow.com/questions/tagged/bazel) for Q&A.

### How do I use Bazel for C++ cross-compilation or with specific C++ compilers?

You can make [[a custom CROSSTOOL file|Building-with-a-custom-toolchain]].

### How to compile Bazel on CentOS 6.x?

See answer [on StackOverflow](http://stackoverflow.com/questions/42982735/how-to-compile-bazel-on-centos-6-x)

### How to turn off sandboxing?

Use the --spawn_strategy=standalone, --genrule_strategy=standalone, and/or --strategy=TestRunner=standalone flags.  E.g.,

```
bazel test --spawn_strategy=standalone //my-test
```

TODO: how to tell whether sandboxing was used or not?