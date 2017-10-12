Tests are written as unit tests by using Contiperf2 and JUnit libraries and are located under the PerformanceTest class.
Performance tests are run as Jenkins jobs in a Linux based environment and the latest digidoc4j release is compared against three earlier versions. After running the performance test job in Jenkins, Contiperf2 will create a HTML-report under target/contiperf-report. Results are exported manually and results are combined in the table below.

# Performance tests results

| Test                               | 1.0.6                 | 1.0.3                 | 1.0.2              | 1.0.0                | 0.3.0 Beta 2         | jDigidoc            |
|------------------------------------|-----------------------|-----------------------|--------------------|----------------------|----------------------|---------------------|
| Validate BDoc-TM                   | 46 ms (max 512 ms)    | 42 ms (max 381 ms)    | 44 ms (max 388 ms) | 544 ms (max 5040 ms) | 342 ms (max 2270 ms) | 10ms (max 17 ms)    |
| Validate large BDoc                | 62 ms (max 98 ms)     | 75 ms (max 93 ms)     | 83 ms (120 ms)     | -                    | -                    | 147 ms (max 164 ms) |
| Validate 3 BDocs in 20 threads     | -                     | 729 ms (max 957 ms)   | 687 ms (995 ms)    | -                    | -                    | 365 ms (max 669 ms) |
| Validate BDoc with 1000 signatures | 20081 ms              | 47749 ms              | 48233ms            | 763083 ms            | 266675 ms                      | 2127 ms             |
| Validate BDoc with EU TSL          | -                     | 140 ms (max 473 ms)   | 51 ms (2349 ms)    | -                    | 492 ms (max 2424 ms) | 10 ms (max 17 ms)   |
| Open BDoc details                  | 16 ms (max 28 ms)     | 2 ms (max 12 ms)      | 4 ms (14 ms)       | 260 ms (max 937 ms)  | 256 ms (max 1907 ms) | 10 ms (max 22 ms)   |
| Save BDoc on Disk                  | 49 ms (max 210 ms)     | 2 ms (max 88 ms)      | 3 ms (max 48 ms)   | 1 ms (max 3 ms)      | 2 ms (max 7 ms)      | 6 ms (max 170 ms)   |
| Create TM signature                | 378 ms (max 547 ms)   | 258 ms (max 1362 ms)  | 211 ms (max 1265 ms) | 5978 ms (max 15861 ms) | 6444 ms (max 51845 ms) | -                   |
| Create TS signature                | 554 ms (max 687 ms)   | 280 ms (max 363 ms)   | 281 ms (max 766 ms) | 1355 ms (max 3553 ms) | 1299 ms (max 3418 ms) | -                   |
| TSL loading                        | 7867 ms (max 10039 ms)    | 5883 ms (max 8207 ms) | 6242 ms            | -                    | 29102 ms (max 48222 ms) | -                   |

Version 1.0.6 performance tests were run in an environment with the following parameters:
Intel(R) Core(TM) i5-4310M CPU @ 2.70GHz with 16GB RAM and SSD drive.
