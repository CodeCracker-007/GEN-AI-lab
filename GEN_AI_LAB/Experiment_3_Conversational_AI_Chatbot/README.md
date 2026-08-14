# Experiment 3: Conversational AI Chatbot Using Transformer-Based Language Models

## Aim
To build an interactive, multi-turn conversational chatbot using a
pre-trained transformer-based dialogue model (DialoGPT), which maintains
conversational context across multiple user turns.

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
   cd Experiment_3_Conversational_AI_Chatbot
   ```
3. Run the program:
   ```
   python Conversational_AI_Chatbot_Using_Transformer_Based_Language_Models.py
   ```
4. The program loads the DialoGPT-medium tokenizer and model, then starts an
   interactive loop where the user can type messages at the `>> User:`
   prompt. Each response is generated using the accumulated chat history so
   the bot maintains context across turns.
5. Type `quit` at any time to end the conversation. Sample output is saved
   in `output.txt`, and a screenshot of a sample execution is provided in
   `output.png`.
