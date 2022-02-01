Before making a PR, verify that all CI tests are passing locally for your package by
```
colcon test --packages-select [package_name] --event-handlers console_direct+; colcon test-result --verbose
```

Currently all the linters in [ament_lint_common](https://github.com/ament/ament_lint/blob/master/ament_lint_common/doc/index.rst) are run as tests.
There are some exceptions that are disabled for our use case. They are:
1. [ament_cmake_copyright](https://github.com/ament/ament_lint/blob/master/ament_cmake_copyright/doc/index.rst)   
This is disabled since we currently don't have a copyright notice in our files. Once that is sorted out we can enable this.
The following code snippet is used in CMake to disable:

```cmake
# Disable copyright and license checks
set(ament_cmake_copyright_FOUND TRUE)
```

In a similar way, for pure python packages remove
```<test_depend>ament_copyright</test_depend>```
from `package.xml` file and delete `test_copyright.py`

2. [ament_cpplint](https://github.com/ament/ament_lint/blob/master/ament_cpplint/doc/index.rst)
This is disabled for the following reasons:
   * No copright notices
   * We use `#pragma once` instead of the include guards. More [info](https://en.wikipedia.org/wiki/Pragma_once)
   * The include order specificed by `cpplint` has some bugs (https://github.com/ament/ament_lint/issues/309). Once resolve this can be enabled.
The following code snippet is used in CMake to disable:

```cmake
# Disable cpplint and manually call it with filters later
set(ament_cmake_copyright_FOUND TRUE)
ament_lint_auto_find_test_dependencies()
ament_cpplint(FILTERS "-legal/copyright" "-build/header_guard" "-build/include_order")
```

## Formatting
For formatting C++ files we use [ament_uncrustify](https://github.com/ament/ament_lint/blob/master/ament_uncrustify/doc/index.rst)
Commands:   

```bash
# To reformat the files
ament_uncrustify --reformat [<path> ...]
# To see the diff only
ament_uncrustify [<path> ...]
```

For formatting Python files we use [black](https://github.com/psf/black)   
Commands:

```bash
# To reformat the files
black --skip-string-normalization [<path> ...]
# To see the diff only
black --skip-string-normalization --check --diff [<path> ...]
```