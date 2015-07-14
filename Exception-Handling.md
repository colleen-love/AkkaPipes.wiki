Error handlers need to extend the ErrorHandler class. They have one method which takes an ErrorMessage parameter.

    public class SimpleErrorHandler extends ErrorHandler {
        @Override
        public void onError(ErrorMessage message) {
            System.out.println(message.getErrorType() + ": " + message.getMessage());
        }
    }

In order for a class to throw an error, it must explicitly send it's error message to it's error handler and then return null;

    public class LogIfFrienlyPipe extends SideEffectPipe<String, String> {
        @Override
        public String ingest(String s) {
            if (s.toUpperCase().equals(s)) {
                reportError(new ErrorMessage(Error.class, "You're yelling!"));
                return null;
            } else {
                System.out.println(s);
                return s;
            }
        }
    }

The reportError() method directs the error message to the pipe's error handler. Since error handling is also concurrent, the pipe can go on to process more messages while it's error is being dealt with. If errors take a long time to handle or occur very frequently, the error handler can be wrapped by a wrapper just like other pipes. 

The ErrorMessage class itself just contains a type of error and a string to use in order to identify the particular error.