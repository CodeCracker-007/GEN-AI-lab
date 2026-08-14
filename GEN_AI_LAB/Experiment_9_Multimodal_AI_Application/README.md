# Experiment 9: Multimodal AI Application Integrating Text and Image Inputs

## Aim
To develop a multimodal AI application that processes both text and image
inputs using a pre-trained vision-language model (BLIP) to perform image
captioning and visual question answering.

## Software Requirements
- Python 3.9 or above
- Hugging Face transformers, Pillow libraries
- Pre-trained models: Salesforce/blip-image-captioning-base,
  Salesforce/blip-vqa-base
- Jupyter Notebook / VS Code

## How to Run
1. Install the required libraries:
   ```
   pip install transformers pillow requests
   ```
2. Navigate to this experiment's folder:
   ```
   cd Experiment_9_Multimodal_AI_Application
   ```
3. Run the program (requires an internet connection to fetch the sample
   image and the pre-trained models):
   ```
   python Multimodal_AI_Application_Integrating_Text_And_Image_Inputs.py
   ```
4. The program downloads a sample image, generates a caption for it using
   the BLIP image-captioning model, and then answers the question *"What
   animal is in the picture?"* using the BLIP-VQA model.
5. The generated caption, the question, and the predicted answer are printed
   to the console. Sample output is saved in `output.txt`, and a screenshot
   of a sample execution is provided in `output.png`.
