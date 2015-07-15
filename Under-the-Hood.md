Pipes are built in the following way, for each pipe in the schematic starting with the root:

1. The outermost wrapper object is instantiated (or the pipe itself if no wrappers exist).

2. The errorHandler is instantiated.

3. Any children are put into this same procedure if they haven't already been created.

4. The outermost wrapper/pipe is initialized.

Initialization differs for wrappers and normal pipes. If the outermost class is a wrapper, the message contains a list of inner classes, a list of downstream pipes, and an error handler. When the WrapperPipe's buildInnerPipe() method is called, the outermost inner class is instantiated and initialized. If this pipe is also a wrapper, a WrapperInitializationMessage is sent. Otherwise an InitializationMessage is sent. This InitializationMessage contains the downstream pipes and the error handler which were passed to the wrapper in the WrapperInitializationMessage.

After initialization pipes follow a simple paradigm for normal operation. They receive messages, ingest messages, and send messages. The null checking and initialization code has been removed from the code here.

Here's the simplified code for a message receipt:

    @Override
    public final void onReceive(Object message) {
        I inbound = (I) message;
        O outbound = ingest(inbound);
        send(outbound);
    }

The abstract message ingest is implemented by the inheriting pipes. 

    public abstract O ingest(I i);

The send message depends on the type of pipe. For a regular old pipe (and it's subclasses) looks like this:

    protected final void send(O outbound) {
        this.downstreamPipes.forEach(pipe -> pipe.tell(outbound, this.getSelf()));
    }

It simply forwards the object to each downstream pipe (which were set by the initialization message). Here's the multipipe:

    protected final void send(Iterable<O> outbound) {
        for(O o : outbound) {
            this.downstreamPipes.forEach(pipe -> pipe.tell(o, this.getSelf()));
        }
    }

which forwards each object down the pipeline.

If any errors occur in the ingest method, a new error message can be created and passed to the reportError method. This method simply forwards the error message to the error handler which was set up at initialization:

    protected void reportError(ErrorMessage errorMessage) {
        this.exceptionHandler.tell(errorMessage, this.getSelf());
    }

And that's pretty much it. It's a relatively simple facade around some akka actors, which really do all of the heavy lifting.