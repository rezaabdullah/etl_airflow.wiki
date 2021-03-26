***Welcome to the etl_airflow wiki!***
***
## Brief Overview of Apache Airflow
Apache Airflow is a platform to programmatically author, schedule and monitor workflows. It is developed by Airbnb to tackle the problem of traditional data workflow. Traditionally workflows are managed and triggered by Cronjobs. However, as data pipeline or workflows scale up traditional approach cannot ensure robust and stable performance. Hence, an workflow management system (WMS) is needed.
### Problems with Traditional Approach
1. Failures: How to handle failures? How many times to retry? How often?
2. Monitoring: How to monitor the process (success and failure status)?
3. Dependencies: What if upstream data is missing? job dependencies?
4. Scalability: How to manage workflows on different worker nodes?
5. Deployment: How to deploy new changes constantly? MLOps?
6. Historic Data: How to backfill/rerun historical data?

**Please click on the following links to know more about Airflow**
* [Airflow Architecture](https://github.com/rezaabdullah/etl_airflow/wiki/Airflow-Architecture)
* [Airflow Key Concepts](https://github.com/rezaabdullah/etl_airflow/wiki/Airflow-Key-Concepts)