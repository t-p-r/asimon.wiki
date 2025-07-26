This tool can stress-test and measure C++ solutions' execution time ~~and memory usage (WIP)~~ on a single-thread or multithread basis, as well as performing basic runtime error diagnostics.

To use this tool:
- Create the configuration file `config_stress.py` in the `src` folder. The [sample configuration](https://github.com/t-p-r/asimon/blob/main/example/config/config_stress.py) provides details on options (compiler used, test generation script, etc.).
- Invoke `python stress.py` (should be on the same folder).