# Beyond-The-Label
Multimodal Generative AI for Cosmetic Ingredient Extraction and Analysis

## Overview
The goal of this multimodal application is to help users better understand the ingredients of cosmetic products directly from images of their labels. The application combines a vision-language model (VLM), a large language model (LLM) and an external ingredient database to extract ingredient lists, retrieve available information and generate explanations in simple language.

## System Architecture

![System Architecture](figures/system_architecture.jpeg)

This illustration shows the implemented application, the separate ingredient rating prediction experiment and the planned future improvements.

## Repository Structure
```
Beyond-The-Label/
|-- data/
|     |-- ingredients.csv
|     |-- qwen_evaluation_samples.csv
|-- figures/
|     |-- system_architecture.jpeg
|-- notebooks/
|     |-- Scoring_wLoRA.ipynb
|     |-- cosmetic_label_analysis.ipynb
|-- report/
      |-- beyond_the_label.pdf
|-- results/
|     |-- qwen_quality_50_images.csv
|     |-- qwen_results_50_images.csv
|     |-- qwen_timing_50_images.csv
|     |-- results_normal
|     |-- results_sft
|-- user_images/
|     |-- IMG_5215.jpeg
|     |-- IMG_5215.png
|-- .gitignore
|-- LICENSE
|-- README.md
|-- requirements.txt
```

## Datasets and Models

### Datasets

- [Open Beauty Facts](https://huggingface.co/datasets/openfoodfacts/product-database) - cosmetic label images and reference ingredient transcriptions.
- [The Beauty API](https://huggingface.co/datasets/thebeautyapi/beautyproducts) - ingredient names, functions, irritancy and comedogenicity ratings.

### Models

**Product Explanation:**

- Qwen3-VL-2B-Instruct
- Gemma-2-2B-IT

**Ingredient Rating Prediction:**

- Gemma-2-2B-IT
- Qwen2.5-1.5B-Instruct
- Granite-3.2-2B-Instruct
- Ministral-3-3B-Instruct-2512

## Getting Started

The notebooks can be opened and executed in Google Colab. A GPU runtime is recommended.

#### Product Explanation:

1. Open [cosmetic_label_analysis.ipynb](notebooks/cosmetic_label_analysis.ipynb) in Google Colab.
2. Select a GPU runtime.
3. Add your Hugging Face token to Colab Secrets as `HUGGINGFACE_API_KEY`.
4. In Cell 5, set `use_uploaded_photo` to `True` to upload your own cosmetic label image, or leave it set to `False` to use the predefined product examples.

Note:
- The four code cells in the optional Qwen Inference-Time Optimization section can be skipped if you want only to test the application.
- Running these four cells takes approximately 3.5 hours on an NVIDIA T4 GPU.

#### Score Ratings:

1. Open [Scoring_wLoRA.ipynb](notebooks/Scoring_wLoRA.ipynb), uncomment the line of the language model you want to try out. You can also add a new model, but it might require some additional changes or a Hugging Face token.
2. In cell 5, you can either work with filtered or unfiltered data by uncommenting/commenting the respective lines.
3. Once you selected your model and data, you can simply run the full notebook.

### Project Report

The methodology, system architecture, experimental results and future work are described in our [project report](report/beyond_the_label.pdf).
