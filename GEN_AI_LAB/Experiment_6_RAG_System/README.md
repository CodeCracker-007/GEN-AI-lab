# Experiment 6: Retrieval-Augmented Generation (RAG) System Using Vector Databases

## Aim
To build a simple Retrieval-Augmented Generation (RAG) pipeline that
embeds a small knowledge base into a vector database (FAISS), retrieves the
most relevant document chunks for a given query, and uses a text-generation
model to produce a grounded answer from the retrieved context.

## Software Requirements
- Python 3.8 or above
- sentence-transformers
- faiss-cpu
- numpy
- transformers
- torch
- (Internet connection is required the first time the models are downloaded
  from the Hugging Face Hub; subsequent runs use the local cache.)

## How to Run
1. Install the required libraries:
   ```
   pip install sentence-transformers faiss-cpu numpy transformers torch
   ```
2. Navigate to this experiment's folder:
   ```
   cd Experiment_6_RAG_System
   ```
3. Run the program:
   ```
   python Retrieval_Augmented_Generation_RAG_System_Using_Vector_Databases.py
   ```
4. The program encodes a small set of documents into embeddings using
   `all-MiniLM-L6-v2`, indexes them with a FAISS `IndexFlatL2`, retrieves the
   top-2 most relevant chunks for the query *"What is RAG in AI?"*, and
   passes the retrieved context along with the query to the
   `google/flan-t5-base` text2text-generation model to produce a final
   answer.
5. The retrieved context chunks and the generated answer are printed to the
   console. Sample output is saved in `output.txt`, and a screenshot of a
   sample execution is provided in `output.png`.
