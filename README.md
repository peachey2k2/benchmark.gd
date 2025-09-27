Easy-to-use utility script to benchmark and rank your functions.

```gdscript
var adder := func basic_addition(a: int, b: int):
    return a + b

var arg_generator := func(i: int):
    # You'll usually want to use seeded randomness so that all
    # benchmarks use the same numbers and stay more fair.
    var a: = rand_from_seed(i)[0]
    var b: = rand_from_seed(i + 10000000)[0]
    return [a, b]

var bench := Benchmark.benchmark_with_arg_generator(adder, arg_generator)
Benchmark.print_results([bench])
```

When running this, the output will look like this:
```plaintext
Benchmark results:
 1. basic_addition   1.91 µs ± 3.14 µs   1.00 µs … 22.00 µs   100 runs
```

