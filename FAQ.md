# Frequently asked questions

1. [How do I use Bazel for C++ cross-compilation or with specific C++ compilers?](#q1)
2. [How to compile Bazel on CentOS 6.x?](#q2)
3. [How to turn off sandboxing?](#q3)

<a name="q1"/>

## 1. How do I use Bazel for C++ cross-compilation or with specific C++ compilers?

You can make [[a custom CROSSTOOL file|Building-with-a-custom-toolchain]].

<a name="q2"/>

## 2. How to compile Bazel on CentOS 6.x?

See answer [on StackOverflow](http://stackoverflow.com/questions/42982735/how-to-compile-bazel-on-centos-6-x)

<a name="q3"/>

## 3. How to turn off sandboxing?

Use the --spawn_strategy=standalone, --genrule_strategy=standalone, and/or --test_strategy=standalone flags.  E.g.,

```
bazel test --spawn_strategy=standalone //my-test
```

TODO: how to tell whether sandboxing was used or not?