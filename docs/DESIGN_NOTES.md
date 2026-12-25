# Cognivault: design notes

Why the project is built this way. Start with the [README](../README.md) for an overview.

## RAG vs Fine-Tuning

| RAG | Fine-Tuning |
|-----|-------------|
| Retrieves external knowledge | Changes model behavior |
| Good for frequently changing documents | Useful for behavior/style/task adaptation |
| Knowledge remains outside model | Knowledge may be encoded during training |
| Requires retrieval pipeline | Requires training/fine-tuning pipeline |

## In short

"I built Cognivault as a document question-answering platform using a React frontend, Node.js application backend, and Python/FastAPI AI service. Documents are processed into fixed-size chunks, converted into embeddings, and stored in PostgreSQL using pgvector for vector retrieval. When a user asks a question, an LLM-based router decides whether to search the knowledge base. If RAG is selected, the system retrieves the top 3 relevant document contexts via cosine similarity and provides them to Gemini to generate a grounded response. I separated the application and AI services so that the general backend logic and security guardrails remain independent from the Python-based GenAI pipeline."

## Questions and answers

1. **Why RAG instead of fine-tuning?**
   RAG keeps the knowledge external, meaning documents can be updated or deleted from the database instantly without retraining the model. It also reduces hallucinations by explicitly injecting context into the prompt.
2. **Why use embeddings?**
   Embeddings convert text into numerical vectors that capture semantic meaning. This allows the system to find conceptually relevant information even if the exact keywords don't match.
3. **Why pgvector?**
   It allows vector similarity search to be performed directly within PostgreSQL, preventing the need to deploy and manage a separate dedicated vector database for early-stage development.
4. **Why Node + Python?**
   Node.js handles asynchronous I/O and web traffic efficiently, acting as a gateway and security layer. Python provides direct access to native GenAI libraries, `PyPDF2`, and data science tooling.
5. **How does chunking work?**
   Documents are split into 500-character segments with a 50-character overlap. The overlap ensures context isn't lost if a sentence is split across two chunks.
6. **What does top-k mean?**
   Top-k refers to the number of closest vector matches retrieved from the database during a similarity search (in this implementation, k=3).
7. **How is prompt injection handled?**
   The Node.js gateway inspects the incoming request array for known malicious patterns before forwarding it to the AI service, providing an initial layer of defense.
8. **What happens if the AI service fails?**
   The Node.js backend catches the timeout or 500 error and returns a graceful error message to the frontend without crashing the application layer.
