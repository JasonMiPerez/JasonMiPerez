# Jason Perez

Computer engineering student at **The City College of New York**, building systems for robot learning, scientific computing, and quantum-circuit research. I work mainly in Python and C++, with an emphasis on reproducible experiments and clear performance measurements.

## Selected projects

### [SO-101 Pick and Place](https://github.com/JasonMiPerez/so101-pick-and-place)
**Robot learning · ACT · Bayesian gripper control**

A learned arm policy and a causal gripper controller move a block onto a plate. I collected 50 demonstrations, trained the policy, and integrated the controller. The repository includes a hardware-free example, tests, and the limits of the small fixed-layout trial: two operator-reported transfers in four attempts, with no completed autonomous empty return established.

**[Watch the robot demo](https://www.youtube.com/watch?v=zE7QvGqxlQA)** · [Controller and evidence](https://github.com/JasonMiPerez/so101-pick-and-place#controller-design)

### [NYC Mobility Observatory](https://github.com/JasonMiPerez/nyc-mobility-observatory)
**Data pipelines · Python · CUDA · Team project**

I worked on the CPU/GPU pipelines and benchmarks for NYC yellow taxi analysis. Across **20.3 million source records**, median processing time was **309.1 s on CPU and 36.5 s on GPU (8.47×)** over three trials per backend. The timing covers local files through saved results; downloads, independent reference checks, and website deployment are excluded.

[Interactive dashboard](https://nyc-mobility-observatory-jp.briny-fern-5873.chatgpt.site/) · [Benchmark methodology](https://github.com/JasonMiPerez/nyc-mobility-observatory/blob/main/docs/native-pipeline-results.md) · [CUDA kernel](https://github.com/JasonMiPerez/nyc-mobility-observatory/blob/main/src/mobility/backends/kernels/fused_trip_features.cu)

### [BLAST Reliable UDP](https://github.com/JasonMiPerez/blast-reliable-udp)
**Network protocols · C++ · Team project**

Reliable file transfer over UDP with missing-record tracking, selective retransmission, and measured experiments. I built the receiver, including double-buffered disk writing; Yusuf Dirawi built the sender. The results distinguish tested transfer conditions and success counts rather than treating UDP reliability as automatic.

[Protocol and roles](https://github.com/JasonMiPerez/blast-reliable-udp) · [Verified experimental results](https://github.com/JasonMiPerez/blast-reliable-udp/tree/main/results)

### [Sinkhorn CPU/GPU Benchmark](https://github.com/JasonMiPerez/sinkhorn-cpu-gpu-benchmark)
**Optimal transport · NumPy/CuPy · Measurement methodology**

A matched solver benchmark shows where batching makes GPU execution worthwhile. The retained study contains **672 validated solves**, with separate resident-data and transfer-inclusive timings. The repository includes CPU analytic checks, raw results, and a chart that keeps the CPU thread cap fixed.

### [Apple M2 GEMM Benchmark](https://github.com/JasonMiPerez/apple-m2-gemm-benchmark)
**C++ · ARM NEON/FMA · Numerical validation**

A small FP64 matrix kernel with odd-size handling and visible numerical checks. The historical 512×512 result was **3.94× faster than the O3 scalar-loop comparator** on the measured M2. The release adds 144 numerical cases and rejects nonfinite or incorrect output; it does not claim to outperform a tuned BLAS library.

### [TrueFare: my merged contribution](https://github.com/yuss93/truefare/pull/1)
**API validation · Evaluation tooling · Multilingual interface**

For the IBM AI Builders Challenge, I contributed CSV trip imports, validation fixes, an evaluation runner, and multilingual frontend improvements. The contribution includes **17 CSV tests** and a **30-question evaluation set**, including five Spanish questions. The recorded 21/30 automated keyword/source matches are a screening result, not a factual-accuracy score.

[Contribution details](https://github.com/yuss93/truefare/pull/1) · [CSV tests](https://github.com/yuss93/truefare/blob/main/backend/tests/test_csv_upload.py) · [Evaluation runner](https://github.com/yuss93/truefare/blob/main/backend/eval/run_eval.py)

## Quantum computing research

In Professor Samah Saeed's [Secure & Reliable Systems Laboratory](https://sers.ccny.cuny.edu/jason-perez/), I have worked on circuit generation, feature extraction, model training, and synthesis benchmarking.

Coauthor of [*Stability and Reproducibility in Heuristic Unitary Synthesis for Quantum Circuits*](https://doi.org/10.1145/3787109.3816401), with Christian Rasmussen, Ed Younis, Wibe Albert de Jong, and Samah Saeed.

- [Pauli Synthesis Lab](https://github.com/JasonMiPerez/pauli-synthesis-lab): overlap/window parity-tree construction, a conventional baseline, and an independent unitary verifier.
- [Quantum Synthesis Budgeting](https://github.com/JasonMiPerez/quantum-synthesis-budgeting): inspectable small-circuit features and fixed multistart allocation schedules, without private models or research datasets.

## More engineering and mathematics

| Project | What to explore |
| --- | --- |
| [CUDA Spatial Indexing](https://github.com/JasonMiPerez/cuda-spatial-indexing) | CUDA/Thrust spatial processing and benchmark evidence |
| [CUDA Haversine for Python](https://github.com/JasonMiPerez/cuda-haversine-python) | Native GPU integration through pybind11 and a validated reference |
| [Water-Restoration Optimization](https://github.com/JasonMiPerez/water-restoration-optimization) | Synthetic repair planning, MILP bounds, and optimality certificates |
| [WaterBridge Estimation](https://github.com/JasonMiPerez/waterbridge-estimation-benchmark) | Exact probability calculations and reproducible sampling baselines |
| [Bloch Sphere Lab](https://github.com/JasonMiPerez/bloch-sphere-lab) | Pauli states, phase invariance, and SVG visualizations |
| [Numerical Methods Lab](https://github.com/JasonMiPerez/numerical-methods-lab) | Tensor decomposition, SVD, and pivoted Gaussian elimination |

Course Trek work and broader research collections remain private. Each public repository describes its source, collaborators, validation, and limitations; historical experiments are distinguished from checks run for the release.
