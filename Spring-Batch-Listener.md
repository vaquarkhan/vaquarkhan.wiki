### ChunkListener

ChunkListener is an interface for lifecycle of a chunk. A chunk can be through of as a collection of items that will be committed together.

### ItemProcessListener

This interface will listen for processing of an item. Implementation of this interface will be notified before and after item is passed to the ItemProcessor and in the event of any exceptions thrown by the processor.

#### ItemReadListener

Listener interface around the reading of an item.

### ItemWriteListener

Listener interface for the writing of items. Implementations of this interface will be notified before, after, and in case of any exception thrown while writing a list of items.

### RetryListener

Interface used internally by RetryListener adapters to provide consistent naming. Extends StepListener to allow registration with existing listener methods.

### SkipListener

Interface for listener to skipped items. Callbacks will be called by Step implementations at the appropriate time in the step lifecycle.

### StepExecutionListener

Listener interface for the lifecycle of a Step.


-----------------------------------
https://www.desynit.com/dev-zone/java/spring-batch-log-the-record-count-during-processing/