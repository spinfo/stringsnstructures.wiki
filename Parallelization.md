# Parallelization how-to

## Basics

Parallelization is needed where performance is an issue and for good measure we should heavily rely on it for all our processing components. To facilitate the whole act of creating concurrent threads, keeping track of them and effective process communication, there now is a very simple framework within the package [parallelization](../tree/master/src/main/java/common/parallelization) that you can use to easily gain the advantage of multithreading without great hassle.

The framework consists of two interfaces and two abstract classes:

* [common.parallelization.CallbackProcess](../blob/master/src/main/java/common/parallelization/CallbackProcess.java) : The interface for processes that communicate with a CallbackReceiver (see below) and otherwise run independently from the main thread.
* [common.parallelization.CallbackReceiver](../blob/master/src/main/java/common/parallelization/CallbackReceiver.java) : The interface for classes that manage running processes and receive their results and exceptions.
* [common.parallelization.CallbackReceiverImpl](../blob/master/src/main/java/common/parallelization/CallbackReceiverImpl.java) : Abstract class that implements the above interface. If you want the most convenient way to use this framework, just make your own class a child of this one.
* [parallelization.Action](../blob/master/src/main/java/common/parallelization/Action.java) : Abstract class that contains an action to conduct upon process callback.

## Example

Let's say you have a controller object that wants to spawn a process object as independent thread. Firstly, you would then make the controller object a child of `common.parallelization.CallbackReceiverImpl`:

	class ExampleCallbackReceiver extends CallbackReceiverImpl {
	  public static void main(String[] args){
	    ExampleCallbackReceiver controller = new ExampleCallbackReceiver();
	    controller.start();
	  }
	
	  public void start(){
	    // nothing yet
	  }
	}

After that there is the process object that needs to implement `common.parallelization.CallbackProcess` (which is itself a descendant of `java.lang.Runnable`):

	public class ExampleCallbackProcess implements CallbackProcess {
		
		private CallbackReceiver callbackReceiver; // The object that our results go to
		private Object inputData; // Input data, optional but needed most of the time
		
		public ExampleCallbackProcess(CallbackReceiver callbackReceiver, Object inputData) {
			this.callbackReceiver = callbackReceiver;
			this.inputData = inputData;
		}
		
		@Override
		public void run() {
			
			/* It's very important to wrap everything in try/catch
			 * here -- otherwise our CallbackReceiver would not
			 * notice should we fail due to an exception.
			 */
			try {
				// Do whatever we need to
				String result = this.inputData.toString().replaceAll("[aeiu]", "o");
				// Return the result to our CallbackReceiver
				this.callbackReceiver.receiveCallback(Thread.currentThread(), result);
				
			} catch (Exception e){
				// If we catch an exception here, report it to the CallbackReceiver
				this.callbackReceiver.receiveException(Thread.currentThread(), e);
			}
		}
	
		@Override
		public CallbackReceiver getCallbackReceiver() {
			return this.callbackReceiver;
		}
	
		@Override
		public void setCallbackReceiver(CallbackReceiver callbackReceiver) {
			this.callbackReceiver = callbackReceiver;
		}
	
	}

Back to the controlling object ExampleCallbackReceiver you can now instantiate the processes, define actions to take upon success or failure and start threads:

	public void start(){
		
		// Instantiate two processes (change string to null if you want to see a process fail with en exception)
		ExampleCallbackProcess process1 = new ExampleCallbackProcess(this, "auf der mauer auf der lauer");
		ExampleCallbackProcess process2 = new ExampleCallbackProcess(this, "sitzt ne kleine wanze");
		
		// Define action to take upon callback from process 1
		Action process1SuccessAction = new Action(){
			@Override
			public void perform(Object processResult) {
				System.out.println("Process 1 success! "+processResult.toString());
			}
		};
		// Optional: Define action to take upon failure of process 1
		Action process1FailAction = new Action() {
			@Override
			public void perform(Object processResult) {
				// processResult should be of class Exception here
				System.out.println("Process 1 failure :-( " + processResult.toString());
			}
		};
		
		// Define action to take upon callback from process 2
		Action process2SuccessAction = new Action(){
			@Override
			public void perform(Object processResult) {
				System.out.println("Process 2 success! "+processResult.toString());
			}
		};
		
		// Package processes into threads
		Thread process1Thread = new Thread(process1, "Process one");
		Thread process2Thread = new Thread(process2, "Process two");
		
		// Register processes and actions within the controlling CallbackReceiver (this object)
		this.registerSuccessCallback(process1Thread, process1SuccessAction);
		this.registerFailureCallback(process1Thread, process1FailAction);
		this.registerSuccessCallback(process2Thread, process2SuccessAction);
		
		// Lastly start the threads and lean back
		process1Thread.start();
		process2Thread.start();
	}

These examples are also present in the source code within the package `common.parallelization`. If your controlling object already is the child of another class you can also just use the `common.parallelization.CallbackReceiver` interface and implement the methods yourself.