TODO: complete this

# Best Practices

This section describes Trickle usage patterns that we've identified as beneficial.

## Separate graph creation from execution

Rationale: graph creation is quite expensive, and for performance reasons, you don't want that to happen when serving requests. Graph creation can and should be done as a one-off setup, and then you can store the call graph and use it at runtime. Something like this:

```java
class AsyncThing {
  private static final Name<String> G1_PARAM1 = Name.named("parameter 1 for graph 1");
  private static final Name<OtherType> G1_PARAM2 = Name.named("parameter 2 for graph 1");

  private final Graph<String> graphOne;
  private final Graph<Integer> graphTwo;

  public AsyncThing(Service1 service1, Service2 service2, Service3 service3) {
    // argument checks
    graphOne = wireGraphOne(service1, service2);
    graphTwo = wireGraphTwo(service2, service3);
  }

  public ListenableFuture<String> call1(String parameter1, OtherType parameter2) {
    return graphOne.bind(G1_PARAM1, parameter1).bind(G1_PARAM2, parameter2).run();
  }

  public ListenableFuture<Integer> call2() {
    return graphTwo.run();
  }
}
```


## Limit Side-Effects

TODO, but this is a best practice for any concurrent programming.

# Candidates

This section describes Trickle usage patterns that have been suggested as useful, but which we don't yet feel we understand well enough to say if and when they are useful.

## Graph/Function naming

TODO: 