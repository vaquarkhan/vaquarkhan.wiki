If the Spark is a client and Cassandra is a server and C* requires client authentication, then spark.cassandra.connection config is:

spark.cassandra.connection.ssl.enabled true
spark.cassandra.connection.ssl.trustStore.password
spark.cassandra.connection.ssl.trustStore.path truststore.jks
spark.cassandra.connection.ssl.keyStore.password
spark.cassandra.connection.ssl.keyStore.path truststore.jks
spark.cassandra.connection.ssl.trustStore.type JKS
spark.cassandra.connection.ssl.clientAuth.enabled true

If server (C*) does not require client authentication, then:
spark.cassandra.connection.ssl.enabled true
spark.cassandra.connection.ssl.trustStore.password
spark.cassandra.connection.ssl.trustStore.path truststore.jks
spark.cassandra.connection.ssl.trustStore.type JKS