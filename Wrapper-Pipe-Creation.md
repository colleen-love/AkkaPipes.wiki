Wrapper pipes look a lot like the other types of pipes at first glance - here's the parent class:

    public abstract class WrapperPipe {
        public LoadBalancingPipeWrapper(List<Class> innerPipes) { ... }
        public abstract void ingest(Object message);
        protected ActorRef buildInnerPipe() { ... }
    }

However, they are quite different:

1. Wrapper pipes do not take type arguments - they don't care about the information being passed through them. Wrapper pipes shouldn't ever be touching the data they receive. 

2. The ingest method on wrapper pipes does not return anything. It passes all messages down to their inner pipes which handle returning the data. For this reason it's important that wrapper pipes are transparent. They should pretend to be their sender. More on this in a bit.

3. Their constructor must be explicitly written and they must call their parent constructor while passing through the 'innerPipes' parameter.

Here's an example wrapper:

    public class LoadBalancingPipeWrapper extends WrapperPipe {
    
        private Class routingLogic = SmallestMailboxRoutingLogic.class;
        private Integer numberOfRoutees = 4;
        private Router router;
    
        public LoadBalancingPipeWrapper(List<Class> innerPipes) {
            super(innerPipes);
            initSystem();
        }
        @SuppressWarnings("unchecked")
        private void initSystem() {
            List<Routee> routees = new ArrayList<>();
            for (int i = 0; i < this.numberOfRoutees; i++) {
                ActorRef r = buildInnerPipe();
                getContext().watch(r);
                routees.add(new ActorRefRoutee(r));
            }
            try {
                this.router = new Router((RoutingLogic) this.routingLogic.getConstructor().newInstance(), routees);
            } catch (InstantiationException e) {
                e.printStackTrace();
            } catch (IllegalAccessException e) {
                e.printStackTrace();
            } catch (InvocationTargetException e) {
                e.printStackTrace();
            } catch (NoSuchMethodException e) {
                e.printStackTrace();
            }
        }
        @Override
        public void ingest(Object message) {
            router.route(message, getSender());
        }
    }

This wrapper acts as a load balancer with four inner pipes inside of it. It uses SmallestMailboxRoutingLogic to decide who should receive the next message.

On construction, this pipe initializes it's system of inner pipes. Note the line:

    ActorRef r = buildInnerPipe();

buildInnerPipe() is a protected method provided by the class WrapperPipe. It's used to create an instance of the enclosed pipe. It returns an actor ref which can be used to access the pipe just like any other akka actor. No arguments can be passed into the inner pipes because they are just regular old pipes.

When this pipe receives a message, it simply routes it's message into one of the inner pipes in it's router:

    router.route(message, getSender());

Notice how it routes the message as it's sender. This is extremely important, the inner pipes should be responding directly to whomever sent this message to the wrapper.