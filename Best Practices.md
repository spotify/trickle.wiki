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

## Name Nodes and Inputs to simplify troubleshooting

You can assign names to nodes like so:

```java
  Graph<T> g = call(someFunc).with(arg1).named("a descriptive node name");
```

If there is an exception while executing the node, Trickle will wrap that in a GraphExecutionException, with a message indicating which node was called, and which parameters and values were passed. If debugging has been turned on, the GraphExecutionException will also have a collection of nodes that have been called, with parameters and values. The resulting output can look something like this:

```
com.spotify.trickle.GraphExecutionException: call step 2(Input{person name}=anders)
	at com.spotify.trickle.GraphExceptionWrapper.wrapException(GraphExceptionWrapper.java:41)
	at com.spotify.trickle.NodeExecutionFallback.wrapIfNeeded(NodeExecutionFallback.java:61)
	at com.spotify.trickle.NodeExecutionFallback.create(NodeExecutionFallback.java:53)
	at com.google.common.util.concurrent.Futures$FallbackFuture$1.onFailure(Futures.java:469)
	at com.google.common.util.concurrent.Futures$5.run(Futures.java:1222)
	at com.google.common.util.concurrent.MoreExecutors$SameThreadExecutorService.execute(MoreExecutors.java:297)
	at com.google.common.util.concurrent.ExecutionList.executeListener(ExecutionList.java:156)
	at com.google.common.util.concurrent.ExecutionList.add(ExecutionList.java:101)
	at com.google.common.util.concurrent.AbstractFuture.addListener(AbstractFuture.java:170)
	at com.google.common.util.concurrent.Futures.addCallback(Futures.java:1234)
	at com.google.common.util.concurrent.Futures$FallbackFuture.<init>(Futures.java:457)
	at com.google.common.util.concurrent.Futures.withFallback(Futures.java:442)
	at com.google.common.util.concurrent.Futures.withFallback(Futures.java:377)
	at com.spotify.trickle.PreparedGraph.future(PreparedGraph.java:120)
	at com.spotify.trickle.PreparedGraph.run(PreparedGraph.java:94)
	at com.spotify.trickle.GraphBuilder.run(GraphBuilder.java:166)
	at com.spotify.trickle.TraverseState.futureForGraph(TraverseState.java:70)
	at com.spotify.trickle.GraphDep.getFuture(GraphDep.java:33)
	at com.spotify.trickle.PreparedGraph.future(PreparedGraph.java:102)
	at com.spotify.trickle.PreparedGraph.run(PreparedGraph.java:94)
	at com.spotify.trickle.PreparedGraph.run(PreparedGraph.java:88)
	at com.spotify.trickle.PreparedGraph.run(PreparedGraph.java:83)
	at com.spotify.trickle.example.Examples$TroubleShooting.calculate(Examples.java:199)
	at com.spotify.trickle.example.Examples.main(Examples.java:223)
	at sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
	at sun.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:57)
	at sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
	at java.lang.reflect.Method.invoke(Method.java:601)
	at com.intellij.rt.execution.application.AppMain.main(AppMain.java:134)
Caused by: java.lang.NullPointerException: expected failure
	at com.spotify.trickle.example.Examples$TroubleShooting$2.run(Examples.java:183)
	at com.spotify.trickle.example.Examples$TroubleShooting$2.run(Examples.java:180)
	at com.spotify.trickle.TrickleNode$TrickleNode1.run(TrickleNode.java:83)
	at com.spotify.trickle.PreparedGraph$1.apply(PreparedGraph.java:136)
	at com.spotify.trickle.PreparedGraph$1.apply(PreparedGraph.java:130)
	at com.google.common.util.concurrent.Futures$ChainingListenableFuture.run(Futures.java:863)
	at com.google.common.util.concurrent.MoreExecutors$SameThreadExecutorService.execute(MoreExecutors.java:297)
	at com.google.common.util.concurrent.ExecutionList.executeListener(ExecutionList.java:156)
	at com.google.common.util.concurrent.ExecutionList.add(ExecutionList.java:101)
	at com.google.common.util.concurrent.AbstractFuture.addListener(AbstractFuture.java:170)
	at com.google.common.util.concurrent.Futures.transform(Futures.java:610)
	at com.spotify.trickle.PreparedGraph.nodeFuture(PreparedGraph.java:128)
	... 16 more
Information about calls:
  call step 1(Input{person name}=anders)
  call step 2(Input{person name}=anders)
```

## Limit Side-Effects

Trickle doesn't prohibit nodes from having side effects, but as is well known, shared mutable state is what makes concurrent programming hard. Therefore, the default mindset should be to have all nodes be pure functions, and when that isn't possible, to strictly limit the nodes that do have side effects. It's in general OK for the side effect to be something that mutates data using a service call, and almost never OK for the side effect to be a change in a variable in the same JVM that, for instance, some downstream node depends on. Pass that kind of data explicitly via the return value instead.

# Candidates

This section describes Trickle usage patterns that have been suggested as useful, but which we don't yet feel we understand well enough to say if and when they are useful.

## Graph/Function naming

TODO: 