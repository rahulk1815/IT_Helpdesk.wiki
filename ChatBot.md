## Steps to create chatbot using Groq API

### Libraries to be installed

1. langchain
2. pypdf
3. python-dotenv
4. ipykernel
5. pymupdf
6. langchain-text-splitters
7. chromadb
8. langchain_huggingface
9. faiss-cpu
10. langchain_chroma
11. langchain_groq
12. langchain_core


***
## Steps

* Load the data (use method based on type of data)
* Split the text using RecursiveCharacterTextSplitter
* Embed using OllamaEmbeddings/OpenAiEmbeddings
* Store the data using ChromaDB
* Create Retriever (act as a interface between data and prompt)
* Define Prompt ( System & human)
* Create Chains > 
       * question_answer_chain=create_stuff_documents_chain(llm,prompt)
       * rag_chain=create_retrieval_chain(retriever,question_answer_chain)
* finally Invoke the prompt using rag_chain.invoke()

      

