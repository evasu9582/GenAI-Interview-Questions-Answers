16. How would you use OpenAI's API to generate text?
ans. 

To generate text using the **OpenAI API**, we first create an API key, install the OpenAI SDK, initialize the client with the API key, send a prompt to the model, and read the generated response.

---

### Steps

1. Get an API key from your OpenAI account.
2. Install the OpenAI Python SDK.
3. Initialize the client with your API key.
4. Send a prompt to the model.
5. Read the generated response.

---

### Example (Python)

```python
from openai import OpenAI

client = OpenAI(api_key="your_api_key")

response = client.responses.create(
    model="gpt-4.1-mini",
    input="Explain Python in simple words."
)

print(response.output_text)
```

---

### Workflow

```text
User Prompt
      ↓
OpenAI API
      ↓
LLM
      ↓
Generated Response
```

---

### Best Practices

* Store the API key in an environment variable (don't hardcode it).
* Choose the appropriate model for your use case.
* Handle API errors and rate limits.
* Write clear, specific prompts for better responses.

---

### Short interview answer (30 seconds):

> To generate text using the OpenAI API, I initialize the OpenAI client with an API key, send a prompt to a language model using the API, and read the generated response. In production, I securely store the API key in environment variables and handle errors and rate limits appropriately.

17.  What is LangChain and what are its main components?

ans.

**LangChain** is an open-source framework used to build applications powered by **Large Language Models (LLMs)**. It simplifies the development of AI applications by integrating LLMs with prompts, tools, memory, vector databases, and external data sources.

It is widely used for building **RAG applications, chatbots, AI agents, and workflow automation**.

---

## Main Components of LangChain

### 1. LLMs

Connects to language models like:

* ChatGPT
* Llama

---

### 2. Prompt Templates

Creates reusable and dynamic prompts.

Example:

```python
prompt = "Explain {topic} in simple terms."
```

---

### 3. Chains

Combines multiple steps into a workflow.

Example:

```text
User Input
      ↓
Prompt
      ↓
LLM
      ↓
Output
```

---

### 4. Memory

Stores conversation history so the chatbot can remember previous interactions.

---

### 5. Retrievers

Fetches relevant documents from a knowledge base or vector database.

---

### 6. Vector Stores

Stores embeddings for semantic search.

Examples:

* Chroma
* FAISS
* Pinecone

---

### 7. Tools

Allows the LLM to interact with external systems such as:

* APIs
* Databases
* Search engines
* Python functions

---

### 8. Agents

Enable the LLM to decide which tool to use and execute multi-step tasks autonomously.

---

## LangChain Architecture

```text
User
 ↓
Prompt Template
 ↓
LLM
 ↓
Retriever (Optional)
 ↓
Vector Database
 ↓
Memory
 ↓
Tools
 ↓
Final Response
```

---

## Real-world Applications

* RAG-based chatbots
* Document Q&A
* AI assistants
* Multi-step workflows
* AI agents

---

### Short interview answer (30 seconds):

> LangChain is an open-source framework for building LLM-powered applications. Its main components include LLMs, prompt templates, chains, memory, retrievers, vector stores, tools, and agents, which together help developers build chatbots, RAG systems, and AI agents efficiently.

18.  How do you implement a simple chatbot using GPT?

ans.

A simple GPT chatbot can be implemented by **sending the user's message to an LLM through the OpenAI API and returning the model's response**. For a conversational chatbot, we maintain the conversation history so the model has context from previous messages.

---

### Steps

1. Install the OpenAI SDK.
2. Create an OpenAI client with your API key.
3. Accept user input.
4. Send the input to the GPT model.
5. Display the model's response.
6. Repeat for each user message.

---

### Example (Python)

```python
from openai import OpenAI

client = OpenAI(api_key="your_api_key")

while True:
    user_input = input("You: ")

    if user_input.lower() == "exit":
        break

    response = client.responses.create(
        model="gpt-4.1-mini",
        input=user_input
    )

    print("Bot:", response.output_text)
```

---

### Chatbot Workflow

```text
User
  ↓
GPT API
  ↓
LLM
  ↓
Generated Response
  ↓
User
```

---

### How to improve the chatbot

* Store conversation history for context.
* Add **RAG** for answering questions from company documents.
* Use **LangChain** or **LangGraph** for memory and workflows.
* Integrate external tools or APIs.
* Handle errors and rate limits gracefully.

---

### Short interview answer (30 seconds):

> To implement a simple GPT chatbot, I create an OpenAI client, send the user's prompt to the GPT model through the API, receive the generated response, and return it to the user. For production chatbots, I also maintain conversation history and can integrate RAG, memory, and external tools to improve accuracy and capabilities.

19. What is the difference between temperature and top_p parameters?

ans.

**Temperature** and **Top-p (Nucleus Sampling)** are parameters that control **how the LLM selects the next token**, affecting the creativity and randomness of the generated response.

* **Temperature** controls the **randomness** of the output.
* **Top-p** controls **how many likely words (tokens) the model considers** before choosing the next one.

---

## Difference between Temperature and Top-p

| Temperature                      | Top-p                                 |
| -------------------------------- | ------------------------------------- |
| Controls randomness              | Controls the pool of candidate tokens |
| Higher value → More creative     | Higher value → More token choices     |
| Lower value → More deterministic | Lower value → More focused responses  |
| Range: 0 to 2 (commonly 0–1)     | Range: 0 to 1                         |

---

## Temperature Example

Prompt:

```text
Write a slogan for a coffee shop.
```

**Temperature = 0.1**

```text
"Fresh coffee served every day."
```

* Predictable
* Consistent
* Best for factual tasks

**Temperature = 1.0**

```text
"Awaken your soul, one magical cup at a time!"
```

* More creative
* More varied
* Better for storytelling and content creation

---

## Top-p Example

Suppose the model predicts the next word with these probabilities:

| Word   | Probability |
| ------ | ----------- |
| Python | 50%         |
| Java   | 25%         |
| C++    | 15%         |
| Go     | 10%         |

* **Top-p = 0.7** → Considers only **Python** and **Java** (50% + 25% = 75%).
* **Top-p = 1.0** → Considers **all** candidate words.

---

## When to use

**Low Temperature (0–0.3)**

* Question answering
* RAG
* Code generation
* Summarization

**High Temperature (0.7–1.0)**

* Story writing
* Brainstorming
* Marketing content
* Creative writing

---

### Short interview answer (30 seconds):

> **Temperature** controls the randomness and creativity of the model's output, while **Top-p** controls how many of the most probable tokens are considered before selecting the next one. Lower values produce more deterministic responses, whereas higher values produce more diverse and creative outputs.

20. How would you handle API rate limits in GenAI applications?

ans. 

API rate limits occur when an AI service restricts the number of requests that can be made within a specific time period. To handle rate limits, I design the application to **retry gracefully, optimize requests, and monitor API usage**.

---

### Best Practices to Handle API Rate Limits

1. **Retry with Exponential Backoff**

   * If a request fails with a **429 (Too Many Requests)** error, wait for a short time before retrying.
   * Increase the wait time after each retry.

2. **Respect Rate Limit Headers**

   * Use headers like `Retry-After` (if provided) to determine when to send the next request.

3. **Queue Requests**

   * Use a queue (e.g., for background jobs) to process requests gradually instead of sending them all at once.

4. **Cache Responses**

   * Store frequently requested results to avoid repeated API calls.

5. **Batch Requests**

   * Combine multiple operations into a single request whenever the API supports it.

6. **Limit Concurrency**

   * Restrict the number of simultaneous API calls using semaphores or rate limiters.

7. **Monitor Usage**

   * Track request counts, token usage, latency, and errors to stay within API limits.

8. **Fallback Strategy**

   * If the primary model is unavailable or rate-limited, switch to another model or display a user-friendly message.

---

### Example Workflow

```text
User Request
      ↓
Check Cache
      ↓
API Call
      ↓
429 Error?
   ↓         ↓
 No         Yes
 ↓           ↓
Response   Retry with Exponential Backoff
               ↓
          Success / Fail Gracefully
```

---

### Python Example

```python
import time
from openai import OpenAI

client = OpenAI(api_key="YOUR_API_KEY")

for attempt in range(3):
    try:
        response = client.responses.create(
            model="gpt-4.1-mini",
            input="Explain RAG."
        )
        print(response.output_text)
        break
    except Exception:
        wait = 2 ** attempt
        time.sleep(wait)
```

---

### Short interview answer (30 seconds):

> To handle API rate limits, I use exponential backoff with retries, respect rate limit headers, cache frequent responses, batch requests when possible, limit concurrent API calls, and monitor API usage. This ensures the application remains reliable and continues to perform well even under rate limit constraints.



21. What is prompt chaining and how do you implement it?
ans. **Interview Answer:**

**Prompt chaining** is a technique where a **complex task is broken into multiple smaller prompts**, and the output of one prompt becomes the input to the next prompt. This improves accuracy, modularity, and maintainability compared to using one large prompt.

---

### How Prompt Chaining Works

```text id="g52b4n"
User Query
     ↓
Prompt 1 (Extract Information)
     ↓
Prompt 2 (Summarize)
     ↓
Prompt 3 (Generate Final Response)
     ↓
Output
```

---

### Example

Suppose the user asks:

> "Summarize this research paper and suggest action items."

Instead of one prompt:

**Step 1:** Extract key points.

```text id="ubm2jv"
Extract the main findings from the research paper.
```

↓

**Step 2:** Summarize the findings.

```text id="dkwbmi"
Summarize the extracted findings in 5 bullet points.
```

↓

**Step 3:** Generate recommendations.

```text id="9nq8lu"
Based on the summary, suggest three action items.
```

---

### How to Implement

* Create multiple prompts for each step.
* Pass the output of one step as the input to the next.
* Validate the output at each stage.
* Return the final combined result.

Frameworks like:

* LangChain
* LangGraph

make it easy to build prompt chains.

---

### Benefits

* Improves accuracy
* Reduces hallucinations
* Makes debugging easier
* Produces structured outputs
* Handles complex workflows efficiently

---

### Real-world Applications

* Document summarization
* RAG pipelines
* Multi-step AI agents
* Report generation
* Data extraction and analysis

---

### Short interview answer (30 seconds):

> Prompt chaining is the process of breaking a complex task into multiple sequential prompts, where each prompt's output becomes the input for the next. It improves accuracy, reduces hallucinations, and makes AI workflows easier to build and maintain, especially in frameworks like LangChain and LangGraph.


22.  How do you implement conversation memory in a chatbot?

ans. 

**Conversation memory** allows a chatbot to **remember previous interactions** so it can maintain context and provide more natural, relevant responses throughout a conversation.

Memory can be **short-term** (current conversation) or **long-term** (across multiple sessions).

---

## How Conversation Memory Works

```text id="txwq7o"
User Message
      ↓
Store Conversation History
      ↓
Retrieve Previous Messages
      ↓
Send History + New Message to LLM
      ↓
Generate Context-Aware Response
```

---

## Ways to Implement Memory

### 1. Conversation History

Store previous user and assistant messages and send them with each new request.

Example:

```text id="b34x6r"
User: My name is John.
Bot: Nice to meet you!

User: What's my name?
Bot: Your name is John.
```

---

### 2. Buffer Memory

Stores the entire conversation history.

Best for:

* Short conversations
* Customer support chatbots

---

### 3. Window Memory

Stores only the last **N** messages to reduce token usage.

Example:

* Keep the last 10 messages.

---

### 4. Summary Memory

Summarizes older conversations and keeps only the summary instead of the full history.

Best for:

* Long conversations
* Reducing token costs

---

### 5. Persistent Memory

Stores user preferences or profile information in a database for future sessions.

Examples:

* User name
* Preferred language
* Favorite products

---

## Implementation Options

* Store chat history in memory for short sessions.
* Use databases like **Redis**, **PostgreSQL**, or **MongoDB** for persistent storage.
* Use frameworks like:

  * LangChain
  * LangGraph

---

## Best Practices

* Limit conversation history to stay within the model's context window.
* Summarize long conversations.
* Store only necessary user information.
* Use persistent storage for long-term memory.

---

### Short interview answer (30 seconds):

> Conversation memory is implemented by storing previous user and assistant messages and including the relevant history with each new prompt. Depending on the use case, I use buffer memory, window memory, summary memory, or persistent storage in databases like Redis or PostgreSQL. This helps the chatbot maintain context, personalize responses, and reduce token usage.


23. What is the purpose of system prompts in chat models?

ans. **Interview Answer:**

A **system prompt** is a high-level instruction given to an LLM that **defines its role, behavior, tone, and rules** before it processes any user input. It helps guide the model to produce consistent and controlled responses.

The system prompt has **higher priority than user prompts**, so it influences how the model responds throughout the conversation.

---

## How it works

```text id="dgcp7r"
System Prompt
      ↓
User Prompt
      ↓
LLM
      ↓
Response
```

---

## Example

**System Prompt:**

```text id="44dx73"
You are a Python expert.
Always explain concepts with simple examples.
If you don't know the answer, say so instead of guessing.
```

**User Prompt:**

```text id="w9w4xq"
What is a list comprehension?
```

**Response:**

The model answers as a Python expert, using simple explanations and examples.

---

## Why are System Prompts Important?

* Define the AI's role (e.g., teacher, coding assistant)
* Control tone and style
* Improve consistency
* Reduce hallucinations by setting clear instructions
* Enforce business rules and response formats
* Improve safety and reliability

---

## Real-world Applications

* Customer support chatbots
* AI coding assistants
* Virtual tutors
* Healthcare and finance assistants
* Enterprise AI applications

---

### Short interview answer (30 seconds):

> A system prompt is a high-level instruction that defines the AI's role, behavior, tone, and constraints before any user input is processed. It helps ensure consistent, accurate, and controlled responses throughout the conversation.


24. What is the purpose of system prompts in chat models?

ans. **Interview Answer:**

A **system prompt** is a high-level instruction given to an LLM that **defines its role, behavior, tone, and rules** before it processes any user input. It helps guide the model to produce consistent and controlled responses.

The system prompt has **higher priority than user prompts**, so it influences how the model responds throughout the conversation.

---

## How it works

```text id="dgcp7r"
System Prompt
      ↓
User Prompt
      ↓
LLM
      ↓
Response
```

---

## Example

**System Prompt:**

```text id="44dx73"
You are a Python expert.
Always explain concepts with simple examples.
If you don't know the answer, say so instead of guessing.
```

**User Prompt:**

```text id="w9w4xq"
What is a list comprehension?
```

**Response:**

The model answers as a Python expert, using simple explanations and examples.

---

## Why are System Prompts Important?

* Define the AI's role (e.g., teacher, coding assistant)
* Control tone and style
* Improve consistency
* Reduce hallucinations by setting clear instructions
* Enforce business rules and response formats
* Improve safety and reliability

---

## Real-world Applications

* Customer support chatbots
* AI coding assistants
* Virtual tutors
* Healthcare and finance assistants
* Enterprise AI applications

---

### Short interview answer (30 seconds):

> A system prompt is a high-level instruction that defines the AI's role, behavior, tone, and constraints before any user input is processed. It helps ensure consistent, accurate, and controlled responses throughout the conversation.

25. How would you implement text summarization using GenAI?

ans.

Text summarization using **Generative AI** involves sending the input text to an LLM with a prompt that instructs it to generate a concise summary while preserving the key information.

For large documents, I split the text into chunks, summarize each chunk, and then combine those summaries into a final summary.

---

## Workflow

```text id="0uxekn"
Input Document
      ↓
Preprocess / Chunk (if large)
      ↓
LLM
      ↓
Generate Summary
      ↓
Final Summary
```

---

## Example using OpenAI API (Python)

```python
from openai import OpenAI

client = OpenAI(api_key="YOUR_API_KEY")

text = """
Python is a high-level programming language used for web development,
data science, AI, automation, and more.
"""

response = client.responses.create(
    model="gpt-4.1-mini",
    input=f"Summarize the following text in 3 bullet points:\n\n{text}"
)

print(response.output_text)
```

---

## For Large Documents

If the document is too large for the model's context window:

1. Split the document into chunks.
2. Summarize each chunk.
3. Combine the chunk summaries.
4. Generate a final summary from the combined summaries.

```text id="3ldn18"
Large Document
      ↓
Chunking
      ↓
Summary 1
Summary 2
Summary 3
      ↓
Final Summary
```

---

## Best Practices

* Use clear prompts (e.g., "Summarize in 5 bullet points").
* Choose the desired summary length.
* Chunk large documents.
* Validate the summary against the original text to avoid missing key information.

---

### Real-world Applications

* News summarization
* PDF/document summarization
* Meeting notes
* Research paper summaries
* Customer support ticket summaries

---

### Short interview answer (30 seconds):

> To implement text summarization, I send the input text to an LLM with a prompt requesting a concise summary. For large documents, I first split the text into chunks, summarize each chunk, and then combine those summaries into a final summary. This approach improves scalability while preserving important information.


26. How would you implement text summarization using GenAI?

ans. **Interview Answer:**

Text summarization using **Generative AI** involves sending the input text to an LLM with a prompt that instructs it to generate a concise summary while preserving the key information.

For large documents, I split the text into chunks, summarize each chunk, and then combine those summaries into a final summary.

---

## Workflow

```text id="0uxekn"
Input Document
      ↓
Preprocess / Chunk (if large)
      ↓
LLM
      ↓
Generate Summary
      ↓
Final Summary
```

---

## Example using OpenAI API (Python)

```python
from openai import OpenAI

client = OpenAI(api_key="YOUR_API_KEY")

text = """
Python is a high-level programming language used for web development,
data science, AI, automation, and more.
"""

response = client.responses.create(
    model="gpt-4.1-mini",
    input=f"Summarize the following text in 3 bullet points:\n\n{text}"
)

print(response.output_text)
```

---

## For Large Documents

If the document is too large for the model's context window:

1. Split the document into chunks.
2. Summarize each chunk.
3. Combine the chunk summaries.
4. Generate a final summary from the combined summaries.

```text id="3ldn18"
Large Document
      ↓
Chunking
      ↓
Summary 1
Summary 2
Summary 3
      ↓
Final Summary
```

---

## Best Practices

* Use clear prompts (e.g., "Summarize in 5 bullet points").
* Choose the desired summary length.
* Chunk large documents.
* Validate the summary against the original text to avoid missing key information.

---

### Real-world Applications

* News summarization
* PDF/document summarization
* Meeting notes
* Research paper summaries
* Customer support ticket summaries

---

### Short interview answer (30 seconds):

> To implement text summarization, I send the input text to an LLM with a prompt requesting a concise summary. For large documents, I first split the text into chunks, summarize each chunk, and then combine those summaries into a final summary. This approach improves scalability while preserving important information.


27. What is the difference between completion and chat completion APIs?
ans. 
**Interview Answer:**

The main difference is that the **Completion API** accepts a **single text prompt**, while the **Chat Completion API** (or modern chat APIs) accepts a **list of messages with roles** (system, user, assistant), making it suitable for conversational AI.

---

## Difference

| Completion API                   | Chat Completion API                                |
| -------------------------------- | -------------------------------------------------- |
| Uses a single prompt             | Uses structured messages (system, user, assistant) |
| Best for text completion         | Best for chat and conversational AI                |
| No built-in conversation history | Supports multi-turn conversations                  |
| Simpler input format             | Role-based input format                            |
| Older approach                   | Modern approach for chat applications              |

---

## Completion API Example

```python
prompt = "Explain Python."
```

Output:

```text id="l21js8"
Python is a high-level programming language...
```

---

## Chat Completion Example

```python
messages = [
    {"role": "system", "content": "You are a Python tutor."},
    {"role": "user", "content": "Explain Python."}
]
```

Output:

```text id="wwr1hf"
Python is a high-level programming language used for web development,
AI, automation, and more.
```

---

## When to Use

**Completion API**

* Simple text generation
* Single prompt-response tasks

**Chat Completion API**

* Chatbots
* AI assistants
* Customer support
* Multi-turn conversations
* Agent-based applications

---

## Note

Many modern APIs (including OpenAI's current **Responses API**) unify text generation and chat capabilities into a single interface. However, interviewers often ask about **Completion vs Chat Completion** because these concepts are widely used and help explain the evolution of LLM APIs.

---

### Short interview answer (30 seconds):

> The Completion API generates text from a single prompt, while the Chat Completion API uses structured messages with roles such as system, user, and assistant to support multi-turn conversations. Chat Completion is better suited for chatbots and AI assistants because it maintains conversational context.


28. What is the purpose of max_tokens parameter?

ans. 

The **`max_tokens`** parameter sets the **maximum number of tokens the model is allowed to generate** in its response. It helps control the **length, cost, and response time** of the output.

If the model reaches the `max_tokens` limit, it stops generating additional text, even if the response is incomplete.

---

## Example

```python
response = client.responses.create(
    model="gpt-4.1-mini",
    input="Explain Python.",
    max_output_tokens=100
)
```

> **Note:** In OpenAI's current **Responses API**, the parameter is **`max_output_tokens`**. In older Completion/Chat Completion APIs, it was commonly called **`max_tokens`**.

---

## Why is it Important?

* Controls the response length
* Reduces API costs by limiting generated tokens
* Improves response time
* Prevents overly long or unnecessary outputs

---

## Example

Prompt:

```text
Explain Artificial Intelligence.
```

* **max_tokens = 20** → Short response
* **max_tokens = 200** → Detailed response

---

## Best Practices

* Use a **small limit** for:

  * Classification
  * Sentiment analysis
  * Short answers

* Use a **larger limit** for:

  * Summarization
  * Code generation
  * Report writing
  * Long-form content

---

### Short interview answer (30 seconds):

> The **`max_tokens`** parameter limits the maximum number of tokens an LLM can generate in its response. It helps control response length, API cost, and latency. In OpenAI's current Responses API, this parameter is called **`max_output_tokens`**, while older APIs used **`max_tokens`**.

29. How would you implement a simple RAG system?

ans.

A **RAG (Retrieval-Augmented Generation)** system combines a **retriever** and an **LLM**. Instead of relying only on the model's knowledge, it first retrieves relevant documents from a knowledge base and then uses those documents to generate an accurate response.

---

## RAG Workflow

```text id="8p8sy9"
Documents
     ↓
Chunking
     ↓
Embeddings
     ↓
Vector Database
     ↓
User Query
     ↓
Embedding
     ↓
Similarity Search
     ↓
Relevant Documents
     ↓
LLM
     ↓
Final Answer
```

---

## Steps to Implement a Simple RAG System

### 1. Load Documents

* PDFs
* Word documents
* Web pages
* Company knowledge base

### 2. Split Documents into Chunks

Break large documents into smaller chunks (e.g., 500–1000 tokens).

### 3. Create Embeddings

Convert each chunk into vector embeddings using an embedding model.

### 4. Store in a Vector Database

Store embeddings in a vector database such as:

* FAISS
* Chroma
* Pinecone

### 5. Retrieve Relevant Documents

Convert the user's query into an embedding and perform a similarity search.

### 6. Generate the Answer

Pass the retrieved documents and the user's question to the LLM to generate the final response.

---

## Sample Code (Python)

```python
from langchain.vectorstores import FAISS
from langchain_openai import OpenAIEmbeddings, ChatOpenAI

# Load vector database
db = FAISS.load_local("faiss_index", OpenAIEmbeddings())

# Retrieve relevant documents
docs = db.similarity_search("What is RAG?", k=3)

# Generate response
llm = ChatOpenAI()

context = "\n".join([doc.page_content for doc in docs])

response = llm.invoke(
    f"Answer the question using only this context:\n\n{context}\n\nQuestion: What is RAG?"
)

print(response.content)
```

---

## Best Practices

* Choose an appropriate chunk size with overlap.
* Use high-quality embedding models.
* Retrieve the top **K** relevant documents.
* Include source citations when possible.
* Re-rank retrieved documents for better accuracy.
* Validate the generated answer against the retrieved context.

---

## Real-world Applications

* Company document chatbots
* PDF question answering
* Enterprise knowledge assistants
* Customer support systems
* Legal and healthcare assistants

---

### Short interview answer (30 seconds):

> To implement a simple RAG system, I load and chunk documents, generate embeddings, and store them in a vector database like FAISS or Chroma. When a user asks a question, I convert the query into an embedding, retrieve the most relevant documents using similarity search, and provide both the retrieved context and the question to the LLM to generate an accurate, context-aware response.

30. What is the difference between streaming and non-streaming responses?

**Interview Answer:**

The difference is that **streaming responses** send the output **token by token as it is generated**, while **non-streaming responses** wait until the **entire response is generated** before sending it to the user.

---

## Difference

| Streaming                         | Non-Streaming                          |
| --------------------------------- | -------------------------------------- |
| Response is sent token by token   | Response is sent only after completion |
| Faster perceived response         | User waits for the full response       |
| Better user experience            | Simpler to implement                   |
| Ideal for chatbots and assistants | Ideal for short tasks and APIs         |
| Supports real-time updates        | No real-time output                    |

---

## Streaming Workflow

```text id="9zq5e2"
User Request
      ↓
LLM
      ↓
Token 1 → Token 2 → Token 3 → ...
      ↓
Final Response
```

---

## Non-Streaming Workflow

```text id="vjlwm7"
User Request
      ↓
LLM
      ↓
Generate Complete Response
      ↓
Return Full Response
```

---

## Example

**Streaming**

```text id="v8yrcn"
User: Explain Python.

Bot:
Python...
is...
a...
high-level...
programming...
language...
```

The user sees the response appear gradually.

**Non-Streaming**

```text id="63dvr0"
User: Explain Python.

Bot:
Python is a high-level programming language used for web development, AI, automation, and more.
```

The entire response appears at once.

---

## When to Use

**Streaming**

* Chatbots
* AI assistants
* Long responses
* Code generation
* Real-time applications

**Non-Streaming**

* Classification
* Sentiment analysis
* Short summaries
* APIs returning brief results

---

### Short interview answer (30 seconds):

> Streaming responses send the generated text token by token as the model produces it, giving users immediate feedback and a better interactive experience. Non-streaming responses wait until the entire output is generated before returning it, making them simpler and suitable for short or batch-processing tasks.


31. How do you handle errors in GenAI API calls?

ans. **Interview Answer:**

When handling errors in GenAI API calls, I implement **proper exception handling, retries, logging, and fallback mechanisms** to ensure the application remains reliable and user-friendly.

---

## Best Practices

### 1. Use Exception Handling

Catch API exceptions to prevent the application from crashing.

### 2. Retry Failed Requests

Use **exponential backoff** for temporary errors such as rate limits (`429`) or network failures.

### 3. Handle Common Errors

* **400 Bad Request** – Invalid request or parameters.
* **401 Unauthorized** – Invalid or missing API key.
* **403 Forbidden** – Permission denied.
* **429 Too Many Requests** – Rate limit exceeded.
* **500/503 Server Errors** – Retry after a short delay.

### 4. Log Errors

Log request IDs, error messages, and timestamps for debugging and monitoring.

### 5. Fallback Strategy

If the primary model fails:

* Retry the request.
* Switch to another model if appropriate.
* Return a user-friendly error message.

### 6. Validate Inputs

Check prompt length, required parameters, and input format before sending the request.

---

## Example (Python)

```python
import time
from openai import OpenAI

client = OpenAI(api_key="YOUR_API_KEY")

for attempt in range(3):
    try:
        response = client.responses.create(
            model="gpt-4.1-mini",
            input="Explain RAG."
        )
        print(response.output_text)
        break

    except Exception as e:
        print(f"Attempt {attempt + 1} failed: {e}")
        time.sleep(2 ** attempt)

else:
    print("Unable to process your request. Please try again later.")
```

---

## Error Handling Workflow

```text
User Request
      ↓
API Call
      ↓
Success?
   ↓        ↓
 Yes       No
 ↓          ↓
Response  Retry
             ↓
       Still Failed?
          ↓      ↓
         Yes     No
          ↓       ↓
Fallback   Response
```

---

### Short interview answer (30 seconds):

> I handle GenAI API errors by using exception handling, validating inputs, implementing retries with exponential backoff for transient failures, logging errors for debugging, and providing fallback mechanisms or user-friendly error messages. This makes the application more reliable and resilient.


These implementation concepts are essential for building practical GenAI applications. Focus on understanding the APIs, handling errors, and implementing robust systems.

Key Takeaways:

Master API usage and parameters
Implement proper error handling
Use frameworks like LangChain for complex applications
Focus on user experience and reliability
Monitor costs and performance
Next Steps:

Practice with different APIs
Build real applications
Learn about advanced techniques
Stay updated with new features










