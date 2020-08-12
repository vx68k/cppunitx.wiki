> Tired of using macros to specify test cases for C++? Then, C++Unit​X is for you.

This repository contains the source code of C++Unit​X.

C++Unit​X is designed from scratch to make it easy to write and maintain test cases for C++ (and C) programs by making use of lambda expressions introduced in C++11.

See the [README file](https://github.com/vx68k/cppunitx/blob/master/README.md) and the [home page][] for more information about C++Unit​X.

[Home page]: https://www.vx68k.org/cppunitx

# Status

This work is still in progress and *not ready for production use* yet.
**Do not expect it will be available very soon** but your interests will help speed up its progress.

[![(Build status)](https://dev.azure.com/kazssym/CppUnitX/_apis/build/status/vx68k.cppunitx?branchName=master&jobName=Build)](https://dev.azure.com/kazssym/CppUnitX/_build/latest?definitionId=2&branchName=master)
[![(Documentation status)](https://readthedocs.org/projects/cppunitx/badge/?version=latest)](https://cppunitx.readthedocs.io/en/latest/?badge=latest)

## See also

  - [Azure DevOps project](https://dev.azure.com/kazssym/CppUnitX).

# Features (intended)

  - No macro *abuse*.
  - Test suite as a loadable module.
  - Easy integration with common CI tools.

## Sketchy example

```c++
class MyTestFixture
{
    unique_ptr<int> x;

    BeforeTest setUp {
        [this]() {
            x.reset(new int());
        }
    };

    Test testOne {"testOne",
        [this]() {
            assertNotNull(x);
        }
    };
};

TestRegistrant<MyTestFixture> tests {"tests"};
```

## Signing

An official source code package contains a `SHA256SUMS` file signed by the author's key.

You should be able to check the package integrity as follows:

 1. Run `gpg -v SHA256SUMS.asc` and
 2. Run `sha256sum -c SHA256SUMS`.

# Wiki contents

  - [Motivation](Motivation).
  - [Goals](Goals).
  - [References](References).
