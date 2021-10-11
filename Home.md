### Choosing the right generator

This library contains 3 generators to choose from, based on your use case. Also check the [benchmark performance figures](https://github.com/vitaly-t/primes-generator/tree/main/test).

* Default `promiseGnenerator()` - produces primes from 2 until `maxPrime = 9_007_199_254_740_881`, which is hypothetically reachable, after running for 10+ years, so it can be considered infinite. This is the most efficient method in terms of memory and CPU usage, and can produce the first million primes in under half-second.




