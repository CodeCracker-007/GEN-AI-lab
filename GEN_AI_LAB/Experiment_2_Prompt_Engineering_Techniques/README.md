# Experiment 2: Prompt Engineering Techniques for Content Generation, Reasoning, and Task Automation

## Aim
To explore and compare different prompt engineering techniques — Zero-shot
prompting, Few-shot prompting, and Chain-of-Thought (CoT) prompting — for
content generation, sentiment classification, and multi-step reasoning tasks
using a pre-trained language model (GPT-2).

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
   cd Experiment_2_Prompt_Engineering_Techniques
   ```
3. Run the program:
   ```
   python Prompt_Engineering_Techniques_For_Content_Generation_Reasoning_And_Task_Automation.py
   ```
4. The program defines three prompt styles (Zero-shot, Few-shot, and
   Chain-of-Thought) and passes each of them to the GPT-2 text-generation
   pipeline with greedy decoding (`do_sample=False`).
5. The generated completion for each prompting technique is printed to the
   console. Sample output is saved in `output.txt`, and a screenshot of a
   sample execution is provided in `output.png`.
