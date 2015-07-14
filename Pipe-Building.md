Pipes are constructed by a class called PipeBuilder. This will return a PipeOpening object into which objects can be put. That's it.

    PipeBuilder builder = new PipeBuilder(PipeSystem.GetSystem());
    PipeOpening<String> opening = builder.build(schematic);
    opening.put("Hello world");

The only caveat is that the compiler has no way of determining the type the PipeOpening as the pipe is assembled at runtime. For this reason, the programmer needs to dictate which type of PipeOpening it is at compile time and it needs to match the in type of the first pipe.

After we're done with all of the pipes in our PipeSystem we can shut it down:

    PipeSystem.CloseSystem();

But yeah. That's it. 