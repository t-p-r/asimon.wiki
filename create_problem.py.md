This tool can create and package a competitive programming problem into [an intuitive format](https://github.com/t-p-r/asimon/wiki/Contents-of-a-created-problem)  based on your C++ solutions and test generators.

To use this tool:

- Create the configuration file `config_stress.py` in the `/src` folder. The [sample configuration](https://github.com/t-p-r/asimon/blob/main/example/config/config_create_problem.py) provides details on options (compiler used, test generation script, etc.).
- Invoke `python create_problem.py` (should be on the same folder).
- If all goes right, the resulting problem package should be found in the `/src/problem` folder.