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

consider bucketing when know that YOU have to do the join on a recurring basis. In such case we can have buckets on both the big tables.

Note : this involves shuffling (one time operation)

But with this one time expense we can get performance gains every time we join.

So how to decide whether to bucket or not?
It's basically a design time decision. If you know you are doing this join as a one time join then bucketing is not justified. However, if you know that you will be doing join regularly, then you can do bucketing. Also you can go one more level by sorting it on the join key. In such case, Internally it will treat like SMB (sort merge bucket) join which will be a lot faster.
