Pipes are pretty simple. There are very few things that need to be overridden when creating a new pipe. Here's the pipe's parent class:

    public abstract class Pipe<I, O> {
        public abstract O ingest(I i);
    }

The first thing to notice are the two type parameters, I and O. I (in) is the type of object that the pipe receives while O (out) is the type of object that it sends. This transformation occurs in the pipe's ingest method.

Here's a very simple pipe:


    public class ByteArrayToStringPipe extends Pipe<byte[], String> {
        @Override
        public String ingest(byte[] bytes) {
            return new String(bytes);
        }
    }

The type parameters have been explicitly set for this pipe. The ingest method takes the first type argument (byte[]) as a parameter and returns the second type parameter (String).

Another simple pipe:

    public class UppercasePipe extends Pipe<String, String> {
        @Override
        public String ingest(String s) {
            return s.toUpperCase();
        }
    }

This pipe takes a string argument and returns a string. This is still considered a normal pipe because it transforms the object in some way.

It's possible to leave type arguments in the class. For example:

    public class RemoveFirstElementPipe<T> extends Pipe<List<T>, List<T>> {
        @Override
        public List<T> ingest(List<T> ts) {
            if (ts.size() > 0) {
                ts.remove(0);
                return ts;
            }
            return ts;
        }
    }

Or even:

    public class ToStringPipe<I> extends Pipe<I, String> {
        @Override
        public String ingest(I i) {
            return i.toString();
        }
    }