Pipes are configured in the Schematic class. Think of a schematic as a tree. There is only one root, from which nodes can be added. Each node has it's own class, children, wrapper, and error handler. Each wrapper and error handler can also be wrapped (ad infinitum), if necessary. 

The schematic class must be instantiated using the root pipe. 

    Schematic schematic = new Schematic(LogStringPipe.class);

The root can be accessed via:

    Schematic.Pipe root = schematic.getRoot();

One pipe can split, it will send the same object down each pipeline: 

    Schematic.Pipe lowercase = root.addChild(LowercasePipe.class);
    Schematic.Pipe uppercase = root.addChild(UppercasePipe.class);

Several pipes can merge back into one, as well:

    Schematic.Pipe log = lowercase.addChild(LogStringPipe.class);
    uppercase.addChild(log);
    log.addChild(LowercasePipe.class)
            .addChild(LogIfFrienlyPipe.class);

Setting wrappers and error handlers for pipes can be done:

    log.wrap(LoadBalancingPipeWrapper.class);
    log.setErrorHandler(SimpleErrorHandler.class);

They can also be cleared:

    log.clearErrorHandler();
    log.clearWrapper();

The schematic itself can have default wrappers and error handlers, as well. These are applied to all existing and new pipes. They replace any existing error handlers or wrappers, respectively.

    schematic.setGlobalErrorHandler(SimpleErrorHandler.class);
    schematic.setGlobalWrapper(LoadBalancingPipeWrapper.class);

These can be overridden afterwards, as well.

    Schematic.Wrapper wrapper = uppercase.wrap(SpinUpPipeWrapper.class);
    wrapper.wrap(LoadBalancingPipeWrapper.class);

And as you can see, wrappers themselves can be wrapped.

This schematic looks like this (wrappers and error handlers are omitted):

    LogStringPipe -> LowercasePipe -> LogStringPipe -> LowercasePipe -> LogIfFriendlyPipe
                 \-> UppercasePipe ->/

Every pipe has the default error handler. Every pipe except for uppercase has the default wrapper, too. 

Uppercase's wrapper looks like this:

    LoadBalancingPipeWrapper[SpinUpPipeWrapper[UppercasePipe]]

Upon receiving a message, uppercase's outermost LoadBalancingPipeWrapper will direct the message to one of four SpinUpPipeWrappers which will then spin up a new uppercase pipe. This isn't the most useful setup for a pipe that puts a string in uppercase, but it could be useful for a responsive program which requires the average memory footprint to be low and has an inner pipe which takes a long time to create.