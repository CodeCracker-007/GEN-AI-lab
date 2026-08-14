# Experiment 12: Deployment and Evaluation of a Generative AI Application Using Cloud-Based APIs and AI Frameworks

## Aim
To deploy a Generative AI text-generation application as a web service
using the Gradio framework, and to evaluate its output quality using
standard NLP evaluation metrics.

## Software Requirements
- Python 3.9 or above
- gradio, transformers, evaluate, rouge_score libraries
- OpenAI / Hugging Face Inference API (optional, for a cloud-hosted model)
- Jupyter Notebook / VS Code / Hugging Face Spaces for hosting

## How to Run
1. Install the required libraries:
   ```
   pip install gradio transformers evaluate rouge_score
   ```
2. Navigate to this experiment's folder:
   ```
   cd Experiment_12_Deployment_And_Evaluation
   ```
3. Run the program:
   ```
   python Deployment_And_Evaluation_Of_A_Generative_AI_Application_Using_Cloud_Based_APIs_And_AI_Frameworks.py
   ```
4. The program wraps a `facebook/bart-large-cnn` summarization pipeline in a
   Gradio `Interface`, launches it with `share=True` to obtain both a local
   and a public URL, and then computes ROUGE evaluation scores comparing a
   sample generated summary against a reference summary using the
   `evaluate` library.
5. The local/public app URLs and the ROUGE evaluation scores are printed to
   the console. Sample output is saved in `output.txt`, and a screenshot of
   a sample execution is provided in `output.png`.
