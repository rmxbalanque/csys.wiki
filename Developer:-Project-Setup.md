# Quick info

## CMAKE developer configuration flags:

```bash
-DCCLI_ENABLE_PCH=ON -DCCLI_BUILD_SHARED=ON -DCCLI_BUILD_EXAMPLES=ON -DCCLI_BUILD_TESTS=ON -DCCLI_BUILD_WARNINGS=ON -DCCLI_ENABLE_IWYU=ON -DCCLI_IWYU_CLANG_VERSION=9
```
> NOTE: Clang version specified to 9 but version 7 and above are supported (_As long as IWYU supports the specified version_).

> NOTE: Pre-compiled headers will only work with CMake 3.16 and above.
## include-what-you-use Linux setup:
Install the following packages:
- llvm-version-dev
- libclang-version-dev
- clang-version

## git commit template:
```markdown
<type>:<short summary> <[ci_directive]>

# Type: chore|docs|feat|fix|refactor|style|test.
# CI Directive: [skip ci] | [skip travis] | [skip appveyor]

# Commit subject line should not exceed 50 characters.
# Remainder of gitmessage should wrap at 72 characters.
# Use github-flavored markdown for formatting and links

__DESCRIPTION:__

#__REFERENCES__ # Optional

```
## Header template:
```
- Added ccli_enable_warnings (cmake_utils.cmake)
- Adjusted cpp standard to c++17
- Turned of all CCLI Build options on the CMake. (So when pull request to default branch is fine)
- Added include-what-you-use support!
- Added debug parameters for ci (travis and appveyor).
- Added debug warnings and fixed warnings.
- Added gitignore for include-what-you-use
```
