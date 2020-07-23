			HikariPool-1 - configuration:
			allowPoolSuspension.............false
			autoCommit......................true
			catalog.........................none
			connectionInitSql...............none
			connectionTestQuery............."SELECT 2 FROM DUAL"
			connectionTimeout...............60001
			dataSource......................none
			dataSourceClassName.............none
			dataSourceJNDI..................none
			dataSourceProperties............{password=<masked>}
			driverClassName................."com.mysql.cj.jdbc.Driver"
			healthCheckProperties...........{}
			healthCheckRegistry.............none
			idleTimeout.....................600000
			initializationFailTimeout.......1
			isolateInternalQueries..........false
			jdbcUrl.........................jdbc:mysql://localhost:3306/xx?useUnicode=yes&characterEncoding=UTF-8
			leakDetectionThreshold..........0
			maxLifetime.....................30001
			maximumPoolSize.................10
			metricRegistry..................none
			metricsTrackerFactory...........none
			minimumIdle.....................1
			password........................<masked>
			poolName........................"HikariPool-1"
			readOnly........................false
			registerMbeans..................false
			scheduledExecutor...............none
			schema..........................none
			threadFactory...................internal
			transactionIsolation............default
			username........................"x"
			validationTimeout...............1001


- https://github.com/brettwooldridge/HikariCP#configuration-knobs-baby
- https://www.javadevjournal.com/spring-boot/spring-boot-hikari/