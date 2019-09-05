     
![alt text](https://docs.spring.io/spring-batch/4.1.x/reference/html/images/chunk-oriented-processing.png)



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
T
fault tolerant means that when an exception is thrown in processor, it will be processed in skip listener and then the next row/item will be processed in processor.

The ItemWriter receives a list of items to write. If a skippable exception is thrown, Spring Batch attempts to determine which item actually caused the exception so only that item is skipped. The way this is done is the transaction is rolled back, the commit interval is changed to 1, and each item is then reprocessed and the write is attempted again. This allows only the item with the error to be skipped instead of needing to skip the entire chunk.




- https://spring.io/guides/gs/batch-processing/
- https://stackoverflow.com/questions/14010234/spring-batch-commit-interval-and-skip-limit
- https://stackoverflow.com/questions/24233821/skippable-exception-classes-for-spring-batch-with-java-based-configuration
- https://stackoverflow.com/questions/39134634/spring-batch-java-config-skip-step-when-exception-and-go-to-next-steps/39143725
- https://docs.spring.io/spring-batch/4.1.x/reference/html/step.html#configuringSkip




