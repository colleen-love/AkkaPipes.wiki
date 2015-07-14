For a crash course in akka actors, check out the [official documentation](http://doc.akka.io/docs/akka/snapshot/java.html). Since wrapper pipes deal with the ActorRefs of their inner pipes, it's a good idea to understand the akka framework before creating one of these.

Wrapper pipes look a lot like the other types of pipes at first glance - here's the parent class:

    public abstract class WrapperPipe {
        public LoadBalancingPipeWrapper(List<Class> innerPipes) { ... }
        public abstract void ingest(Object message);
        protected ActorRef buildInnerPipe() { ... }
    }

However, they are quite different:

1. Wrapper pipes do not take type arguments - they don't care about the information being passed through them. Wrapper pipes shouldn't ever touch the data they receive. 

2. The ingest method on wrapper pipes does not return anything. It passes all messages down to the wrapper's inner pipes which handle returning the data. For this reason it's important that wrapper pipes are transparent. They should send messages as their sender.

3. Their constructor must be explicitly written and they must call their parent constructor while passing through the 'innerPipes' parameter.

Here's an simple example wrapper:

    public class SpinUpPipeWrapper extends WrapperPipe {
        public SpinUpPipeWrapper(List<Class> innerPipes) {
            super(innerPipes);
        }
        @Override
        public void ingest(Object message) {
            ActorRef innerPipe = buildInnerPipe();
            innerPipe.tell(message, getSender());
            innerPipe.tell(PoisonPill.getInstance(), getSender());
        }
    }

This wrapper call's it's super's constructor on construction. This is necessary in order for the wrapper to create inner pipes.

When this wrapper receives a message it spins up a new inner pipe. It uses the method buildInnerPipe(), a protected method provided by WrapperPipe, to create an instance of the enclosed pipe. This method returns an actor ref which can be used to access the pipe just like any other akka actor. This particular wrapper sends a PoisonPill to the inner pipe; this will cause the pipe to destroy itself after it's finished processing this message.

Notice how the wrapper tells the message as it's sender. This is extremely important, the inner pipes will need to respond directly to whomever originally sent this message.

Here's another wrapper example:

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

Again, the constructor calls the super's constructor, the wrapper uses the buildInnerPipes() method to create inner pipes, and the wrapper routes message as it's sender.