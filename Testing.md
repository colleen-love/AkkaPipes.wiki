JUnit tests can be easily accomplished due to akka's testing library. The following dependencies will be needed:

    testCompile('com.typesafe.akka:akka-testkit_2.11:2.3.11')
    testCompile('junit:junit:4.12')

Creating a test is very similar to any other junit test, with one exception. Because these pipes are actors, they can't be instantiated normally. They have to be instantiated within the akka actor system which was built to totally encapsulate the actors. Fortunately for the tester, hooks are provided within the testing framework.

Here's how one goes about getting a reference to the actual object:

    private final static Props props = Props.create(UppercasePipe.class);
    private final static TestActorRef<UppercasePipe> ref = TestActorRef.create(PipeSystem.GetSystem(), props, "testA");
    private final static UppercasePipe pipe = ref.underlyingActor();

From there, unit tests can be created normally.

    @Test
    public void testUppercaseEquals() {
        assertEquals("HELLO", pipe.ingest("Hello"));
    }
