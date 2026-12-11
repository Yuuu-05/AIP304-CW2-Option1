# AIP304 Coursework 2 · Option 1

Classify one RGB photograph into one of 43 host–disease classes across nine plant hosts. The notebook trains and evaluates PyTorch CNNs using the official [PlantSeg v7](https://doi.org/10.5281/zenodo.17719108) partitions.

## Final team files

- [Submission notebook with saved outputs](Submission/AIP304_CW2_Option1_Generalisation.ipynb)
- [Five-page report](Submission/AIP304_CW2_Option1_Report.pdf) and [editable Overleaf project](Submission/AIP304_CW2_Option1_Overleaf.zip)
- [Demo checkpoint](https://github.com/Yuuu-05/AIP304-CW2-Option1/releases/download/v1.0/option1_final.pt) and [full experimental evidence](https://github.com/Yuuu-05/AIP304-CW2-Option1/releases/download/v1.0/option1_evidence.zip) from the run used in the report

For the video, open a copy of the submission notebook, place the downloaded checkpoint beside it, set `MODE = "demo"` and run all cells. The saved submission notebook uses full mode. Both team members can use the same checkpoint and examples. For a full reproduction of the report figures, run the submission notebook in a fresh GPU session.

## Original training run in Google Colab

1. Download the [clean notebook](Send/AIP304_CW2_Option1_Generalisation.ipynb) using **Download raw file**. In Colab, choose **File → Upload notebook**.
2. Select a GPU runtime. Keep `MODE = "full"` and `BUDGET = "extended"`. Choose **Runtime → Run all**.
3. Allow roughly 2–4 hours on a T4 and 20 GB of free space. The notebook downloads and verifies the public dataset and ImageNet weights. No other project files are needed.
4. After **Verification passed**, save the executed notebook with its outputs and download `option1_evidence.zip`. Keep the notebook, figures and checkpoint from the same run together.

Temporary Colab storage can disappear. For recovery across sessions, set `RECOVERY_DIR` to a persistent folder before training. The opening cell explains how to resume completed fits.

## Inspect the saved run

- [Executed notebook](Evidence/Executed.ipynb) with all outputs
- [Figures](Evidence/option1_results/figures), [metrics by class](Evidence/option1_results/per_class.csv) and [controlled comparisons](Evidence/option1_results/main_effects.csv)
- [Validation ranking](Evidence/option1_results/validation_candidates.csv), [frozen decision](Evidence/option1_results/frozen.json) and [test results](Evidence/option1_results/deployment_comparison.csv)
- [Reproduction checks](Evidence/reproduction_checks.json) and [offline inference check](Evidence/offline_demo.json)
- [Model and complete results archive](https://github.com/Yuuu-05/AIP304-CW2-Option1/releases/tag/v1.0)

The saved run started in an empty local project directory on an RTX 4060 Laptop GPU. It completed 24 fits across three seeds, with 322 epochs in total. The notebook selected a ConvNeXt-Tiny with 30% classifier dropout at epoch 11 using validation macro-F1. It averages logits from four views of the same photograph. Hardware and package versions can affect close rankings. Retain the selection made before test evaluation in each run.

| Partition | Images | Macro-F1 | Top-1 accuracy | Balanced accuracy |
| --- | ---: | ---: | ---: | ---: |
| Training | 2,895 | 98.96% | 99.03% | 98.91% |
| Validation | 447 | 82.42% | 84.12% | 82.69% |
| Test | 806 | 80.85% | 83.87% | 80.46% |

The training and validation scores use the same inference views. The 16.54 percentage point gap indicates residual overfitting. On the 694 test photographs without a detected source or near-duplicate link to development images, macro-F1 was 79.69%. The classifier always returns a known class.

## Run the short demo

Download [option1_final.pt](https://github.com/Yuuu-05/AIP304-CW2-Option1/releases/download/v1.0/option1_final.pt) while signed in. Place the file in the notebook working directory, set `MODE = "demo"` and run all cells. The demo works on CPU with the notebook dependencies installed. Use a bundled example or set `IMAGE_PATH` to a photograph.

The [release notes](RELEASE.md) list the SHA-256 checksums. The [image manifest](Evidence/option1_results/manifest.csv) records original sources, licences, split assignments and exclusions. Respect the individual image licences when sharing figures.
