POM : added plugin to create uber jar 

       <project xmlns="http://maven.apache.org/POM/4.0.0"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/maven-v4_0_0.xsd">

	<modelVersion>4.0.0</modelVersion>
	<groupId>com.hadoop.hive</groupId>
	<artifactId>hiveConnectionTest</artifactId>
	<name>HiveConnectionTest</name>
	<packaging>jar</packaging>
	<version>1.0-SNAPSHOT</version>

	<properties>
		<project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
		<hadoop.version>2.6.0</hadoop.version>
		<log4j.version>1.2.17</log4j.version>
		<hive-jdbc.version>1.1.0</hive-jdbc.version>
	</properties>
	<dependencies>
		<dependency>
			<groupId>org.apache.hive</groupId>
			<artifactId>hive-jdbc</artifactId>
			<version>2.1.0</version>
			<exclusions>
				<exclusion>
					<artifactId>jdk.tools</artifactId>
					<groupId>jdk.tools</groupId>
				</exclusion>
				<exclusion>
					<groupId>org.slf4j</groupId>
					<artifactId>slf4j-api</artifactId>
				</exclusion>
				<exclusion>
					<groupId>org.eclipse.jetty.aggregate</groupId>
					<artifactId>jetty-all</artifactId>
				</exclusion>
				<exclusion>
					<groupId>org.mortbay.jetty</groupId>
					<artifactId>jetty</artifactId>
				</exclusion>
			</exclusions>
		</dependency>
		<dependency>
			<groupId>org.apache.logging.log4j</groupId>
			<artifactId>log4j-api</artifactId>
			<version>2.8.2</version>
		</dependency>
		<dependency>
			<groupId>org.apache.logging.log4j</groupId>
			<artifactId>log4j-api</artifactId>
			<version>2.8.2</version>
		</dependency>
		<dependency>
			<groupId>org.apache.logging.log4j</groupId>
			<artifactId>log4j-core</artifactId>
			<version>2.8.2</version>
		</dependency>
		<dependency>
			<groupId>org.slf4j</groupId>
			<artifactId>slf4j-log4j12</artifactId>
			<version>1.7.26</version>
		</dependency>
	  </dependencies>


	  <build>
		<finalName>HiveConnectionTestUtils</finalName>
		<plugins>

			<!-- download source code in Eclipse, best practice -->
			<plugin>
				<groupId>org.apache.maven.plugins</groupId>
				<artifactId>maven-eclipse-plugin</artifactId>
				<version>2.9</version>
				<configuration>
					<downloadSources>true</downloadSources>
					<downloadJavadocs>false</downloadJavadocs>
				</configuration>
			</plugin>

			<!-- Set a compiler level -->
			<plugin>
				<groupId>org.apache.maven.plugins</groupId>
				<artifactId>maven-compiler-plugin</artifactId>
				<version>2.3.2</version>
				<configuration>
					<source>1.7</source>
					<target>1.7</target>
				</configuration>
			</plugin>

			<!-- Make this jar executable -->
			<plugin>
				<groupId>org.apache.maven.plugins</groupId>
				<artifactId>maven-jar-plugin</artifactId>
				<configuration>
					<!-- <excludes> <exclude>**/log4j.properties</exclude> </excludes> -->
					<archive>
						<manifest>
							<addClasspath>true</addClasspath>
							<mainClass>com.hadoop.hive.HiveJdbcConnectionTest</mainClass>
							<classpathPrefix>dependency-jars/</classpathPrefix>
						</manifest>
					</archive>
				</configuration>
			</plugin>

			<!-- Copy project dependency -->
			<plugin>
				<groupId>org.apache.maven.plugins</groupId>
				<artifactId>maven-dependency-plugin</artifactId>
				<version>2.5.1</version>
				<executions>
					<execution>
						<id>copy-dependencies</id>
						<phase>package</phase>
						<goals>
							<goal>copy-dependencies</goal>
						</goals>
						<configuration>
							<!-- exclude junit, we need runtime dependency only -->
							<includeScope>runtime</includeScope>
							<outputDirectory>${project.build.directory}/dependency- 
                         jars/</outputDirectory>
						</configuration>
					</execution>
				</executions>
			</plugin>

			<!-- Jar wit dependancy -->

			<plugin>
				<groupId>org.apache.maven.plugins</groupId>
				<artifactId>maven-shade-plugin</artifactId>
				<executions>
					<execution>
						<phase>package</phase>
						<goals>
							<goal>shade</goal>
						</goals>
					</execution>
				</executions>
				<configuration>
					<finalName>uber-${artifactId}-${version}</finalName>
					<filters>
						<filter>
							<artifact>*:*</artifact>
							<excludes>
								<exclude>META-INF/*.SF</exclude>
								<exclude>META-INF/*.DSA</exclude>
								<exclude>META-INF/*.RSA</exclude>
							</excludes>
						</filter>
					</filters>

				</configuration>
		  	</plugin>


		   </plugins>
	       </build>

          </project>



Java Code:  log4j.properties

         # Root logger option
         log4j.rootLogger=DEBUG, stdout
 
        # Direct log messages to stdout
        log4j.appender.stdout=org.apache.log4j.ConsoleAppender
        log4j.appender.stdout.layout=org.apache.log4j.PatternLayout
        log4j.appender.stdout.layout.ConversionPattern=%d{ABSOLUTE} %5p %c{1}:%L - %m%n



Test class

       package com.hadoop.hive;

       import java.sql.SQLException;
       import java.sql.Connection;
       import java.sql.ResultSet;
       import java.sql.Statement;
       import java.util.Properties;
       import org.apache.log4j.Logger;
       import org.apache.log4j.PropertyConfigurator;
       import java.sql.DriverManager;

        /**
         * 
         * java -cp -d64 -Xmx512M HiveConnectionTestUtils.
         * com.hadoop.hive.HiveJdbcConnectionTest
         * 
         * java -jar hiveConnectionTest-1.0-SNAPSHOT.jar
         * 
         * 
         * @author Vaquar Khan
         *
         */
        public class HiveJdbcConnectionTest {

	private static String driverName = "org.apache.hive.jdbc.HiveDriver";

	public static void main(String[] args) throws SQLException {

		try {
			System.out.println("Strart: ---------------------------- :Program");
			// log4jInit();
			//
			// System.out.println("init: ----------------------------log4j Init" );
			Class.forName(driverName);
			System.out.println("Driver: ----------------------------");

			Connection con = DriverManager.getConnection(
					 
 
 
 
 
                  "jdbc:hive2://XX.XXX.XXXX.XX:2181,XX.XXX.XXXX.YY:2181,XX.XXX.XXXX.ZZ:2181/;
                  serviceDiscoveryMode=zookeeper;zookeeperNameSpace=hiveserver2",
					"userid", "password");

			System.out.println("connect: ----------------------------Connected");

			Statement stmt = con.createStatement();
			// String Database = "mydb";
			// String tableName = "vkhan_Test_Table";
			// stmt.execute("use " + Database);
			// stmt.execute("drop table if exists ? + tableName);
			// stmt.execute("create table �? + tableName + ? (key int, value string)?);
			// show tables
			String sql = "select * from mydb.vkhan_Test_Table LIMIT 10";
			System.out.println("Running: " + sql);
			ResultSet res = stmt.executeQuery(sql);
			
			while (res.next()) {
				System.out.println(res.getString("id"));
			}

	
		 } catch (ClassNotFoundException e) {
			e.printStackTrace();
			System.out.println("Exception.........1...........");
		} catch (Exception e) {
			e.printStackTrace();
			System.out.println("Exception.........2...........");
		} finally {
			System.out.println("Program end ....");
			 System.exit(1);

		}

	}

	public static void log4jInit() {
		Properties properties = new Properties();
		properties.setProperty("log4j.rootLogger", "TRACE,stdout,log");
		properties.setProperty("log4j.rootCategory", "TRACE");
		properties.setProperty("log4j.appender.stdout", "org.apache.log4j.ConsoleAppender");
		properties.setProperty("log4j.appender.stdout.layout", "org.apache.log4j.PatternLayout");
		properties.setProperty("log4j.appender.stdout.layout.ConversionPattern","%d{yyyy/MM/dd HH:mm:ss.SSS} [%5p] 
                 %t (%F) - %m%n");
		properties.setProperty("log4j.appender.MyFile", "org.apache.log4j.RollingFileAppender");
		properties.setProperty("log4j.appender.MyFile.File", "my_example.log");
		properties.setProperty("log4j.appender.MyFile.MaxFileSize", "100KB");
		properties.setProperty("log4j.appender.MyFile.MaxBackupIndex", "1");
		properties.setProperty("log4j.appender.MyFile.layout", "org.apache.log4j.PatternLayout");
		properties.setProperty("log4j.appender.MyFile.layout.ConversionPattern","%d{yyyy/MM/dd HH:mm:ss.SSS} [%5p] 
                %t (%F) - %m%n");
		PropertyConfigurator.configure(properties);
		Logger logger = Logger.getLogger("MyFile");
		logger.fatal("This is a FATAL message.");
		logger.error("This is an ERROR message.");
		logger.warn("This is a WARN message.");
		logger.info("This is an INFO message.");
		logger.debug("This is a DEBUG message.");
		logger.trace("This is a TRACE message.");
	     }
           }