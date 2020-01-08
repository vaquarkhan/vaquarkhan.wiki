Correlation is "1:n(executor:partitions)": a Kafka partition can only be consumed by one executor, one executor can consume multiple Kafka partitions.


      "The Spark Streaming integration for Kafka 0.10 is similar in design to the 0.8 Direct Stream approach. It provides 
       simple parallelism, 1:1 correspondence between Kafka partitions and Spark partitions, and access to offsets and metadata "



      DataFrame<Row> df = spark
        .readStream()
        .format("kafka") 
        .option("kafka.bootstrap.servers", "host1:port1,host2:port2") 
        .option("subscribe", "topic1") 
        .load();

 - https://stackoverflow.com/questions/42239005/spark-structured-stream-get-messages-from-only-one-partition-of-kafka

------------------------------------------

We have a Kafka topic with 3 partitions and consuming that data using spark structured streaming. I have 3 consumers (lets say consumer group A) reading from single partition each ,now i want to read from the same topic and I want to parallelize it by creating 3 consumers (say consumer group B) again each reading from single partition. As I'm using structured streaming I can't mention group.id explicitly.

in this case we can use group.id as below for streaming

                 String processingGroup = "processingGroupA";

                  Dataset<Row> raw_df = sparkSession
                      .readStream()
                      .format("kafka")
                      .option("kafka.bootstrap.servers", consumerAppProperties.getProperty(BOOTSTRAP_SERVERS_CONFIG))
                      .option("subscribe", topicName) 
                      .option("startingOffsets", "latest")
                      .option("group.id",  processingGroup)
                      .load();


----------------------------------
Read only selected topic 

          val inputDf = spark.readStream
                 .format("kafka")
                 .option("kafka.bootstrap.servers", brokers)
                 .option("assign", """{"topic":[0]}""") 
                 .option("startingOffsets", "latest")
                 .load()