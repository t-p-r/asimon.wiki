A competitive programming problem can have many acceptable output for one single input. In that case, just checking whether the solution's output matches that on the judge system is no longer enough, and a custom checker is needed.

ASIMON supports two types of a custom checker: a Python plugin or a standalone C++ program using testlib. This article will focus on the former.