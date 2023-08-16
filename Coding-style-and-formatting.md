# Clang-format
RsCpp uses clang-format to automatically format files and maintain a uniform coding style.

Coding style will be automatically verified during commits and pull requests using CI pipeline, we therefore invite potential contributors to install clang-format in order to allow them to maintain a uniform coding style during development.

## How to install clang-format
Clang-format is a utility tool provided by the llvm packages. Depending on the platform and IDE you're using, clang-format may already be available for you without any additional installation. Clang-format may also be available as an extension to your IDE.

Please refer to your IDE's documentation for further details.

If clang-format is not provided by your IDE you can find installers and source code on the [LLVM github release page](https://github.com/llvm/llvm-project/releases).

## How to integrate clang-format to git
Clang-format can be integrated to git in order to automatically check coding style before making any commit.
