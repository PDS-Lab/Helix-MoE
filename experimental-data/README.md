# Helix-MoE Experimental Datasets

This directory documents the experimental datasets associated with **Helix-MoE: Efficient Distributed MoE Serving via Expert Pool and Adaptive Load Balancing**.

The datasets cover expert activation characteristics, expert load balancing, GPU performance, parameter sensitivity, and distributed MoE inference performance.

## Dataset Files

| File | Description |
| --- | --- |
| `01_Expert_Activation_and_Load.xlsx` | Expert activation frequency, expert computation time, layer-wise activation distributions, redundancy configurations, and load-balancing results. |
| `02_Hardware_and_Sensitivity.xlsx` | GPU computation time on NVIDIA H20 and A100, latency at different batch sizes, window-size sensitivity, KL divergence, cosine similarity, and hot-expert variation. |
| `03_System_Performance_Data.xlsx` | End-to-end inference performance, throughput, latency, expert-parallel configurations, expert update overhead, and comparisons with other MoE serving methods. |
| `Helix-MoE_Experimental_Data_Description.docx` | A description of the datasets, data fields, measurement units, and experimental settings. |

## Dataset Overview

### 1. Expert Activation and Load

This dataset contains expert activation counts and corresponding computation times, including activation distributions across 58 MoE layers and 256 experts. It also includes measurements related to expert redundancy, load distribution, and expert-parallel configurations.

### 2. Hardware Performance and Sensitivity

This dataset provides performance measurements for NVIDIA H20 and A100 GPUs, batch-size-dependent latency, and analyses of parameter sensitivity. Additional records include KL divergence across observation windows, cosine similarity over 512 steps, and changes in frequently activated experts.

### 3. Distributed Inference Performance

This dataset covers end-to-end system performance under different expert-parallel configurations and workloads. It includes throughput, inference latency, expert update overhead, and performance comparisons among Helix-MoE and baseline methods.

## Project

**Helix-MoE: Efficient Distributed MoE Serving via Expert Pool and Adaptive Load Balancing**

Project repository: https://github.com/PDS-Lab/Helix-MoE
