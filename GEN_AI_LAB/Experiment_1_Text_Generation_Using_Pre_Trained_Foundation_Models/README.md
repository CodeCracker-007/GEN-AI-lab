# Experiment 1: Text Generation Using Pre-Trained Foundation Models

## Aim
To generate coherent natural language text from a given input prompt using a
pre-trained foundation model (GPT-2), and to study the effect of sampling
parameters such as temperature, top-k, and top-p on the diversity of the
generated output.

## Software Requirements
- Python 3.8 or above
- transformers
- torch
- (Internet connection is required the first time the model is downloaded
  from the Hugging Face Hub; subsequent runs use the local cache.)

## How to Run
1. Install the required libraries:
   ```
   pip install transformers torch
   ```
2. Navigate to this experiment's folder:
   ```
   cd Experiment_1_Text_Generation_Using_Pre_Trained_Foundation_Models
   ```
3. Run the program:
   ```
   python Text_Generation_Using_Pre_Trained_Foundation_Models.py
   ```
4. The program loads the GPT-2 text-generation pipeline, sets a fixed random
   seed for reproducibility, and generates two continuations of the prompt
   *"Artificial Intelligence will transform the future of"*.
5. The generated text sequences are printed to the console. Sample output is
   saved in `output.txt`, and a screenshot of a sample execution is provided
   in `output.png`.
