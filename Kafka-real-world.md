- https://eventsizer.io/partitions

              Maximum throughput: 1.5 GBps

              Maximum usable storage: 12 TBs

             Maximum topic partitions: 24,000 (includes replica partitions)

            Maximum client requests per second: 720,000

            Maximum client connections: 14,400


**Rate of Growth **
Let p be the producer’s throughput and let q be the consumer’s throughput. And assume that p > q. Otherwise, again the queue is not needed. Consider for example, if producer is producing at the rate of 8000 requests/sec whereas the consumer is consuming at 4000 requests/sec, every second the consumer is accumulating behind 4000 requests than the producer. If both are operating at constant rate, the backlog will grow at the rate of 4000 requests/sec. Hence, the rate of growth of the queue is p-q.

For example, if producer is producing 8000 requests/second and consumer is processing 4000 requests/second and we expect the peak to last for 8 hours, we may need to hold (8000–4000)*8*60*60=115 million messages for some time. If each message is 4K, 109 GB storage space is required.


- 
![image](https://user-images.githubusercontent.com/3491908/188194666-d9ef824d-32b8-4eea-b067-6e54590f3741.png)
![image](https://user-images.githubusercontent.com/3491908/188194810-30579532-317b-4b0c-ac56-5446b7471797.png)

**Retention Period**

In our example above, with common sense, for the number of produced messages in 8 hours by producer, we are expecting 16 hours to process them, as the consumer is half slower than the producer. Hence, we need the messages to be available in queue for at least 16 hours so that the consumer gets a chance to process them.


**Number of Partitions**

Kafka introduces parallelism using number of partitions. Indirectly, this also limits the number of parallel consumers you can have which is limited by the number of partitions in Kafka. Each consumer can only operate on one partition at a time.

This enables us to process the messages in parallel. Each consumer is assigned a specific partition dynamically. Let us call this metric as parallelism factor. The more the number of partitions, we can have more consumers processing messages in parallel. If no ordering is necessary between messages, we can increase this factor to increase the number of messages that can be processed in parallel.

**Best Practice **

- https://docs.aws.amazon.com/msk/latest/developerguide/bestpractices.html
- https://medium.com/@chkamalsingh/kafka-white-paper-594d6ab2fb6b
- https://infohub.delltechnologies.com/static/media/48e14554-a272-4cb0-8996-80ac6dd016b8.pdf
- https://medium.com/@chkamalsingh/kafka-white-paper-594d6ab2fb6b
