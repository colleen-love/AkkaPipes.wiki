#Pipe Creation

When creating pipes, you must extend one of the pipe stereotypes depending on the pipe's function.

[Pipe](https://github.com/collinscangarella/AkkaPipes/wiki/Pipe): this is a simple pipe. It takes in an object of one type and spits out an object of another type. Extend from this pipe when your pipe will transform one object to another or change one object and return the changed object.

[MultiPipe](https://github.com/collinscangarella/AkkaPipes/wiki/MultiPipe): this pipe spits out several objects for every one put in. Extend from this pipe when your pipe will transform one object into one or more different objects. Each resulting object will be passed through the rest of the pipeline individually.

[FilterPipe](https://github.com/collinscangarella/AkkaPipes/wiki/FilterPipe): this pipe decides whether or not an inputted object will pass through onto the next pipe. Extend from this pipe when your pipe will decide if an object is suited to pass through the rest of the pipeline. If not, the ingest method will return null.

[SideEffectPipe](https://github.com/collinscangarella/AkkaPipes/wiki/SideEffectPipe): this pipe passes through the same object, unchanged. Extend from this pipe when your pipe will cause a side effect to occur (logging, putting an object in the database, etc) and will pass along the same object unchanged. 
