Run command :           

       mvn enforcer:enforce



Add into POM file 



					<build>
						<plugins>
							<plugin>
								<groupId>org.springframework.boot</groupId>
								<artifactId>spring-boot-maven-plugin</artifactId>
							</plugin>

				<!-- 
							<plugin>
								<groupId>org.apache.maven.plugins</groupId>
								<artifactId>maven-enforcer-plugin</artifactId>
								<version>1.0.1</version>
								<executions>
									<execution>
										<id>enforce-versions</id>
										<goals>
											<goal>enforce</goal>
										</goals>
									</execution>
								</executions>
								<configuration>
									<rules>
										<AlwaysPass />
									</rules>
									<fail>true</fail>
								</configuration>
							</plugin> -->

				  <plugin>
							<groupId>org.apache.maven.plugins</groupId>
							<artifactId>maven-enforcer-plugin</artifactId>
							<version>1.4.1</version>
							<executions>
								<execution>
									<id>dependency-convergence</id>
									<phase>install</phase>
									<goals>
										<goal>enforce</goal>
									</goals>
									<configuration>
										<rules>
											<DependencyConvergence />
										</rules>
										<fail>true</fail>
									</configuration>
								</execution>
								<execution>
									<id>default-cli</id>
									<goals>
										<goal>enforce</goal>
									</goals>
									<configuration>
										<rules>
											<DependencyConvergence/>
										</rules>
										<fail>true</fail>
									</configuration>
								</execution>
							</executions>
						</plugin>

						</plugins>

					</build>
