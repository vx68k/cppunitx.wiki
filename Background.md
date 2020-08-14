# Motivation

The motivation to write this framework is to write tests without macros.

## What's wrong with macros?

 1. Macros can confuse syntax analysis and sometimes make it hard to statically detect errors.
 2. Macro names are *intrusive* to C++ namespaces.

# Goals

  - Ease of use.
  - Integration with major build pipelines.
