# Jason Perez

Computer engineering student at **The City College of New York**, building software for machine learning, scientific computing, and systems. I work mainly in Python and C++, with an emphasis on reproducible experiments and clear performance measurements.

## Selected projects

### [NYC Mobility Observatory](https://github.com/JasonMiPerez/nyc-gpu-mobility)
**CPU/GPU data pipelines | Python | CUDA | Team project**

I worked on the CPU and GPU pipelines and performance benchmarks for an analysis of NYC yellow taxi trips. Across **20.3 million source records**, median pipeline processing time was **309.1 s on CPU and 36.5 s on GPU (8.47x)** over three measured trials per backend. These timings start with local files and end with saved results; downloads, independent CPU reference checks, and website deployment are excluded.

[Interactive dashboard](https://nyc-mobility-observatory-jp.briny-fern-5873.chatgpt.site/) | [Benchmark and methodology](https://github.com/JasonMiPerez/nyc-gpu-mobility/blob/main/docs/native-pipeline-results.md) | [CUDA kernel](https://github.com/JasonMiPerez/nyc-gpu-mobility/blob/main/src/mobility/backends/kernels/fused_trip_features.cu)

### [TrueFare: my merged contribution](https://github.com/yuss93/truefare/pull/1)
**API validation | Evaluation tooling | Multilingual interface**

For the IBM AI Builders Challenge, I contributed CSV trip imports, validation fixes, an evaluation runner, and multilingual frontend improvements. The merged contribution includes **17 CSV tests** and a **30-question evaluation set**, including five Spanish questions. The recorded 21/30 automated keyword/source matches are a screening result, not a factual-accuracy score.

[Pull request and contribution details](https://github.com/yuss93/truefare/pull/1) | [CSV tests](https://github.com/yuss93/truefare/blob/main/backend/tests/test_csv_upload.py) | [Evaluation runner](https://github.com/yuss93/truefare/blob/main/backend/eval/run_eval.py)

## Research

In Professor Samah Saeed's [Secure & Reliable Systems Laboratory](https://sers.ccny.cuny.edu/jason-perez/), I have worked on Python tools for quantum-circuit generation, feature extraction, model training, and synthesis benchmarking.

Coauthor of [*Stability and Reproducibility in Heuristic Unitary Synthesis for Quantum Circuits*](https://doi.org/10.1145/3787109.3816401), with Christian Rasmussen, Ed Younis, Wibe Albert de Jong, and Samah Saeed.

## Other engineering work

- **Robot learning:** ACT arm-motion predictions combined with a separate Bayesian gripper controller for a fixed-layout SO-101 pick-and-place task.
- **Reliable file transfer:** C++ receiver with missing-record tracking and double-buffered disk writing for the BLAST team project.
- **Course Trek:** Python/Django and React development for an AI-enabled course-planning platform.

Some research, coursework, and collaborative implementations remain private. The links above point to public project evidence and my individual contributions.

