# Helix-MoE Experimental Datasets

These three workbooks cover expert behavior, GPU performance, and distributed mixture-of-experts inference in the Helix-MoE experiments.

| Workbook | Contents |
| --- | --- |
| [Expert Activation and Load](01_Expert_Activation_and_Load.xlsx) | Expert activation counts and computation times, layer-wise activation distributions, expert redundancy, and load measurements across expert-parallel configurations. |
| [Hardware and Sensitivity](02_Hardware_and_Sensitivity.xlsx) | NVIDIA H20 and A100 computation times, latency across batch sizes, observation-window sensitivity measured with KL divergence, cosine similarity across inference steps, and changes in frequently activated experts. |
| [System Performance Data](03_System_Performance_Data.xlsx) | End-to-end inference throughput and latency, expert-parallel configurations, expert update overhead, and comparisons with other MoE serving methods. |
