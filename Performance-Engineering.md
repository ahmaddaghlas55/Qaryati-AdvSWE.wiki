Phase 3 compared matched k6 runs over a synthetic database of roughly 16,000 villages. The results reflect a bounded Docker environment and a short, controlled workload. [Phase 3 comparison](https://github.com/ahmaddaghlas55/Qaryati-AdvSWE/blob/894b0efce325740a957c778ee6ef62059a8a41ee/test/load/results/phase3/comparison.json) · [Performance methodology](https://github.com/ahmaddaghlas55/Qaryati-AdvSWE/blob/894b0efce325740a957c778ee6ef62059a8a41ee/docs/performance.md)

| Phase 3 metric | Baseline | Optimized |
| --- | ---: | ---: |
| Read latency mean | 122.17 ms | 37.77 ms |
| Read latency p95 | 367.23 ms | 143.43 ms |
| Village list latency p95 | 276.38 ms | 26.65 ms |
| Representative list SQL execution | 54.567 ms | 2.959 ms |
| Read throughput | 52.16 req/s | 68.56 req/s |

Page-first listing limits related work to the selected page. The final search work additionally materialized normalized village-name values and indexed the stored values. Three final search p95 observations were **110.96 ms**, **91.03 ms** and **97.56 ms** against the contemporaneous **127.86 ms** reference. Earlier Docker runs varied, and the earlier explicit-fold attempt missed its gate. [Search results and reference](https://github.com/ahmaddaghlas55/Qaryati-AdvSWE/blob/894b0efce325740a957c778ee6ef62059a8a41ee/test/load/results/final-completion/search-closure-comparison.json)

An authenticated PATCH experiment recorded **4,083 successful updates** and reconciled **4,083 corresponding audit entries**. The measured run reported 114.23 ms p95, 200.64 requests/s and no failed requests. These numbers describe the experiment's workload and environment. Production capacity and Free-tier performance remain unmeasured by this experiment. [Measured runtime](https://github.com/ahmaddaghlas55/Qaryati-AdvSWE/blob/894b0efce325740a957c778ee6ef62059a8a41ee/test/load/results/final-completion/update-11-update-measured-runtime.json) · [Audit reconciliation](https://github.com/ahmaddaghlas55/Qaryati-AdvSWE/blob/894b0efce325740a957c778ee6ef62059a8a41ee/test/load/results/final-completion/update-11-update-measured-reconciliation.json).
