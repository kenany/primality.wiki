* For the graphs shown below, the margin of error used is the largest one out of the four results that the graph is showing.
* All benchmarks are done in Node.js v0.10.0

## Current algorithm

``` bash
$ node perf/index.js
primality x 342,931 ops/sec ±1.08% (97 runs sampled)
numbers#simple x 108,362 ops/sec ±1.19% (84 runs sampled)
numbers#millerRabin x 19,036 ops/sec ±0.96% (91 runs sampled)

Fastest is primality
```

![Chart](http://i.imgur.com/lAd2lF3.png)