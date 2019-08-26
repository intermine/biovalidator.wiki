## Benchmarking tool used
1. [openjdk jmh](https://openjdk.java.net/projects/code-tools/jmh/)

## System specification on which benchmarks performed
1. Ram: 8GB
2. Operating System: Ubuntu 18.04.2(64-bit)
3. Processor speed: Intel® Core™ i7-8550U CPU @ 1.80GHz × 8

## Notes
1. 'Score' field in the benchmarks given the average time spent in Millisecond 


## 1. Fasta Benchmarks
```
 Benchmark                              Mode  Cnt  Score   Error  Units
 FastaBenchMarks.withApprox100MBFile    ss    5    0.308 ± 0.146   s/op
 FastaBenchMarks.withApprox500mbFile    ss    5    1.868 ± 0.649   s/op
 FastaBenchMarks.withApprox1GBFile      ss    5    2.582 ± 2.329   s/op
```

## 2. GFF3 benchmarks
```
 Benchmark                              Mode  Cnt  Score   Error  Units
 GFFBenchMarks.withApprox100MBFile      ss    5    1.759 ± 0.210   s/op
 GFFBenchMarks.withApprox500mbFile      ss    5    6.322 ± 0.684   s/op
```

## 3. CSV benchmarks
```
 Benchmark                              Mode  Cnt  Score   Error  Units
 CsvBenchMarks.withApprox100MBFile      ss    5    0.740 ± 0.099   s/op
```
## 4. VCF benchmarks
```
 Benchmark                              Mode  Cnt  Score   Error  Units
 VcfBenchMarks.withApprox100MBFile      ss    5    0.958 ± 0.169   s/op
```