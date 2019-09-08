### Remote Partitioning

Partitioning is a master/slave step configuration that allows for partitions of data to be processed in parallel. Each partition is described via some metadata. For example, if you were processing a database table, partition 1 may be ids 0-100, partition 2 being 101-200, etc. For Spring Batch, a master step uses a Partitioner to generate ExecutionContexts that contain the metadata for each partition. These ExecutionContexts are distributed to slave step for processing by a PartitionHandler (for remote partitioning, the MessageChannelPartitionHandler is typically used). The slaves execute their step and return the resulting statuses for aggregation by the master.

Things to note about remote partitioning:

Input and output are local to the slaves. For example, if the input is a file, the slaves need access to the file.
Slaves need access to the JobRepository. Slaves are fully defined Spring Batch steps and so they need JobRepository access.

### Remote Chunking

Remote chunking is similar to remote partitioning in that it is a master/slave configuration. However with remote chunking, the data is read at by the master and sent over the wire to the slave for processing. Once the processing is done, the result of the ItemProcessor is returned to the master for writing.

Things to note about remote chunking:

All I/O is done by the master.
The slaves handle processing only and therefore do not need JobRepository access.
Remote chunking is more I/O intensive than remote partitioning since the actual data is sent over the wire instead of metadata describing it.
I did a talk on scaling Spring Batch and do a demonstration of remote partitioning that you can watch here: http://www.youtube.com/watch?v=CYTj5YT7CZU


by Michael Minella



### Local partitioning
In case of partitioning scaling strategy, framework creates identical copies of step, including all its components (reader, processor and writer). Items that are going to be processed are divided into partitions and assigned to step’s clones depending on user-defined strategy. Usually, each step copy has one thread operating on it. It is quite reasonable approach and it is rarely required to increase number of threads operating on single partition (bear in mind, that if there are 8 copies of step, the same number of threads can operate simultaneously).

### Remote chunking
Remote chunking is a horizontal scaling strategy and can be viewed as an implementation of a standard producer-consumer pattern. Producer reads items from data source and sends them through some middleware to consumers that are going to process received items. Clearly this pattern should be used when item processing part is expensive (transport of items through middleware introduce some overhead) and item reading is not a bottleneck (consumers should not get starved).

### Remote partitioning
Remote partitioning is similar to its local (vertical) equivalent in that identical copies of step including all its components are created. However, in case of remote partitioning, these step copies are executed on separate nodes. Just like in case of remote chunking, separate components from spring-batch-integration module are responsible for configuring step as a remote partitioning-based. In the sample application, partitions are handled by threads within the same virtual machine (just to make the deployment easier), but it’s enough to extract slave components to separate application context (or to define master/slave Spring profiles) to make partitions to be executed on a separate nodes.
- 
https://github.com/stellaxxx/batch/wiki/Difference-between-spring-batch-remote-chunking-and-remote-partitioning

---------------------------------------------
- http://www.ontheserverside.com/blog/2014/07/23/horizontal-and-vertical-scaling-strategies-for-batch-applications
- https://stackoverflow.com/questions/20323229/difference-between-spring-batch-remote-chunking-and-remote-partitioning
- https://subscription.packtpub.com/book/application_development/9781783553372/8/ch08lvl1sec46/remote-chunking
- https://github.com/spring-projects/spring-batch/tree/master/spring-batch-samples#remote-chunking-sample
- https://github.com/mminella/scaling-demos/tree/master/remote-chunking
- https://github.com/chrisjs/remote-chunking
- https://github.com/ghillert/spring-batch-integration-sample/tree/master/payment-import-remote-chunking
- https://github.com/vaquarkhan/Spring-Batch-scaling-strategies
