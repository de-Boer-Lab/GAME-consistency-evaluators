# GAME-consistency-evaluators

To evaluate whether models were internally consistent in their predictions, we created Consistency Evaluators. We randomly sampled 150 ATAC-seq peaks from an iPSC cell line (ENCFF121CAA) and extracted the 100 kb sequence centred on each peak. Each of the 150 sequences was mono- and dinucleotide-shuffled using Biasaway, and the reverse complement of every original and shuffled sequence was included, for a total of 900 sequences. The final sequences are in `evaluator_data/all_consistency_data.csv` inside each Evaluator folder (the file is identical in all three).

Using this same set of sequences we designed three Evaluators: two for the K562 cell type in *Homo sapiens* (point and track requests) and a third for the Astrocyte cell type in *Mus musculus* (point request). Users can build similar Evaluators for any cell type of interest using the code in the corresponding folders. For point requests, a single Pearson correlation (r) is calculated across all 450 forward/reverse-complement pairs, between each sequence's predicted value and its reverse complement's. For track requests, a Pearson r is calculated for each pair between the forward track and the reversed reverse-complement track, and the final metric is the mean of these 450 correlations.

## Important Links

- Main GAME Repository: [de-Boer-Lab/Genomic-API-for-Model-Evaluation](https://github.com/de-Boer-Lab/Genomic-API-for-Model-Evaluation)
- GAME Documentation: [ReadTheDocs](https://genomic-api-for-model-evaluation-documentation.readthedocs.io)
- Pre-built Evaluator container images: Hugging Face — [Point (K562, homo_sapiens)](https://huggingface.co/datasets/deBoerLab/Consistency_Point_K562_GAME), [Track (K562, homo_sapiens)](https://huggingface.co/datasets/deBoerLab/Consistency_Track__GAME), [Point (Astrocyte, mus_musculus)](https://huggingface.co/datasets/deBoerLab/Consistency_Point_Astro_GAME)
- List of all [GAME Modules](https://github.com/de-Boer-Lab/GAME_modules)

## Usage

Prebuilt containers can be downloaded from Hugging Face (see [Important Links](#important-links) above):

```bash
apptainer run --containall \
    -B /path/to/evaluator_data:/evaluator_data \
    -B /path/to/predictions:/predictions \
    <evaluator>.sif PREDICTOR_HOST PREDICTOR_PORT /predictions
```

where `<evaluator>.sif` is `consistency_point_evaluator.sif`, `consistency_point_astrocyte_evaluator.sif` or `consistency_track_evaluator.sif`. `/evaluator_data` must contain `all_consistency_data.csv`, and the third argument is the output path inside the container (the mount target above). See each Evaluator folder's README for details.

## Development
These codebases serve as templates for creating custom Evaluators that follow a similar structure. The modular design makes them easy to adapt for different evaluation tasks.
