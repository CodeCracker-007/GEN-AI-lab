# Experiment 10: Fine-Tuning a Pre-Trained Language Model for a Domain-Specific Application

## Aim
To fine-tune a pre-trained language model (DistilBERT) on a domain-specific
labelled dataset for a text-classification task.

## Software Requirements
- Python 3.9 or above
- transformers, datasets, torch, scikit-learn libraries
- Pre-trained model: distilbert-base-uncased
- GPU-enabled environment recommended (Google Colab)

## How to Run
1. Install the required libraries:
   ```
   pip install transformers datasets torch scikit-learn
   ```
2. Navigate to this experiment's folder:
   ```
   cd Experiment_10_Fine_Tuning_Language_Model
   ```
3. Run the program (a GPU is recommended for reasonable training time):
   ```
   python Fine_Tuning_A_Pre_Trained_Language_Model_For_A_Domain_Specific_Application.py
   ```
4. The program loads a 2,000-sample subset of the IMDB movie-review
   dataset, tokenizes it with the `distilbert-base-uncased` tokenizer, and
   fine-tunes `distilbert-base-uncased` (with a binary classification head)
   for 2 epochs using the Hugging Face `Trainer` API.
5. Per-epoch training loss/accuracy and the final evaluation metrics are
   printed to the console, and the fine-tuned model is saved to
   `./fine_tuned_distilbert_imdb`. Sample output is saved in `output.txt`,
   and a screenshot of a sample execution is provided in `output.png`.
