# Helix-MoE Experimental Data

This directory provides numerical datasets supporting the experimental evaluation of:

**Helix-MoE: Efficient Distributed MoE Serving via Expert Pool and Adaptive Load Balancing**

The spreadsheets are a **chart-free, curated transcription** of numerical values from figure-generation scripts and source Excel workbooks. Some values are precomputed or derived; they should **not** all be described as unprocessed measurement logs. No figures or plotting scripts are included.

> **Upload status:** The four dataset/document files listed below still need to be uploaded into this directory. Do not cite these links as publicly available until the files appear here.

## Files

| File | Description |
| --- | --- |
| [01_Expert_Activation_and_Load.xlsx](01_Expert_Activation_and_Load.xlsx) | Expert activation and computation-time measurements, per-layer activation counts, redundancy and load balancing data. |
| [02_Hardware_and_Sensitivity.xlsx](02_Hardware_and_Sensitivity.xlsx) | H20/A100 timings, batch latency, window-size/KL sensitivity, cosine similarity, hot-expert observations. |
| [03_System_Performance_Data.xlsx](03_System_Performance_Data.xlsx) | End-to-end performance comparisons, original workbook layout and cell-level provenance inventory. |
| [Helix-MoE_Experimental_Data_Description.docx](Helix-MoE_Experimental_Data_Description.docx) | Data provenance, field definitions, unit notes, duplicate checks and limitations. |

Each workbook contains a `DATA_INDEX` worksheet identifying its datasets, sources and units where these were specified. Consult this index before interpreting or reusing data.

## Dataset overview

### Expert activation and load

- 256 expert activation-count and compute-time pairs;
- a 58-layer by 256-expert activation-count matrix;
- redundancy rates, derived reductions and delay counts;
- EP288 and EP144 arrays for EPLB and PF-MoE comparisons.

### Hardware and sensitivity

- 1,024 GPU timing source values each for H20 and A100;
- batch-dependent tail latency, window-size/KL analysis;
- 512-step cosine-similarity series and hot-expert observations.

### System performance

- Organized performance benchmark records with source-cell locations;
- original source workbook layout and cell inventory;
- duplicate expert measurements retained for traceability only.

## Provenance and limitations

The spreadsheets were assembled from two source Excel workbooks and eight Python figure-generation scripts supplied by the authors. Missing experimental values were not inferred or fabricated.

The 256 expert measurement pairs represented in the system-performance workbook duplicate the expert measurement sheet in the activation workbook; they should not be counted as independent observations. Some sheets contain precomputed statistics or derived results rather than original runtime measurements. Certain metrics lack complete descriptions of units, trial protocols, checkpoints, seeds or measurement windows. Consult the manuscript and data description before quantitative reuse.

## Usage

1. Download the Excel workbook relevant to your experiment.
2. Review its `DATA_INDEX` tab and any provenance or derivation notes.
3. Consult the Word data-description document for limitations.
4. Preserve source labels, zero-based indices, recorded units and the distinction between measured and derived quantities.

## Source code

Project repository: https://github.com/PDS-Lab/Helix-MoE

This data directory contains spreadsheets and documentation only. Check the repository separately for the availability of executable Helix-MoE implementation source code.

## Data availability statement (after upload)

After the listed files have been uploaded and verified publicly, the following statement can be used in the manuscript and journal submission system:

> The numerical datasets supporting the experimental evaluation of this study are available at https://github.com/PDS-Lab/Helix-MoE/tree/main/experimental-data.

A separate claim about source-code availability should be made only after the implementation code itself is publicly accessible.

## Citation

Please cite *Helix-MoE: Efficient Distributed MoE Serving via Expert Pool and Adaptive Load Balancing* when using these data. Full bibliographic details can be added after publication.
