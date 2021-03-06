## Problem : 

On scale PCF or kubernetes app eatup all database connections, Springboot app in a single-tenant host, when deployed in a multi-tenant host (cloud) degrades performance of other applications.

1 instance 50 fix connection pool
10 instance 500 fix connection pool
20 instance 1000 fix connection pool

---------------------

1 - Calculate the number of connections dividing the total desired number of connections for the instances of microservices will work well if you have a situation where your microservices don't need to drastically elastic scale.

2 - Not having a pool at all and let the connections be opened on demand. This is what is being used in functional programming (like Amazon lambdas). It will reduce the total number of open connections but the downside is that you lose performance as per opening connections on the fly is expensive.


------------------


connections = ((core_count * 2) + effective_spindle_count)

Where core_count is CPU cores, and effective_spindle_count is the number of disks in a RAID. For many servers, this formula would result in a connection pool of 10-20 maximum connections.


### minimumIdle

This property controls the minimum number of idle connections that HikariCP tries to maintain in the pool. If the idle connections dip below this value and total connections in the pool are less than maximumPoolSize, HikariCP will make a best effort to add additional connections quickly and efficiently. However, for maximum performance and responsiveness to spike demands, we recommend not setting this value and instead allowing HikariCP to act as a fixed size connection pool. Default: same as maximumPoolSize

### maximumPoolSize
This property controls the maximum size that the pool is allowed to reach, including both idle and in-use connections. Basically this value will determine the maximum number of actual connections to the database backend. A reasonable value for this is best determined by your execution environment. When the pool reaches this size, and no idle connections are available, calls to getConnection() will block for up to connectionTimeout milliseconds before timing out. Please read about pool sizing. Default: 10

- https://github.com/brettwooldridge/HikariCP/wiki/About-Pool-Sizing
- https://github.com/pbelathur/spring-boot-performance-analysis
- https://github.com/brettwooldridge/HikariCP/issues/1256
- https://stackoverflow.com/questions/61341863/connection-pooling-with-hikaricp-springboot-and-kubernetes
- https://www.baeldung.com/spring-boot-hikari
- https://github.com/brettwooldridge/HikariCP/wiki/Bad-Behavior:-Handling-Database-Down
- https://jaxenter.com/microservices-relational-spring-168321.
= 