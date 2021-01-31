WIP

With Dimensions, making visualizers become much easier and replays are more space efficient. In particular, we have the design running the matches also recreate matches from the same commands agents send to the engine, so replays are comprised of just agent commands and any initial state information. This makes replay files very small, significantly lowering costs in storage.

<!--
Here's how to set it up

Let's suppose you have a design made already. This could either be in a separate folder or in its own package. Suppose it's in the package `my_design`. 

To make this design work easily with a visualizer and to employ tree shaking (basically make your bundle sizes tiny)

First install your design if needed

```
npm i my_design
```

Make sure
-->