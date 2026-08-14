# Experiment 5: Sentiment Analysis and Document Classification Using Foundation Models

## Aim
To perform sentiment analysis on product reviews and zero-shot document
classification on a news snippet using pre-trained foundation models,
without any task-specific fine-tuning.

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
   cd Experiment_5_Sentiment_Analysis
   ```
3. Run the program:
   ```
   python Sentiment_Analysis_And_Document_Classification_Using_Foundation_Models.py
   ```
4. The program first classifies the sentiment (POSITIVE/NEGATIVE) of two
   sample product reviews using the default sentiment-analysis pipeline, and
   then performs zero-shot classification of a news document into one of
   four candidate categories (Politics, Economy, Sports, Technology) using
   `facebook/bart-large-mnli`.
5. The sentiment labels, confidence scores, and classification scores for
   each candidate label are printed to the console. Sample output is saved
   in `output.txt`, and a screenshot of a sample execution is provided in
   `output.png`.
