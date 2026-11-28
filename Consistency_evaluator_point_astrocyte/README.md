# Consistency Point Request Evaluator (Astrocyte)

A genomic sequence Evaluator that tests consistency of predictions between forward sequences and their reverse complements. This Evaluator requests point chromatin accessibility predictions for Astrocyte cell type (mus_musculus) and calculates Pearson correlation as a metric of Predictor reliability.

## Important Links

- Main GAME Repository: [de-Boer-Lab/Genomic-API-for-Model-Evaluation](https://github.com/de-Boer-Lab/Genomic-API-for-Model-Evaluation)
- GAME Documentation: [ReadTheDocs](https://genomic-api-for-model-evaluation-documentation.readthedocs.io)
- Pre-built Evaluator container image: [Hugging Face](https://huggingface.co/datasets/deBoerLab/Consistency_Point_Astro_GAME)
- List of all [GAME Modules](https://github.com/de-Boer-Lab/GAME_modules)

## Overview

This evaluator:
- Sends 900 100 kb sequences to Predictors and requests point accessibility predictions: 150 iPSC ATAC-seq peak sequences, their mono- and dinucleotide-shuffled versions, and the reverse complement of each
- Calculates a single Pearson correlation coefficient across all forward/reverse-complement prediction pairs
- Supports both JSON and MessagePack data formats

The input sequences are the same as for the point (K562) Evaluator; how they were generated is described in [`Consistency_evaluator_point/evaluator_data/README.md`](../Consistency_evaluator_point/evaluator_data/README.md).

To get started with running the pre-built container, download from Hugging Face (see [Important Links](#important-links) above).

### Running with Container

```bash
apptainer run --containall \
  -B /path/to/evaluator_data:/evaluator_data \
  -B /path/to/output:/predictions \
  consistency_point_astrocyte_evaluator.sif <predictor_ip> <predictor_port> /predictions
```

**Example:**
```bash
apptainer run --containall \
  -B ./evaluator_data:/evaluator_data \
  -B ./results:/predictions \
  consistency_point_astrocyte_evaluator.sif 192.168.1.100 8000 /predictions
```

`/evaluator_data` must contain `all_consistency_data.csv`; the third argument is the output path inside the container (the mount target above).

### Container Build

Building is optional: you only need to build if you don't already have `consistency_point_astrocyte_evaluator.sif` or if you have changed the code. Build from inside `Consistency_evaluator_point_astrocyte/`, since the `.def` copies the Python files with `./` paths (the build pulls `python:3.13-slim` and pip packages, so it needs internet access):

```bash
cd Consistency_evaluator_point_astrocyte
apptainer build consistency_point_astrocyte_evaluator.sif consistency_point_astrocyte_evaluator.def
```

`evaluator_data/` is not built into the image; bind it at runtime as shown above.

## Output Files

The evaluator generates two output files:

### 1. Raw Predictions JSON
`<EVALUATOR_NAME>_predictions_from_<PREDICTOR_NAME>.json`

`<EVALUATOR_NAME>` is `Consistency_Point_Astrocyte_<build timestamp>` inside the container (from the Apptainer build date) and `Consistency_Point_Astrocyte_dev` outside it.

Contains:
- Predictor name and metadata
- All prediction tasks and their parameters
- Raw predictions for each sequence

### 2. Evaluation Metrics CSV
`evaluation_summary_<EVALUATOR_NAME>.csv` (tab-separated; one row is appended per run)

Contains:
- Evaluator name and description
- Predictor name and timestamp
- Pearson correlation coefficient (r)
- Prediction task metadata

**Example output:**
```tsv
evaluator_name	description	predictor_name	time_stamp	metric	value	prediction_task(s)_data
Consistency_Point_Astrocyte_20261031-180618_EDT	Consistency point (Astrocyte)	MyPredictor	20261031-182735.845095	pearson_r	0.945	[{...}]
```

## API Specification

The evaluator communicates with predictor services via REST API:

### Format Negotiation
```
GET /formats
```
Returns supported request and response formats.

### Prediction Request
```
POST /predict
REQUEST_FORMAT = "application/json"
RESPONSE_FORMAT = "application/json"
```

**Request Body:**
```json
{
  "readout": "point",
  "prediction_tasks": [
    {
      "name": "consistency_Astrocyte",
      "type": "accessibility",
      "cell_type": "Astrocyte",
      "species": "mus_musculus"
    }
  ],
  "sequences": {
    "chr5:132913695-133013695": "CCTTCTAAAG...",
    "chr5:132913695-133013695_RC": "...CTTTAGAAGG",
    ...
  }
}
```

All 900 sequences (100,000 bp each) are sent in one request. Reverse-complement sequences share the forward sequence's ID plus an `_RC` suffix, and the Evaluator pairs predictions on these IDs.

## Evaluation Metric

**Pearson Correlation Coefficient (r)**

Each forward sequence's prediction is paired with its reverse complement's (matched by ID, forward ID + `_RC`), and a single Pearson r is calculated across all 450 pairs.

## Scoring and NaN policy

If either the forward or the RC predictions have zero variance, r is reported as 0.0.

The value is written as `NaN` if the task returned an error, any prediction is missing or non-numeric, any sequence is missing its forward or RC partner, or there are fewer than 2 pairs. If scoring itself raises an error, a `NaN` row is still written, with `predictor_name` set to `UnknownPredictor`.

No row is written at all if the Predictor does not return HTTP 200, or if a task (other than one that returned an error) has a different number of predictions from the number of sequences sent. The raw response is still saved.

## Directory Structure

```
Consistency_evaluator_point_astrocyte/
├── README.md                                # This file
├── config.py                                # Configuration settings
├── consistency_evaluator_RestAPI.py         # Main evaluator script
├── data_loader.py                           # Input data loading and validation
├── evaluator_content_handler.py             # API communication logic
├── evaluator_metrics_calculator.py          # Metrics computation
├── consistency_point_astrocyte_evaluator.def # Apptainer container definition
└── evaluator_data/                          # Input data (identical to Consistency_evaluator_point/evaluator_data/)
    ├── README.md                            # Points to the point Evaluator's data README
    ├── all_consistency_data.csv             # The 900 input sequences (required to run)
    ├── sequence_design.py                   # How the input sequences were generated
    ├── ENCFF121CAA.bed                      # Source iPSC ATAC-seq peaks
    ├── sequences.fasta                      # 150 extracted 100 kb sequences
    ├── mononucleotide_shuffled.fa           # Biasaway mononucleotide-shuffled sequences
    └── dinucleotide_shuffled.fa             # Biasaway dinucleotide-shuffled sequences
```


