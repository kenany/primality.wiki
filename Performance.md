* For the graphs shown below, the margin of error used is the largest one out of the four results that the graph is showing.
* Don't compare different graphs.
* All benchmarks are done in Node.js v0.8.16

## Current algorithm

``` bash
$ node perf/index.js
integer x 349,278 ops/sec ±0.37% (95 runs sampled)
integerArray x 335,076 ops/sec ±0.71% (98 runs sampled)
string x 50,793 ops/sec ±0.43% (97 runs sampled)
stringArray x 51,469 ops/sec ±0.47% (100 runs sampled)

Fastest is integer
```

![Chart](http://ompldr.org/vaDFobA)

The results here should be expected. Since strings need to be coerced, they take the longest.

## numbers.js' `prime.simple`

Using numbers.js' [`prime.simple`](https://github.com/sjkaliski/numbers.js/blob/f9d09781b583709b1d339e5677a7fc8196a378fd/lib/numbers/prime.js#L24-43) approach yields surprising results.

``` bash
$ node perf/index.js
integer x 111,429 ops/sec ±0.23% (95 runs sampled)
integerArray x 110,143 ops/sec ±0.29% (103 runs sampled)
string x 17,163 ops/sec ±0.18% (103 runs sampled)
stringArray x 4,859,686 ops/sec ±0.64% (89 runs sampled)

Fastest is stringArray
```

![Chart](http://ompldr.org/vaDFxaA)

## numbers.js' `prime.millerRabin`

numbers.js' [`prime.millerRabin`](https://github.com/sjkaliski/numbers.js/blob/f9d09781b583709b1d339e5677a7fc8196a378fd/lib/numbers/prime.js#L79-122) uses the [Miller–Rabin primality test](https://en.wikipedia.org/wiki/Miller%E2%80%93Rabin_primality_test).

I used the default value of `20` for `k`.

``` bash
$ node perf/index.js
integer x 19,526 ops/sec ±0.24% (102 runs sampled)
integerArray x 19,554 ops/sec ±0.33% (100 runs sampled)
string x 5,121 ops/sec ±0.38% (94 runs sampled)
stringArray x 4,264,030 ops/sec ±0.34% (94 runs sampled)

Fastest is stringArray
```

![Chart](http://ompldr.org/vaDFyMQ)