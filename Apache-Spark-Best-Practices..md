1. Avoid shuffling whenever possible. During shuffling, all shuffle data must be written to disk and then transferred over the network. Each time shuffling will generate a new stage. Repartition, join, cogroup, and any of the By or ByKey transformations can result in shuffles.
2. Avoid using groupby whenever possible. Try to get the same results using reduceby, aggregateby, etc.
3. Use coalesce if you want to decrease the number of the partitions of the RDD instead of repartition. coalesce is useful because avoids a full shuffle, It uses existing partitions to minimize the amount of data that's shuffled.
4. If the small RDD is small enough to fit into the memory of each worker we can turn it into a broadcast variable and turn the entire operation into a so-called map side join for the larger RDD.
5. Filter input earlier in the program rather than later.
6. Don't use count() if you don't want to return the exact number of rows.
7. Use the built-in aggregateByKey() operator instead of writing your own aggregations.
8. PreferTreeReduce and TreeAggregate instead of Reduce and Aggregate while dealing with a large amount of data.
9. Don't have too big partitions. Your job will fail due to 2 GB limit.
