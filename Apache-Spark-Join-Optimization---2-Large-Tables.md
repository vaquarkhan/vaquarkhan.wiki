Apache Spark Join Optimization - 2 Large Tables

Our intent should be to minimize the shuffling & Maximize the parallelism.

Minimize Shuffling - Try filtering the data before the shuffle.
Cut down the size as early as possible to minimize the shuffling / do any of the aggregation before only.

Maximize Parallelism -
1. procure the right number of CPU cores.
If you request for 20 executors with 5 cores,
then at the max we can have 100 tasks running in parallel.

2. set the right number of shuffle partitions.
If you have set it to 50,
then you can have at the max 50 parallel tasks.

3. cardinality should be high.
If you have 20 distinct keys,
then at the max 20 tasks will be doing work in parallel.

so if you get 20 containers with 5 cores each,
your shuffle partitions is set to 50 and,
there are 20 distinct keys.
Then you can have 20 tasks running in parallel.

Max Parallelism = Min(total_CPU_Cores, shuffle_Partitions, Cardinality)

4. Avoid partition skew - Consider 20 tasks. 1 of them is overloaded with work.
The completion of job is dependent on slowest performing task.

