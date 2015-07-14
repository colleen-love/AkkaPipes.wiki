SideEffectPipes are pipes which return the exact same thing that was put into them. Here's an example of a side effect pipe:

    public class LogStringPipe extends SideEffectPipe<String> {
        @Override
        public String ingest(String s) {
        System.out.println(s);
            return s;
        }
    }

The string is not changed in any way, it just passes right through the pipe. There is a side effect, however - the string gets logged to the console.