Multipipes are very similar to regular pipes. The only difference is that the 'ingest' method returns an iterable of type O. Every element in this iterable will be sent through the rest of the pipeline. 

Here's a simple multipipe example:

    public class SplitSentencePipe extends MultiPipe<String, String> {
        @Override
        public Iterable<String> ingest(String s) {
            return Arrays.asList(s.split(" "));
        }
    }

As you can see, it returns a list of words from an original sentence. Each of these strings will be sent individually to the next pipe in the pipeline.

If we combine this with a simple logging pipe:

    public class LogStringPipe extends SideEffectPipe<String> {
        @Override
        public String ingest(String s) {
            System.out.println(s);
            return s;
        }
    }

In the following code:

    Schematic schematic = new Schematic(LogStringPipe.class);
    schematic.getRoot()
            .addChild(SplitSentencePipe.class)
            .addChild(LogStringPipe.class);
    PipeBuilder builder = new PipeBuilder(PipeSystem.GetSystem());
    PipeOpening<String> opening = builder.build(schematic);
    opening.put("Hello world");

We'll get the output:

    Hello world
    Hello
    world

or sometimes:

    Hello world
    world
    Hello