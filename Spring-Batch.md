     
![alt text](https://docs.spring.io/spring-batch/4.1.x/reference/html/images/chunk-oriented-processing.png)

https://www.slideshare.net/stephenbhadran/sbjug-building-beautiful-batch-jobs


The ItemReader interface has one “read” method that is called multiple times, each call returns one item read from the source and returning null when all input data has been exhausted. The resulting output of the ItemReader is collected into a list that is used to apply the business rules. There are many default implementations of ItemReader that have been provided with Spring Batch such as FlatFileItemReader, JdbcCursorItemReader, JdbcPagingItemReader, JpaPagingItemReader and StoredProcedureItemReader. Due to the extensibility of Spring Batch, you also have the ability to implement your own custom ItemReader if your requirements fall outside of the scope of the existing pre-built implementations.

The ItemProcessor interface has one “process” method that is used for item transformation through applied business rules. Given an input item, which is one item resulting from the output of the ItemReader, apply the business rules and the processor either returns the modified item or a new item for continued processing. Or if continued processing of the item should not take place, the ItemProcessor should return a null value effectively filtering out the item. You also have the ability to chain processors together to apply very complex business rules, with the output of one processor becoming the input of the next processor in the chain and so on. Within the ItemProcessor implementation is where the bulk of the work by the developer will be as this is where most of your business logic will be applied. The resulting output of the ItemProcessor is collected into a list that will then be fed to the ItemWriter for output processing.

The ItemWriter interface has one “write” method and that is called one time for the chunk being processed and is supplied the list items for generic output. There are many default implementations of ItemWriter that have been provided by Spring Batch such as FlatFileItemWriter, JdbcBatchItemWriter, and JpaItemWriter to name a few. Once again you also have ability to implement your own ItemWriter if you find that the provided implementations don’t fit your needs, one such example would be a PDF writer for generating reports.

###Listener
- https://github.com/vaquarkhan/vaquarkhan/wiki/Spring-Batch-Listener

- JobExectionListener ( beforeJob, afterJob) @BeforeJob, @AfterJob
- StepExecutionListener ( beforeStep, afterStep) @BeforeStep, @AfterStep
- ChunkListener( beforeChunk, afterChunk ) @BeforeChunk, @AfterChunk
- ItemReadListener (beforeRead, afterRead, onReadError) @BeforeRead, @AfterRead, @OnReadError
- ItemProcessListener( beforeProcess, afterProcess, onProcessError ) @BeforeProcess, @AfterProcess, @OnProcessError
- ItemWriteListener ( beforeWrite, afterWrite, onWriteError ) @BeforeWriter, @AfterWrite, @OnWriteError

     stepBuilders.get("step")
          .<Partner,Partner>chunk(1)
          .reader(reader())
         .processor(processor())
         .writer(writer())
         .listener(logProcessListener())
         .faultTolerant()
         .skipLimit(10)
         .skip(UnknownGenderException.class)
         .listener(logSkipListener())
         .build();

-------------------------------------------------------------------


				@Bean
				public Job retrySample() {
					return jobBuilderFactory.get("retrySample").start(mockStep()).build();
				}

				@Bean
				public Step mockStep() {

					return stepBuilderFactory.get("mockStep")
								.<String, String>chunk(1)
								.reader(itemReader()) 
								.writer(itemWriter())
								.faultTolerant()
								.retry(Exception.class)
								.retryLimit(10)

								.build();            

				}

				@Bean
				@JobScope
				public ItemReader<String> itemReader() {
					return new ItemReader<String>() {

						@Override
						public String read() throws Exception {
							return "dkafj";
						}
					};
				}

				@Bean
				@JobScope
				public ItemWriter<String> itemWriter() {
					return new ItemWriter<String>() {
						@Override
						public void write(List<? extends String> items) throws Exception {
							items.forEach(item -> {System.out.println("got" + item);});
							throw new Exception("booom");

						}
					};           
				}



-------------------------------------------------------------------
T
fault tolerant means that when an exception is thrown in processor, it will be processed in skip listener and then the next row/item will be processed in processor.

The ItemWriter receives a list of items to write. If a skippable exception is thrown, Spring Batch attempts to determine which item actually caused the exception so only that item is skipped. The way this is done is the transaction is rolled back, the commit interval is changed to 1, and each item is then reprocessed and the write is attempted again. This allows only the item with the error to be skipped instead of needing to skip the entire chunk.

- https://stackoverflow.com/questions/34529149/spring-batch-rollback-items
- https://searchcode.com/codesearch/view/96805634/

### Why Spring Batch doesn't implement behavior same as behavior on ItemWriter.write: failed chunk are divided onto chunks with size=1 and then processed on dedicated transaction?

When an exception is thrown during the process or write phase of the step, we can provide the item that caused the error because we have a valid item. The issue with an exception that occurs during the read phase is that since an exception has been thrown, we don't have an item to give to anyone. The only way a reader has to communicate what the input was that caused the exception is by embedding information about that input into the exception being thrown. An example of this is when an exception is thrown during the parsing of a line in the FlatFileItemReader, we throw a FlatFileParseException. That exception has both the line number and the contents of the line that caused the exception. You can use the ItemReadListener#onReadError method to catch the exception and obtain the information provided in the exception there.

### How I can log failed items?

With XML, the ability to provide insight into what went wrong is difficult since it's not really within the reader's control (it's really a function of the unmarshaller and what went wrong there). The best you can do is to impute the bad record from the record count (via the ExecutionContext). That would tell you what number record caused the error within your XML file.





- https://spring.io/guides/gs/batch-processing/
- https://stackoverflow.com/questions/14010234/spring-batch-commit-interval-and-skip-limit
- https://stackoverflow.com/questions/24233821/skippable-exception-classes-for-spring-batch-with-java-based-configuration
- https://stackoverflow.com/questions/39134634/spring-batch-java-config-skip-step-when-exception-and-go-to-next-steps/39143725
- https://docs.spring.io/spring-batch/4.1.x/reference/html/step.html#configuringSkip

----------------------------------------------------------------------------------------
Profile :+1: 

set SPRING_PROFILES_ACTIVE=default,qa

Externalize values :+1: read more in 

java -cp  C:\dataloader\Vkhan-dataloader-1.0.0.jar -Dloader.main=com.khan.vaquar.dataloader.dataLoaderApp -Dloader.path=C:\dataloader\test-dataloader\ org.springframework.boot.loader.PropertiesLauncher -Dspring.profiles.active=default,qa --spring.config.location=C:\dataloader\config\propertiesfile\

Externalize domain and mapper jars :+1: 
#TBD


----------------------------------------------------------------------------------------


- https://medium.com/fintonic-engineering/spring-batch-introduction-take-2-6e31af6d2c99
- https://dzone.com/articles/spring-batch-tutorial-spring
- https://dzone.com/articles/spring-batch-csv-processing
- https://github.com/nyla-solutions

--------------------------------------------------------------------------------------
Example 



					import java.util.Arrays;
					import java.util.List;

					import org.springframework.batch.core.Job;
					import org.springframework.batch.core.JobExecution;
					import org.springframework.batch.core.JobParameters;
					import org.springframework.batch.core.Step;
					import org.springframework.batch.core.StepExecution;
					import org.springframework.batch.core.annotation.OnSkipInProcess;
					import org.springframework.batch.core.annotation.OnSkipInRead;
					import org.springframework.batch.core.annotation.OnSkipInWrite;
					import org.springframework.batch.core.annotation.OnWriteError;
					import org.springframework.batch.core.configuration.annotation.EnableBatchProcessing;
					import org.springframework.batch.core.configuration.annotation.JobBuilderFactory;
					import org.springframework.batch.core.configuration.annotation.StepBuilderFactory;
					import org.springframework.batch.core.launch.JobLauncher;
					import org.springframework.batch.item.ItemReader;
					import org.springframework.batch.item.ItemWriter;
					import org.springframework.batch.item.support.ListItemReader;
					import org.springframework.beans.factory.annotation.Autowired;
					import org.springframework.context.ApplicationContext;
					import org.springframework.context.annotation.AnnotationConfigApplicationContext;
					import org.springframework.context.annotation.Bean;
					import org.springframework.context.annotation.Configuration;

					@Configuration
					@EnableBatchProcessing
					public class MyJob {

						@Autowired
						private JobBuilderFactory jobs;

						@Autowired
						private StepBuilderFactory steps;

						@Bean
						public ItemReader<Integer> itemReader() {
							return new ListItemReader<>(Arrays.asList(1, 2, 3, 4, 5, 6, 7, 8, 9, 10));
						}

						@Bean
						public ItemWriter<Integer> itemWriter() {
							return items -> {
								for (Integer item : items) {
									if (item.equals(3)) {
										throw new Exception("No 3 here!");
									}
									System.out.println("item = " + item);
								}
							};
						}

						@Bean
						public Step step() {
							return steps.get("step")
									.<Integer, Integer>chunk(5)
									.reader(itemReader())
									.writer(itemWriter())
									.faultTolerant()
									.skip(Exception.class)
									.skipLimit(10)
									.listener(new StepExecutionListener())
									.build();
						}

						@Bean
						public Job job() {
							return jobs.get("job")
									.start(step())
									.build();
						}

						public class StepExecutionListener {

							@OnSkipInRead
							public void onSkipInRead(Throwable t) {
								System.err.println("On Skip in Read Error : " + t.getMessage());
							}

							@OnSkipInWrite
							public void onSkipInWrite(Integer item, Throwable t) {
								System.err.println("Skipped in write due to : " + t.getMessage());
							}

							@OnSkipInProcess
							public void onSkipInProcess(Integer item, Throwable t) {
								System.err.println("Skipped in process due to: " + t.getMessage());
							}

							@OnWriteError
							public void onWriteError(Exception exception, List<? extends Integer> items) {
								System.err.println("Error on write on " + items + " : " + exception.getMessage());
							}}

						public static void main(String[] args) throws Exception {
							ApplicationContext context = new AnnotationConfigApplicationContext(MyJob.class);
							JobLauncher jobLauncher = context.getBean(JobLauncher.class);
							Job job = context.getBean(Job.class);
							JobExecution jobExecution = jobLauncher.run(job, new JobParameters());
							StepExecution stepExecution = jobExecution.getStepExecutions().iterator().next();
							System.out.println("WriteSkipCount = " + stepExecution.getWriteSkipCount());
						}

					}
