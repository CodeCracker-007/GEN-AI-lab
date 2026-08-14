# Experiment 11: AI-Based Content Generation System for Text, Image and Multimedia Applications

## Aim
To develop an integrated AI-based content generation system that produces
text, image and audio content from a single high-level user input.

## Software Requirements
- Python 3.9 or above
- transformers, diffusers, gTTS (or a TTS model) libraries
- Pre-trained models: gpt2 / flan-t5 (text), stable-diffusion-v1-5 (image),
  gTTS (audio)
- Jupyter Notebook / VS Code, GPU recommended for image generation

## How to Run
1. Install the required libraries:
   ```
   pip install transformers diffusers torch accelerate gTTS
   ```
2. Navigate to this experiment's folder:
   ```
   cd Experiment_11_AI_Content_Generation_System
   ```
3. Run the program (a GPU is required for the image-generation stage):
   ```
   python AI_Based_Content_Generation_System_For_Text_Image_And_Multimedia_Applications.py
   ```
4. The program takes the topic *"The benefits of renewable energy"*,
   generates a short paragraph about it using `google/flan-t5-base`, derives
   an image prompt from the topic and generates a matching illustration
   using Stable Diffusion (saved as `content_image.png`), and finally
   converts the generated text into narrated speech using gTTS (saved as
   `content_audio.mp3`).
5. Status messages for each generation stage are printed to the console.
   Sample output is saved in `output.txt`, and a screenshot of a sample
   execution is provided in `output.png`.
