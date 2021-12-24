# Benchmark Results

Benchmarks are executed in GitHub Actions: [![Java CI with Maven](https://github.com/brunoborges/bench-count-digits/actions/workflows/maven.yml/badge.svg)](https://github.com/brunoborges/bench-count-digits/actions/workflows/maven.yml)

```
Benchmark                                      Mode  Cnt    Score    Error  Units
JMHDigitCounter.countDigitsByDivideAndConquer  avgt    5    1.202 ±  0.039  ns/op
JMHDigitCounter.countDigitsByDivision          avgt    5  331.257 ±  7.543  ns/op
JMHDigitCounter.countDigitsByDoWhile           avgt    5  402.188 ± 29.133  ns/op
JMHDigitCounter.countDigitsByFor               avgt    5  321.616 ±  5.260  ns/op
JMHDigitCounter.countDigitsByLogarithmic       avgt    5  354.605 ± 13.449  ns/op
JMHDigitCounter.countDigitsByPowersOfTwo       avgt    5    1.199 ±  0.033  ns/op
JMHDigitCounter.countDigitsByStringLength      avgt    5  185.964 ± 15.632  ns/op
JMHDigitCounter.countDigitsByWhile             avgt    5   69.255 ±  2.297  ns/op
```

Result from: https://github.com/brunoborges/bench-count-digits/runs/4611727195?check_suite_focus=true#step:5:366


```
Benchmark                                         Mode  Cnt    Score   Error  Units
JMHDigitCounter.countDigitsByBigDecimalPrecision  avgt    5    1.851 ± 0.027  ns/op
JMHDigitCounter.countDigitsByDivideAndConquer     avgt    5    1.203 ± 0.014  ns/op
JMHDigitCounter.countDigitsByDivision             avgt    5  332.309 ± 3.006  ns/op
JMHDigitCounter.countDigitsByDoWhile              avgt    5  411.235 ± 3.746  ns/op
JMHDigitCounter.countDigitsByFor                  avgt    5  300.520 ± 8.686  ns/op
JMHDigitCounter.countDigitsByLogarithmic          avgt    5  363.376 ± 6.878  ns/op
JMHDigitCounter.countDigitsByPowersOfTwo          avgt    5    1.202 ± 0.013  ns/op
JMHDigitCounter.countDigitsByStringLength         avgt    5  192.409 ± 7.149  ns/op
JMHDigitCounter.countDigitsByWhile                avgt    5   69.238 ± 0.906  ns/op
```