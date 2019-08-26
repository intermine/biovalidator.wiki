## Benchmarking tool used
1. [openjdk jmh](https://openjdk.java.net/projects/code-tools/jmh/)

## System specification on which benchmarks performed
1. Operating System: Ubuntu 18.01
2. Ram : 8GB
3. Processor speed : 1.6  GHz

## Notes
1. 'Score' field in the benchmarks given the average time spent in Millisecond 

## 1. Fasta Benchmarks
```
 Benchmark                               Mode  Cnt  Score   Error  Units
 FastaBenchMarks.withApprox100mbDNAFile    ss    5  0.307 ± 0.142   s/op
 FastaBenchMarks.withApprox500mbRNAFile    ss    5  1.724 ± 1.072   s/op
```

## 2. GFF3 benchmarks
```
 GFFBenchMarks.withApprox100MBFile         ss    5  1.759 ± 0.210   s/op
 GFFBenchMarks.withApprox500mbFile         ss    5  6.322 ± 0.684   s/op
```

## 3. CSV benchmarks
```
CsvBenchMarks.withApprox100MBFile         ss    5  0.845 ± 0.132   s/op
```
## 4. VCF benchmarks
```
 VcfBenchMarks.withApprox100MBFile         ss    5  0.958 ± 0.169   s/op
```