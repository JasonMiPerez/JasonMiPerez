# Jason Perez

Computer engineering at **The City College of New York**. I build systems for robot learning, scientific computing, and quantum-circuit research, mainly in **Python, C++, and CUDA**.

## Selected projects

| Project | My work and what you can explore |
| --- | --- |
| **[SO-101 Pick and Place](https://github.com/JasonMiPerez/so101-pick-and-place)** | Demonstration collection, ACT training, and causal gripper control. [Watch the robot move a block onto a plate](https://www.youtube.com/watch?v=zE7QvGqxlQA), then [download the trained model](https://github.com/JasonMiPerez/so101-pick-and-place/releases/tag/model-v1) or run the offline controller example. |
| **[NYC Mobility Observatory](https://github.com/JasonMiPerez/nyc-mobility-observatory)** | CPU/GPU pipelines and benchmarks over 20.3 million source taxi records. [Explore the dashboard](https://jasonmiperez.github.io/nyc-mobility-observatory/) or inspect the [measurement methodology](https://github.com/JasonMiPerez/nyc-mobility-observatory/blob/main/docs/native-pipeline-results.md). |
| **[BLAST Reliable UDP](https://github.com/JasonMiPerez/blast-reliable-udp)** | Receiver with missing-record tracking and double-buffered disk writing; built with sender author Yusuf Dirawi. Includes measured packet-loss experiments and integrity checks. |
| **[Sinkhorn CPU/GPU Benchmark](https://github.com/JasonMiPerez/sinkhorn-cpu-gpu-benchmark)** | Matched NumPy/CuPy optimal-transport solver, analytic checks, and 672 retained measurements. See where batching changes the CPU/GPU crossover, including transfer costs. |
| **[Apple M2 GEMM Benchmark](https://github.com/JasonMiPerez/apple-m2-gemm-benchmark)** | FP64 NEON/FMA kernel, odd-size handling, and scalar O0/O3 comparisons. Historical results are accompanied by 144 fresh numerical checks. |
| **[TrueFare: merged contribution](https://github.com/yuss93/truefare/pull/1)** | CSV trip imports, API validation, evaluation tooling, and multilingual frontend improvements for the IBM AI Builders Challenge. |

## Quantum computing research

In Professor Samah Saeed's [Secure & Reliable Systems Laboratory](https://sers.ccny.cuny.edu/jason-perez/), I have worked on circuit generation, feature extraction, model training, and synthesis benchmarking.

Coauthor of [*Stability and Reproducibility in Heuristic Unitary Synthesis for Quantum Circuits*](https://doi.org/10.1145/3787109.3816401), with Christian Rasmussen, Ed Younis, Wibe Albert de Jong, and Samah Saeed.

- **[Pauli Synthesis Lab](https://github.com/JasonMiPerez/pauli-synthesis-lab):** overlap/window parity-tree construction with a conventional baseline and an independent unitary verifier.
- **[Quantum Synthesis Budgeting](https://github.com/JasonMiPerez/quantum-synthesis-budgeting):** small-circuit features and fixed multistart allocation schedules, illustrated with synthetic circuits.

## More engineering and mathematics

| Area | Repositories |
| --- | --- |
| Digital hardware | [FP8 dot product in VHDL](https://github.com/JasonMiPerez/fp8-dot-product-vhdl) · [Signed CMOS multiplier](https://github.com/JasonMiPerez/cmos-signed-multiplier) · [16-bit CMOS counter](https://github.com/JasonMiPerez/cmos-16-bit-counter) |
| GPU integration | [CUDA spatial indexing](https://github.com/JasonMiPerez/cuda-spatial-indexing) · [CUDA Haversine for Python](https://github.com/JasonMiPerez/cuda-haversine-python) |
| Optimization and estimation | [Water-restoration optimization](https://github.com/JasonMiPerez/water-restoration-optimization) · [WaterBridge estimation](https://github.com/JasonMiPerez/waterbridge-estimation-benchmark) |
| Mathematical tools | [Bloch sphere lab](https://github.com/JasonMiPerez/bloch-sphere-lab) · [Numerical methods lab](https://github.com/JasonMiPerez/numerical-methods-lab) |

Each repository explains my contribution, collaborators, validation, and limitations. Historical measurements are distinguished from current checks. Course Trek and broader working research collections remain private.
