A competitive programming problem can have many acceptable output for one single input. In that case, just checking whether the solution's output matches that on the judge system is no longer enough, and a custom checker is needed.

ASIMON supports two types of a custom checker: as a Python class or a standalone C++ program using testlib. This article will focus on the former.


## How to write a Python checker class

A checker would have to be in the `/src/lib/models/checkers` folder, and look like this:

```py
# /src/lib/models/checkers/custom_checker.py

from .base import *

class CustomChecker(Checker):
    """
    Description here.
    """

    def __str__():
        return "custom"

    def check(self, input: bytes, answer: bytes, output: bytes) -> CheckerResult:
        return CheckerResult(
            status=ContestantExecutionStatus.AC,
            comment="All seems well.",
        )
```

A few important points:

- The `__str__()` function is used to access this checker class from the [top-level configuration file](https://github.com/t-p-r/asimon/blob/main/example/config/config_stress.py#L17-L23). For example, if you want to use the checker above, set `checker_type = "custom"`.
- The `check()` function takes in the *test input*, the *true answer* and the *contestant's output* as **bytes**. This is done in order to maximize the testing pipeline's performance. Therefore, some conversions (e.g. split to lines, extract numbers, etc.) has to be done by you. Examples can be found in the [`src/lib/models/checkers`](https://github.com/t-p-r/asimon/tree/main/src/lib/models/checkers) folder.
- The `CheckerResult` class has the following data members:
    - `status`: see the [`ContestantExecutionStatus`](https://github.com/t-p-r/asimon/blob/main/src/lib/models/ces.py) enum for options.
    - `comment`: this is used to further clarify the test's status, and will be part of the final report.

## Examples

Again, see the [`src/lib/models/checkers`](https://github.com/t-p-r/asimon/tree/main/src/lib/models/checkers) folder.



