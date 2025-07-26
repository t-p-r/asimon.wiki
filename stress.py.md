This tool can stress-test and measure C++ solutions' execution time ~~and memory usage (WIP)~~ on a single-thread or multithread basis, as well as performing basic runtime error diagnostics.

To use this tool:
- Create the configuration file `config_stress.py` in the `src` folder. The [sample configuration](https://github.com/t-p-r/asimon/blob/main/example/config/config_stress.py) provides details on options (compiler used, test generation script, etc.).
- Invoke `python stress.py` (should be on the same folder).


### Sample output

```text
General status:

solution        status
--------------  ---------------------
contestant.cpp  wrong answer (test 9)
judge.cpp       accepted (1024 tests)


Execution time statistics:

solution          min (ms)    max (ms)    average (ms)    median (ms)
--------------  ----------  ----------  --------------  -------------
contestant.cpp    0.978499     1.16853         1.05465        1.04245
judge.cpp          1.02106     1.41211         1.20571        1.21303
```