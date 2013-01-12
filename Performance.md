```bash
$ node --version
v0.8.16
$ node perf/index.js
integer x 349,278 ops/sec ±0.37% (95 runs sampled)
integerArray x 335,076 ops/sec ±0.71% (98 runs sampled)
string x 50,793 ops/sec ±0.43% (97 runs sampled)
stringArray x 51,469 ops/sec ±0.47% (100 runs sampled)

Fastest is integer
```

![Chart](http://ompldr.org/vaDFobA)

Margin of error used is the largest one out of the four tests.