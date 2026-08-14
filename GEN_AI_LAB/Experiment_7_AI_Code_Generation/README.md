# Experiment 7: AI-Powered Code Generation and Debugging Assistant

## Aim
To build an AI-powered coding assistant that can generate Python function
implementations from natural-language/code comments and suggest fixes for
buggy code, using a pre-trained code-generation language model (CodeGen).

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
   cd Experiment_7_AI_Code_Generation
   ```
3. Run the program:
   ```
   python AI_Powered_Code_Generation_And_Debugging_Assistant.py
   ```
4. The program loads the `Salesforce/codegen-350M-mono` tokenizer and model,
   then uses greedy decoding to (a) complete a function definition for
   checking whether a number is prime, and (b) suggest a corrected version
   of a buggy factorial function.
5. Both the generated function and the debug suggestion are printed to the
   console. Sample output is saved in `output.txt`, and a screenshot of a
   sample execution is provided in `output.png`.
