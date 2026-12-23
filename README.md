# Local Agentic RAG

Six notebooks that show you how to build your own RAG agent as a graph, and how to measure it. Everything runs on your machine, with no API key.

I like the graph approach because you decide each step of the agent, instead of depending on the hidden details of a wrapper. You could do it with no framework at all, but some pieces would take a long time to rebuild.

I ran the whole project on a MacBook Air M2, with these models in [Ollama](https://ollama.com):

- **Llama 3.1** writes the answers. Its JSON mode made the routing and grading steps much easier.
- **Mistral Instruct (7B)** writes the questions and answers for the evaluation set.
- **nomic-embed-text** makes the embeddings.

The agent answers questions about the *Age of Empires II* manual.

> [!NOTE]
> This is from August 2024. The libraries have changed a lot since then, so read it to learn the ideas, and expect to adjust the imports if you run it today.

## The notebooks

Open them in order. They are in [`notebooks/`](notebooks/).

### 1. Build the databases

[1-database_construction.ipynb](notebooks/1-database_construction.ipynb)

You split the manual into chunks of 450 characters, with 50 of overlap, and index them in four ways: BM25, TF-IDF, Chroma and FAISS. BM25 can't be saved to disk with LangChain, so the next notebooks use the other three.

### 2. Ask simple questions

[2-simple_querying.ipynb](notebooks/2-simple_querying.ipynb)

You try each database as it comes, to get a first feeling for how it does. Each chunk keeps its page number, so you can look the answer up in the manual.

### 3. Create the evaluation set

[3-evaluation_dataset_creation.ipynb](notebooks/3-evaluation_dataset_creation.ipynb)

Mistral writes a question and an answer for 30 random chunks. I removed 5 by hand because they were poor, partly due to how the PDF was read, so 25 are left. Have a look at the prompt if you want to see how the questions are made.

### 4. Answer the evaluation set

[4-evaluation.ipynb](notebooks/4-evaluation.ipynb)

The simple agents from notebook 2 answer the 25 questions, all with the same model.

### 5. Build the agent

[5-agentic_rag.ipynb](notebooks/5-agentic_rag.ipynb)

Here you build the full agent with [LangGraph](https://www.langchain.com/langgraph). This is the design I had in mind. The safety check, HyDE and the loop that corrects an answer are not built:

![Design of the agent](image-1.png)

This is what the notebook does:

1. **Route:** small talk goes straight to a chat answer, because not every message needs a search.
2. **Rewrite:** a follow-up question becomes one that makes sense alone.
3. **Retrieve:** FAISS and TF-IDF search together.
4. **Grade the chunks:** the ones that don't help with the question are dropped.
5. **Answer and check:** the agent checks that the answer is supported by the text and that it answers the question. If not, it falls back to a chat answer.

<img src="rag-graph.jpeg" alt="The same agent as a LangGraph graph" width="300">

The chat history is a simple list outside the graph. The agent keeps no state, so in a real app you would save the history in a database.

One run took about 20 seconds on my laptop. That's fine for personal use. For a product with users I would pick a faster model in the cloud.

### 6. Measure it

[6-metrics.ipynb](notebooks/6-metrics.ipynb)

I used [RAGAS](https://github.com/explodinggradients/ragas). It was almost impossible to run all its metrics with a local model, so the comparison uses only one, **answer similarity**:

| Method | Answer similarity |
| --- | --- |
| FAISS | 0.92 |
| Chroma | 0.91 |
| Agent | 0.90 |
| TF-IDF | 0.90 |

So the agent didn't win here. The questions ask for single facts, and that isn't where an agent helps most. A fair test would use whole conversations, and I didn't build that one.

## What I would add

I would start with the three pieces missing from the design: the safety check, HyDE and the correction loop. If you want to compare many RAG designs on your own data, take a look at [AutoRAG](https://github.com/Marker-Inc-Korea/AutoRAG).

Thank you for making it this far. I hope you learn something along the way. I certainly did 😄

## License

[MIT](LICENSE)
