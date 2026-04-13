#### Components
The system consists of five core components that separate data processing, storage, and the inference
pipeline:
* main.py
   * The application's entry point and core component, which is responsible for the user interface and the RAG pipeline. This component utilises LangChain to handle interactions between Ollama, ChromaDB, and Hugging Face Sentence Transformer. The component has two functions: one that extracts relevant metadata filters and another that constructs the prompt by adding search results to the system prompt.
* parse_data.py
   * This component reads the datasets, cleans the data, and writes descriptive natural language text files. The component has a function for different types of analytics:
      * trend_analysis.txt: Consists of monthly and annual performance metrics
      * row_descriptions.txt: Natural language descriptions of each transaction
      * region_analysis.txt: Sales performance by different regions and states
      * category_analysis.txt: Sales performance by different categories
* chunk_docs.py
   * I implemented a chunking function myself instead of using standard library chunking functions to make the retrieval more accurate. The function iterates through the generated text files, grouping rows by metadata and a 1000-character chunk size limit. The function tracks the current chunks' metadata and character size. If the new row exceeds the character limit or the metadata differs from the chunk's metadata, the function starts a new chunk.
* vector_embeddings.py
   * Uses Sentence Transformers all-MiniLM-L6-v2 model to embed the chunks.
* db.py
   * Creates and manages the ChromaDB Persistent Client that allows the database to be stored locally on the user's machine. Handles collection management and database deletion.
* create_database.py
   * This component acts like an orchestrator that manages the database setup process. When triggered by the user, it calls the parser, chunker, embedder, and database manager.

#### Architecture
```mermaid
graph TD
    %% initialise 
    subgraph Architecture
        A[create_database.py] --> |initialise app| B[parse_data.py]
        B -->|read file| SC[superstore.csv]
        B -->|generate files| TF[txt files]
        A <--> |chunk data| CD[chunk_docs.py]
        CD --> |read txt files| TF
        A <--> |embed chunks| VE[vector_embeddings.py]
        VE <--> |all-MiniLM-L6-v2| ST
        A --> |add chunks to db| DB[db.py]
        DB --> |chroma client| CDB
        C[user query] --> M[main.py]
        M <--> OL
        M --> | RAG framework with Langchain| O[output]
        M --> |initialise db| A


    end
    %% External Connections
    CDB[(ChromaDB)]
    ST[(Sentence Transformer)]
    OL[(Ollama phi3)]

```

#### Technologies
* Backend: python, pandas, poetry (for dependency management)
* Vector database: Chromadb
* LLM: Ollama Phi-3 Mini
* Embeddings: sentence-transformers (all-MiniLM-L6-v2) 
* RAG framework: LangChain
* Dataset: [Superstore dataset](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final)

#### Chunking approach

I implemented a custom chunking function that splits documents based on metadata and chunk size, with
the chunk size set to 2000 characters. I tested chunk sizes of 500, 1000, and 2000 characters and found that
the application runs slightly faster with 2000-character chunks compared to 1000-character chunks. Using
500-character chunks resulted in excessively large batch sizes when adding data to ChromaDB, so I opted for
bigger chunk sizes. The main difference between 1000 and 2000-character chunks is performance, as both
produced equally accurate results with the sample queries.


The chunking function tracks the current chunk's character count and associated metadata. For each row or
sentence in the document, the function checks whether the row's metadata matches the current chunk and
whether adding the row would exceed the chunk size limit. If the metadata differs or the size limit is
exceeded, the function starts a new chunk. The function returns a list of chunks along with a list of
corresponding metadata.

#### Challanges/limitations & future improvements
One of the biggest challenges was determining how to effectively convert the dataset into natural language
descriptions that the LLM could understand. To improve retrieval accuracy, I implemented a chunking
function that respects metadata boundaries and the chunk size. This makes the retrieval more accurate if the
user query contains specific metadata tags. Future improvement could include creating more natural
language descriptions like comparative analysis (category vs. caterogy) or city analysis. Another future
improvement could be adding more metadata tags for better accuracy.


One limitation of the application is latency. The Ollama Phi-3 Mini sometimes takes several minutes to
generate a response. For better latency, I changed the retrieval parameter to k=3 instead of k=5. The goal was
to keep the context window small and reduce the computational load on the hardware by reducing only the
three most relevant chunks. Future improvements could include adjusting and experimenting with the
retrieval parameter and experimenting with prompt engineering.
