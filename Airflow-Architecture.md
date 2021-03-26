# Airflow Architecture
The architecture of Apache Airflow has four main components:
1. **Metadata Database:** This database stores information regarding the state of the tasks.
2. **Scheduler:** The Scheduler is a process that uses DAG definitions in conjunction with the state of tasks in the metadata database to decide which tasks need to be executed, as well as their execution priority.
3. **Executor:** The Executor is a message queuing process that is tightly bound to the Scheduler and determines the worker processes that actually execute each scheduled task.
4. **Workers:** These are the processes that actually execute the logic of tasks, and are determined by the Executor being used.
![Airflow Architecture](https://github.com/rezaabdullah/etl_airflow/blob/main/static/airflow_architecture.png)