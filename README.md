# Semantic Search Customer Support

This project implements a Retrieval-Augmented Generation (RAG) system designed to automate customer support. The system uses Google's GenAI SDK for embedding, retrieval, and conversational refinement, based on the provided data structure.


### Setup and Prerequisites

To run this project, you need Python (3.9+) and an active Google AI Studio API Key.

1.  **Install Dependencies:**
    Ensure your virtual environment is activated (`venv`) and install the required packages (as listed in your `requirements.txt`):
    ```bash
    pip install -r requirements.txt
    ```

2.  **API Key Configuration:**
    * Obtain your API Key from Google AI Studio.
    * Store the key in the **`.env`** file located in the root directory:
        ```
        GOOGLE_API_KEY="YOUR_API_KEY_HERE"
        ```

### 📁 Project Structure

The project follows a structured directory layout to maintain separation between code, data, and generated results:

| Directory/File | Purpose |
| :--- | :--- |
| **`Data/`** | Root folder for all raw files, processed data, and generated output. |
| ├── **`processed_data/`** | Stores processed input files (`knowledge_base.csv`) and the generated vector index (`knowledge_embeddings.json`). |
| ├── **`raw_data/`** | Stores the initial, untouched data source (`Customer_Support_Training_Dataset.csv`). |
| └── **`results/`** | **Output folder** storing the final structured chatbot logs (`sample_chatbot_responses.json`). |
| **`Notebooks/`** | Contains the workflow and analysis files. |
| ├── `Automated_Customer_Support.ipynb` | The primary notebook containing the RAG system logic. |
| ├── `eda.ipynb` | Notebook for Exploratory Data Analysis. |
| └── `etl_pipeline.ipynb` | Notebook detailing the Extraction, Transformation, and Loading (ETL) process. |
| `.env` | Stores environment variables. |
| `README.md` | This project documentation file. |

### Key Architecture: Advanced RAG Pipeline

The chatbot uses a two-stage RAG approach to maximize accuracy and maintain a conversational tone:

1.  **Vector Retrieval:**
    * The **`text-embedding-004`** model is used to create vector embeddings for the knowledge base documents and the incoming user query.
    * **Cosine Similarity** is employed to find the most relevant solution text from the knowledge base.

2.  **RAG Decision and Generation (Gemini 1.5 Flash):**
    * **High Confidence (Score $\ge 0.66$):** The retrieved solution is passed to Gemini 1.5 Flash for **Refinement**. The LLM is instructed to rephrase the raw solution text into a professional, conversational response.
    * **Low Confidence (Score $< 0.66$):** The model defaults to **Fallback Generation**, where Gemini 1.5 Flash generates a polite, generalized response acknowledging the query but indicating a lack of a direct pre-defined answer.

### How to Run the Chatbot

1.  Ensure you have completed your ETL process and the `knowledge_base.csv` file is in `Data/processed_data/`.
2.  Open the **`Notebooks/Automated_Customer_Support.ipynb`** file.
3.  Run all cells sequentially.

You can use a different dataset but you'd have to ensure that is has the following columns: document_id, document_text, metadata. You can check **`Notebooks/etl_pipeline.ipynb`** to see how I transformed my dataset. 

### **Note** :
The embedding process will take a while if your dataset is large