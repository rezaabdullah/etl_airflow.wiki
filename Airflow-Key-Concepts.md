## Key Concepts
In Airflow, a workflow is defined as a collection of tasks with directional dependencies, basically a directed acyclic graph (DAG).
Each node in the graph is a task, and edges define dependencies among the tasks.

Tasks belong to two categories:
* Operators: They execute some operation
* Sensors: They check for the state of a process or a data structure

A DAG is defined in a Python script, which represents the DAGs structure (tasks and their dependencies) as code. For example, in our ETL project, the DAG consists of two tasks: `extract` and `transform_load`. It could say that `extract` has to run successfully before `transform_load` can run. It could say that `extract` times out after 5 minutes, and `transform_load` can be restarted up to 5 times in case it fails. It might also say that the workflow will run every night at 10pm, but should not start until a certain date.

Therefore, a DAG describes how to carry out the workflow but not what each task is doing. *This is an important concept to design tasks because a DAG only knows the state of the tasks but not the output of the task.*