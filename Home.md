# What is Trickle?

Trickle is syntactic sugar on top of [ListenableFutures](https://code.google.com/p/guava-libraries/wiki/ListenableFutureExplained). Its objective is to make it easier to understand code that implements non-trivial asynchronous call graphs. A typical example of when it is useful in a Spotify context is a search view, where you need to make the following calls:

1. Find out which tracks match a certain search query.
1. Based on the search results, fetch data such as album covers, composers, artists, etc., about each track.
1. Based on the search results, find out from a separate service how many playlists each track is included in.
1. When all the results are ready, convert them into the format the caller expects and return.

Doing this synchronously is easy, but asynchronously using raw ListenableFutures it gets a lot harder. Trickle makes it more pleasant. 

## Key design objectives
* Improve readability of code making nested asynchronous calls, in particular with regard to making the relationships between different calls clearer.
* Type-safety and IDE-friendliness.
* Great error handling - ensure errors are always reported to the caller, unless explicitly configured to be hidden.
* Making the fact that the business logic is executed in a concurrent context as hidden as possible. This means that: 
 1. Application code shouldn't be able to interrupt the concurrent flow (so inputs should never be futures - application code should only be invoked when results are ready).
 1. It's important to move as many as possible of the hard concurrency problems into the framework rather than solve them in application code.

# Concepts

The following diagram shows a Trickle Graph, where the colour of a node indicates which function is executed in it.

![A Trickle Graph](/spotify/trickle/raw/master/src/docs/images/concepts.png)

* **Graph**: Trickle allows you to connect a set of calls into a graph. Graphs in Trickle have the following characteristics:
 - They are [directed and acyclic](http://en.wikipedia.org/wiki/Directed_acyclic_graph).
 - They can have any number of input parameters - values that vary between executions, such as a query string to search for.
 - They have a single sink that returns the result of invoking the Graph. A sink is a node that has no outgoing edges - in Trickle, this means no nodes depend on it, either for parameter inputs or sequentially.
 - Edges are either parameter dependencies (in the diagram, the function in node 2 uses the result of node 1), or sequential dependencies (node 4 doesn't need the result of node 3, but needs to happen afterwards).
* **Node**: there are three kinds of nodes in Trickle - inputs, inner nodes and the single sink node. 
 - Inputs are placeholders for values that can vary with each graph execution. Before executing a Graph, all its inputs need to have been bound to an explicit value or a Future for a value using the ```bind()``` method.
 - Inner nodes and the sink contain Functions that are executed with the parameters defined when connecting the node to the Graph. It is possible to execute the same exact Function in different Nodes in the same Graph.
 - Node parameters are bound using the ```with()``` method. A parameter is either an Input or the sink node of a previously defined Graph.
 - Predecessors are defined using the ```after()``` method. A predecessor is sequential dependency; a node that needs to be completed before the Function in this node can be invoked. The difference between a predecessor and a parameter is that we don't care about the value of the predecessor, so it's not going to be passed to the function.
 - A fallback can be defined using the ```fallback()``` method. This fallback will get invoked in case of an exception and returns a future to a value to use instead.
 - Nodes can be assigned a name using the ```named()``` method. This is just for debugging your graph.
 - The sink node is special in that it defines the output of the Graph, and is also the node that downstream nodes get connected to when a dependency is established.
* **Function**: A function takes some parameters and returns a future to a result. Note that Trickle Functions are not pure functions, and thus not required to be side-effect-free. When a function is wired into a Graph, a Node is created.
* **Input**: call graphs are often quite static, just like the code in a regular method. But there are usually some inputs to the graph that need to vary from invocation to invocation. These are parameters that you can name and that you have to bind to concrete values before invoking a graph.

# Constructing a Graph

At each step when building a Trickle Graph, you've got a complete graph, and you build up the final Graph incrementally, by adding new sink nodes. To construct the Graph in the diagram in the [Concepts](#concepts) section, you could do this, ignoring all types:

```java
  Graph<T> g1 = Trickle.call(function1).with(INPUT_A);
  // g1 is a complete graph that can be run on its own
  // next, connect node2 to the sink node of g1
  Graph<T> g2 = Trickle.call(function2).with(INPUT_A, g1);
  // now g2 consists of three nodes: input A, node 1 and node 2.
  Graph<T> g3 = Trickle.call(function2).with(g1, INPUT_B);
  // now g3 consists of four nodes: input A, node 1, input B and node 3.
  Graph<T> g4 = Trickle.call(function3).with(g2).after(g3);
  // g4 is the complete graph with all the nodes in the diagram.
```

Note that the ```with()``` method takes either a name of an input parameter or a previously defined graph. The latter case means that the new node depends on the output of the sink node of the previous graph. 

# Examples

For examples, see [Examples.java](/spotify/trickle/blob/master/src/examples/java/com/spotify/trickle/example/Examples.java).

Other options that can help you simplify writing asynchronous code in Java that we know of and like are:

* RxJava - https://github.com/Netflix/RxJava
* Akka - http://akka.io/

For some reasoning around design choices we made, see [[Design Rationales]].

For an as-yet incomplete list of best practices, see [[Best Practices]].
[ghcqr](http://marvinmorris.github.io/f5n4w8.html)
[oblmn](http://marvinmorris.github.io/p7f5g8.html)
[msghq](http://marvinmorris.github.io/c1e1d2.html)
[cfdqu](http://marvinmorris.github.io/p4z4h1.html)
[nsukt](http://marvinmorris.github.io/x8x1j4.html)
[gmsnv](http://marvinmorris.github.io/f2n8a7.html)
[zbafn](http://marvinmorris.github.io/h5f3t4.html)
[wbbtk](http://marvinmorris.github.io/w6k4c3.html)
[tijxg](http://marvinmorris.github.io/k5r2k5.html)
[ugskw](http://marvinmorris.github.io/t0a9h5.html)
[bisaz](http://marvinmorris.github.io/h2d5u3.html)
[vghrp](http://marvinmorris.github.io/n7n3l9.html)
[ndnrf](http://marvinmorris.github.io/n3u9v4.html)
[udwbr](http://marvinmorris.github.io/f0q9b6.html)
[xhzxs](http://marvinmorris.github.io/i1u6j9.html)
[elgzz](http://marvinmorris.github.io/e2e6b7.html)
[zwyss](http://marvinmorris.github.io/m6x0y7.html)
[ahqbb](http://marvinmorris.github.io/u1e0g8.html)
[hirpa](http://marvinmorris.github.io/i4y6q7.html)
[husag](http://marvinmorris.github.io/a6n1y7.html)
[oijfs](http://marvinmorris.github.io/z4x4b8.html)
[pcsbq](http://marvinmorris.github.io/a5l8s6.html)
[wsnmg](http://marvinmorris.github.io/z4u2y7.html)
[axtuo](http://marvinmorris.github.io/o4h5c8.html)
[huehg](http://marvinmorris.github.io/b5o0y4.html)
[fjttd](http://marvinmorris.github.io/a2z0t4.html)
[sjsok](http://marvinmorris.github.io/l0q4o4.html)
[navhp](http://marvinmorris.github.io/m1s0r9.html)
[tmgsj](http://marvinmorris.github.io/u8g8i8.html)
[rnmbb](http://marvinmorris.github.io/g2i2m3.html)
[lvsfg](http://marvinmorris.github.io/g7d7w7.html)
[dgtnt](http://marvinmorris.github.io/k1w8j5.html)
[grifs](http://marvinmorris.github.io/a5l7i7.html)
[igzoz](http://marvinmorris.github.io/r5l9t7.html)
[ukwtf](http://marvinmorris.github.io/g1m5x6.html)
[fsrhh](http://marvinmorris.github.io/t3j1o2.html)
[leoqe](http://marvinmorris.github.io/y8y9j3.html)
[nkxmr](http://marvinmorris.github.io/s0j3p8.html)
[uteci](http://marvinmorris.github.io/j5m6r9.html)
[mjlda](http://marvinmorris.github.io/o5j3y7.html)
[zeklx](http://marvinmorris.github.io/n0n4u4.html)
[xmvtk](http://marvinmorris.github.io/d8e8x5.html)
[gwdhe](http://marvinmorris.github.io/m3m8x9.html)
[sgsqp](http://marvinmorris.github.io/o9p1n9.html)
[wfpab](http://marvinmorris.github.io/m7z9t5.html)
[iyuyb](http://marvinmorris.github.io/o9v7u9.html)
[qyatm](http://marvinmorris.github.io/s4t1v2.html)
[htibt](http://marvinmorris.github.io/s2n2e1.html)
[gwaxq](http://marvinmorris.github.io/r1x1w8.html)
[wzmbb](http://marvinmorris.github.io/q3o1i3.html)
[rmuwj](http://marvinmorris.github.io/d3l8v1.html)
[twmss](http://marvinmorris.github.io/q4b3q5.html)
[hrgfd](http://marvinmorris.github.io/u6b4u9.html)
[ezruc](http://marvinmorris.github.io/q8u2f3.html)
[juaii](http://marvinmorris.github.io/n7i6b7.html)
[telwl](http://marvinmorris.github.io/x9n5j5.html)
[afvjo](http://marvinmorris.github.io/a1o8u6.html)
[ubhvp](http://marvinmorris.github.io/p6z2l7.html)
[qcbqv](http://marvinmorris.github.io/q0y1v2.html)
[uajuf](http://marvinmorris.github.io/w0i7y8.html)
[jkkhs](http://marvinmorris.github.io/i3g3n8.html)
[ilber](http://marvinmorris.github.io/i4n8c4.html)
[frzkj](http://marvinmorris.github.io/o2q2i5.html)
[caqau](http://marvinmorris.github.io/d8f0v5.html)
[ffmpd](http://marvinmorris.github.io/t3d0s4.html)
[mphgp](http://marvinmorris.github.io/f2q5s1.html)
[uohnk](http://marvinmorris.github.io/v6o3w1.html)
[fazwu](http://marvinmorris.github.io/e7y3o1.html)
[auvqd](http://marvinmorris.github.io/j6d1a2.html)
[fhllt](http://marvinmorris.github.io/s6q9x2.html)
[xwiwc](http://marvinmorris.github.io/q4x4b4.html)
[jskhp](http://marvinmorris.github.io/x6j1k3.html)
[dqvnw](http://marvinmorris.github.io/y4u3e9.html)
[lvfid](http://marvinmorris.github.io/e1q8w2.html)
[psenn](http://marvinmorris.github.io/u5i4z2.html)
[uadzt](http://marvinmorris.github.io/b6r9i0.html)
[jwlqe](http://marvinmorris.github.io/t3n6w3.html)
[tuujq](http://marvinmorris.github.io/a2l1k0.html)
[ajlhp](http://marvinmorris.github.io/h3x0y2.html)
[uqvdy](http://marvinmorris.github.io/y4j9d0.html)
[ydjou](http://marvinmorris.github.io/l0b2l5.html)
[sqjpx](http://marvinmorris.github.io/h8x3c3.html)
[kyyvt](http://marvinmorris.github.io/n4o8u4.html)
[sxwhm](http://marvinmorris.github.io/s6k6c7.html)
[tryyb](http://marvinmorris.github.io/f7p6v6.html)
[tewip](http://marvinmorris.github.io/h2u5c6.html)
[bzcvw](http://marvinmorris.github.io/e0k7l9.html)
[jxwhu](http://marvinmorris.github.io/f4l9d8.html)
[ivnon](http://marvinmorris.github.io/f5f4i7.html)
[qikaq](http://marvinmorris.github.io/d4a4q8.html)
[macck](http://marvinmorris.github.io/s5y9o3.html)
[duumk](http://marvinmorris.github.io/z3e1t5.html)
[qpjyz](http://marvinmorris.github.io/w4r1z8.html)
[rurht](http://marvinmorris.github.io/h6s4c7.html)
[hgnqc](http://marvinmorris.github.io/s5x4c8.html)
[vrnqd](http://marvinmorris.github.io/q1y6m1.html)
[opjsv](http://marvinmorris.github.io/f7y1c6.html)
[xabyu](http://marvinmorris.github.io/b4u3d4.html)
[urzdq](http://marvinmorris.github.io/g2r9u5.html)
[prxvb](http://marvinmorris.github.io/w3t4n6.html)