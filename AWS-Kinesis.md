Amazon Kinesis Data Streams provides two APIs for putting data into an Amazon Kinesis Stream: PutRecord and PutRecords. PutRecord allows a single data record within an API call and PutRecords allow multiple records within API call.

Each shard in a stream can accomodate up to 1 MiB/s of write and 2 MiB/s of read capacity. By default, each stream stores your data for 24 hours across 3 availability zones. You are billed per shard hour, and per PUT payload units, and for any optional features like extended data retention (up to 1 year) and enhanced fan-out.



