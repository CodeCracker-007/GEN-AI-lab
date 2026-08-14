# Experiment 8: Image Generation Application Using Diffusion Models

## Aim
To implement an image generation application using a pre-trained Diffusion
Model (Stable Diffusion) that synthesises images from text prompts.

## Software Requirements
- Python 3.9 or above
- diffusers, transformers, torch, accelerate libraries
- Pre-trained model: runwayml/stable-diffusion-v1-5
- GPU-enabled environment (Google Colab with GPU runtime recommended)

## How to Run
1. Install the required libraries:
   ```
   pip install diffusers transformers torch accelerate
   ```
2. Navigate to this experiment's folder:
   ```
   cd Experiment_8_Image_Generation_Diffusion_Models
   ```
3. Run the program (requires a CUDA-enabled GPU, e.g. Google Colab with GPU
   runtime):
   ```
   python Image_Generation_Application_Using_Diffusion_Models.py
   ```
4. The program loads the `runwayml/stable-diffusion-v1-5` pipeline onto the
   GPU, generates an image for the prompt *"A futuristic city skyline at
   sunset, digital art, highly detailed"* using 30 inference steps and a
   guidance scale of 7.5, and saves the result as `generated_city.png`.
5. A confirmation message is printed to the console once the image has been
   saved. Sample output is saved in `output.txt`, and a screenshot of a
   sample execution is provided in `output.png`.
