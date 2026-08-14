# Experiment 4: Text Summarization and Question Answering System Using Large Language Models

## Aim
To build a system that performs abstractive text summarization and
extractive question answering on a given passage of text using pre-trained
large language models (BART and DistilBERT).

## Software Requirements
- Python 3.8 or above
- transformers
- torch
- (Internet connection is required the first time the models are downloaded
  from the Hugging Face Hub; subsequent runs use the local cache.)

## How to Run
1. Install the required libraries:
   ```
   pip install transformers torch
   ```
2. Navigate to this experiment's folder:
   ```
   cd Experiment_4_Text_Summarization_And_Question_Answering
   ```
3. Run the program:
   ```
   python Text_Summarization_And_Question_Answering_System_Using_Large_Language_Models.py
   ```
4. The program first summarizes a sample article about Generative AI using
   the `facebook/bart-large-cnn` summarization pipeline, and then answers a
   question about the same article using the
   `distilbert-base-cased-distilled-squad` question-answering pipeline.
5. The summary, the question, the extracted answer, and its confidence score
   are printed to the console. Sample output is saved in `output.txt`, and a
   screenshot of a sample execution is provided in `output.png`.
