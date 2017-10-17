Tests are written as unit tests by using Contiperf2 and JUnit libraries and are located under the PerformanceTest class.
Performance tests are run as Jenkins jobs in a Linux based environment and the latest digidoc4j release is compared against three earlier versions. After running the performance test job in Jenkins. 
Contiperf2 will create a HTML-report under target/contiperf-report. Results are exported manually and results are combined in the table below.

# Performance tests results

**Test 17.10.2017**

| Test                               | Test in Code                 | Conditions                 | Master              | 1.0.6                | 1.0.5         | jDigidoc            |
|------------------------------------|-----------------------|-----------------------|--------------------|----------------------|----------------------|---------------------|
| Validate BDoc-TM| validateTestBDocTmSignatures| 1000 samples  in 1 thread| Average 51 ms (Max 581 ms)| Average 68 ms (Max 911 ms)| Average 68 ms (Max 644 ms)| 10ms (max 17 ms)|
| Validate large BDoc| validateLargeContainer| 1000 samples in 1 thread     | Average 920 ms (Max 2622 ms)     | Average 111 ms (Max 198 ms) | Average 68 ms (Max 644 ms) | 147 ms (max 164 ms) |
| Validate 3 BDocs in 20 threads| validateTestBDocTmSignaturesInThreads| 1000 samples in 20 threads| Average 879 ms (Max 1557 ms)    | -                    | -                    | 365 ms (max 669 ms) |
| Validate BDoc with 1000 signatures| validateBDocWith1000Signatures|1 sample in 1 thread|17764 ms|21446 ms|19585 ms| 2127 ms|
| Validate BDoc with EU TSL|N/A|N/A|N/A|N/A|N/A|N/A|
| Open BDoc details|openBDocTmContainerDetails|1000 samples in 1 thread|Average 7 ms (Max 21 ms)|Average 10 ms (Max 52 ms)|Average 14 ms (Max 205 ms)| 10 ms (max 22 ms)   |
| Save BDoc on Disk| saveExistingContainerOnDisk|1000 samples in 20 threads|Average 13 ms (Max 71 ms)|Average 21 ms (Max 146 ms)|Average 40 ms (Max 164 ms)| 6 ms (max 170 ms)   |
| Create TM signature| createBDocTmSignature|50 samples in 1 thread|Average 366 ms (Max 651 ms)|Average 359 ms (Max 655 ms)|Average 358 ms (Max 499 ms)| -                   |
| Create TS signature| createAsicSignature|50 samples in 1 thread|Average 428 ms (Max 1365 ms)|Average 412 ms (Max 638 ms)|Average 403 ms (Max 530 ms| -                   |
| TSL loading| loadingTSL|10 samples in 1 thread|Average 991 ms (Max 2277 ms)|Average 991 ms (Max 2277 ms)|2465 ms| -                   |

Values in the test results are in milliseconds:
1: Average: Average response time for 1 sample
2: Max: Maximum response time for 1 sample

As there is no SLA for digidoc4j response times are evaluated against jDigidoc where applicable.

Performance tests are run in an Jenkins Linux VM environment with the following parameters:
Intel(R) Core(TM) i7-4930K CPU @ 3.40GHz with 4GB RAM.
