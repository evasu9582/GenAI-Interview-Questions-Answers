1.what is generative ai and how does it differ from traditional ai?

**Generative AI** is a type of AI that **creates new content** such as text, images, code, audio, or videos based on patterns learned from large datasets.


**Traditional AI** focuses on **analyzing data, making predictions, or classifying information**, whereas **Generative AI creates new content**.

### Difference between Generative AI and Traditional AI

| Traditional AI          | Generative AI                                           |
| ----------------------- | ------------------------------------------------------- |
| Analyzes existing data  | Generates new content                                   |
| Predicts or classifies  | Creates text, images, code, etc.                        |
| Rule-based or ML models | Uses Large Language Models (LLMs) and generative models |
| Output is a prediction  | Output is newly generated content                       |
| Example: Spam detection | Example: Chatbot generating answers                     |

### Example

**Traditional AI:**

```text
Email
   ↓
Spam Detection Model
   ↓
Spam / Not Spam
```

**Generative AI:**

```text
User: "Write a leave application"

LLM
   ↓
Generates a complete leave application
```

### Real-world examples

**Traditional AI**

* Fraud detection
* Face recognition
* Recommendation systems
* Sales prediction

**Generative AI**

* ChatGPT for text generation
* GitHub Copilot for code generation
* AI image generation
* Document summarization

### Short interview answer:

> Generative AI is a type of AI that creates new content such as text, images, code, or audio, while Traditional AI focuses on analyzing data, making predictions, or classifying information.

2.Explain the concept of large language model(LLM)?
ans.

A **Large Language Model (LLM)** is an AI model trained on **massive amounts of text data** to understand, generate, summarize, translate, and answer questions in human language.

LLMs are built using the **Transformer architecture** and learn patterns, grammar, context, and relationships between words during training.

---

### How an LLM works

```text
Large Text Data
       ↓
Training
       ↓
Learns Language Patterns
       ↓
User Prompt
       ↓
LLM
       ↓
Generated Response
```

---

### Key Features of an LLM

* Understands natural language
* Generates human-like text
* Answers questions
* Writes code
* Summarizes documents
* Translates languages
* Supports reasoning and conversation

---

### Examples of LLMs

* ChatGPT
* Gemini
* Claude
* Llama

---

### Real-world applications

* AI chatbots
* Code assistants
* Customer support
* Document summarization
* Translation
* Content generation

---

### Short interview answer:

> A Large Language Model (LLM) is an AI model trained on massive text datasets using the Transformer architecture. It understands and generates human-like language, enabling tasks such as question answering, text generation, summarization, translation, and code generation.

3. What is transformer and how does it works?

ans. **Interview Answer:**

A **Transformer** is a deep learning architecture introduced in 2017 that powers most modern **Large Language Models (LLMs)**. It processes text by using a mechanism called **self-attention**, which helps the model understand the relationship between words in a sentence.

Unlike older models (RNNs/LSTMs), Transformers process words **in parallel**, making them much faster and more effective for large-scale language tasks.

---

## How a Transformer works

```text
Input Sentence
      ↓
Tokenization
      ↓
Embeddings
      ↓
Positional Encoding
      ↓
Transformer Layers
      ↓
Self-Attention
      ↓
Feed Forward Network
      ↓
Output
```

---

## Main Components

### 1. Tokenization

The input text is split into smaller units called **tokens**.

Example:

```text
"I love Python"
↓
["I", "love", "Python"]
```

---

### 2. Embeddings

Each token is converted into a numerical vector so the model can process it.

Example:

```text
Python
↓
[0.21, -0.45, 0.89, ...]
```

---

### 3. Positional Encoding

Since Transformers process all words simultaneously, they add **position information** so the model knows the order of words.

---

### 4. Self-Attention

This is the core of the Transformer.

It allows each word to focus on other relevant words in the sentence.

Example:

```text
"The animal didn't cross the road because it was tired."

"It" refers to "animal", not "road".
```

The self-attention mechanism helps the model understand this relationship.

---

### 5. Feed Forward Network

Processes the attention output to learn more complex language patterns.

---

### Why are Transformers important?

* Process text in parallel (faster training)
* Understand long-range context
* Scale to billions of parameters
* Foundation of modern LLMs

---

### Real-world models based on Transformers

* ChatGPT
* Gemini
* Claude
* Llama

---

### Short interview answer:

> A Transformer is a deep learning architecture that uses **self-attention** to understand relationships between words in a sentence. It processes tokens in parallel, making it faster and more effective than older sequential models, and it forms the foundation of modern Large Language Models like ChatGPT and Llama.

4. Define prompt engineering and its significance?

ans.

**Prompt Engineering** is the process of **designing and optimizing prompts (instructions)** given to an LLM to obtain accurate, relevant, and high-quality responses.

It is important because the **quality of the prompt directly affects the quality of the model's output**.

---

### Why is Prompt Engineering important?

* Improves response accuracy
* Reduces hallucinations
* Produces consistent outputs
* Controls the response format and style
* Helps LLMs perform complex tasks effectively

---

### Example

**Basic Prompt:**

```text
Explain Python.
```

**Well-Engineered Prompt:**

```text
Explain Python in 100 words for a beginner and include one simple example.
```

The second prompt gives a more focused and useful response.

---

### Common Prompting Techniques

* **Zero-shot Prompting** – No examples are provided.
* **One-shot Prompting** – One example is provided.
* **Few-shot Prompting** – Multiple examples are provided.
* **Chain-of-Thought (CoT)** – Encourages step-by-step reasoning.
* **Role Prompting** – Assigns a role to the model (e.g., "You are a Python expert...").

---

### Real-world applications

* AI chatbots
* Code generation
* Content creation
* Document summarization
* Customer support
* Data extraction

---

### Short interview answer:

> Prompt Engineering is the practice of creating effective prompts to guide an LLM toward accurate, relevant, and well-structured responses. It improves output quality, reduces hallucinations, and enables the model to perform tasks more reliably.



5.  What is the difference between supervised and unsupervised learning in GenAI? 

ans. 

**Supervised learning** trains a model using **labeled data**, where the correct output is already known. **Unsupervised learning** trains on **unlabeled data** to discover hidden patterns or relationships without predefined outputs.

In Generative AI, supervised learning is often used during **fine-tuning** with labeled examples, while unsupervised (or more precisely **self-supervised**) learning is commonly used during **pre-training** on large text datasets.

---

### Difference

| Supervised Learning                | Unsupervised Learning                     |
| ---------------------------------- | ----------------------------------------- |
| Uses labeled data                  | Uses unlabeled data                       |
| Learns input → output mapping      | Finds hidden patterns or groups           |
| Output is known                    | Output is not known                       |
| Used for classification/regression | Used for clustering and pattern discovery |
| Example: Spam detection            | Example: Customer segmentation            |

---

### Example

**Supervised Learning**

```text
Input: Email
Label: Spam

Model
   ↓
Learns to classify emails as Spam or Not Spam
```

**Unsupervised Learning**

```text
Customer Data
      ↓
Model
      ↓
Groups similar customers into clusters
```

---

### In Generative AI

* **Pre-training:** The model learns language patterns from massive amounts of **unlabeled text** (self-supervised learning).
* **Fine-tuning:** The model is trained on **labeled datasets** for specific tasks, such as question answering or summarization.

---

### Short interview answer:

> Supervised learning uses labeled data to learn the correct input-output relationship, while unsupervised learning uses unlabeled data to discover hidden patterns. In Generative AI, LLMs are primarily pre-trained using self-supervised learning and can later be fine-tuned using supervised learning for specific tasks.

**Interview Tip:** If asked specifically about **LLMs**, mention **self-supervised learning** instead of only "unsupervised learning," because modern LLMs are primarily trained using self-supervised techniques (predicting the next token from unlabeled text). This is a good distinction that interviewers appreciate.


6 How do you measure the quality of embeddings?

ans. **Interview Answer:**

The quality of **embeddings** is measured by how well they capture the **semantic meaning** of data, so that similar items are close together and unrelated items are far apart in the vector space.

### Common ways to measure embedding quality

1. **Semantic Similarity**

   * Similar texts should have similar embeddings.
   * Example:

     * "How to learn Python?"
     * "Best way to study Python?"
     * These should have a high similarity score.

2. **Retrieval Performance**

   * Evaluate using metrics such as:

     * Precision@K
     * Recall@K
     * MRR (Mean Reciprocal Rank)
     * NDCG (Normalized Discounted Cumulative Gain)

3. **Cosine Similarity**

   * The most common metric to measure similarity between two embeddings.
   * A higher cosine similarity indicates more similar meanings.

4. **Clustering Quality**

   * Similar documents should naturally cluster together.

5. **Downstream Task Performance**

   * Measure how embeddings improve tasks like:

     * RAG
     * Semantic search
     * Recommendation systems
     * Classification

6. **Human Evaluation**

   * Verify whether the retrieved results are actually relevant to the user's query.

---

### Example

```text
Query:
"Python interview questions"

Retrieved:
✅ Python interview guide
✅ Python coding questions
❌ Football news
```

If the top retrieved documents are relevant, the embeddings are considered good.

---

### Short interview answer:

> The quality of embeddings is measured by how well they capture semantic meaning. Common evaluation methods include cosine similarity, retrieval metrics such as Precision@K and Recall@K, clustering quality, downstream task performance, and human evaluation of the retrieved results.



7 .Explain the concept of tokenization in language models.

ans.

**Tokenization** is the process of **breaking text into smaller units called tokens** before it is processed by a Large Language Model (LLM). A token can be a **word, part of a word, character, or punctuation**, depending on the tokenizer.

LLMs do not understand raw text directly—they first convert text into tokens, which are then transformed into embeddings for processing.

---

### How Tokenization Works

```text
Input Text
     ↓
"I love Python programming"
     ↓
Tokenization
     ↓
["I", "love", "Python", "programming"]
     ↓
Token IDs
     ↓
Embeddings
     ↓
LLM
```

---

### Example

Input:

```text
ChatGPT is amazing!
```

Possible tokens:

```text
["Chat", "G", "PT", "is", "amazing", "!"]
```

> **Note:** The exact tokens depend on the tokenizer used by the model.

---

### Why is Tokenization Important?

* Converts text into a format the LLM can understand.
* Determines the model's **context window** (maximum number of tokens it can process).
* Affects processing speed and cost.
* Improves handling of different languages and vocabulary.

---

### Real-world Example

Sentence:

```text
"What is Python?"
```

Flow:

```text
Text
 ↓
Tokens
 ↓
Token IDs
 ↓
Embeddings
 ↓
LLM
 ↓
Response
```

---

### Short interview answer (30 seconds):

> Tokenization is the process of splitting text into smaller units called tokens before feeding it to an LLM. These tokens are converted into numerical representations, allowing the model to understand and process human language efficiently. Tokenization is important because it affects the model's context length, performance, and cost.


8. What are embeddings and how are they used in GenAI?

ans.

**Embeddings** are **numerical vector representations of text, images, or other data** that capture their semantic meaning. They allow AI models to understand the similarity and relationships between different pieces of information.

In Generative AI, embeddings are mainly used for **semantic search, RAG (Retrieval-Augmented Generation), recommendation systems, and document retrieval**.

---

### How Embeddings Work

```text
Text
   ↓
Embedding Model
   ↓
Vector (Numbers)
   ↓
Vector Database
   ↓
Similarity Search
   ↓
LLM
```

---

### Example

Text:

```text
"I love Python"
```

Embedding:

```text
[0.21, -0.45, 0.78, ...]
```

Another sentence:

```text
"I enjoy Python programming"
```

Its embedding will be **close** to the first one because both have similar meanings.

---

### Uses of Embeddings

* **Semantic Search** – Find documents with similar meaning.
* **RAG** – Retrieve relevant documents before sending them to the LLM.
* **Recommendation Systems** – Recommend similar products or content.
* **Document Clustering** – Group similar documents together.
* **Duplicate Detection** – Identify similar or duplicate content.

---

### Real-world Example

User asks:

```text
"How can I learn Python?"
```

Instead of searching for the exact words, the system finds documents like:

* "Best way to study Python"
* "Python learning roadmap"

because their **embeddings are semantically similar**.

---

### Short interview answer (30 seconds):

> Embeddings are numerical vector representations of data that capture its semantic meaning. They are used in Generative AI for tasks such as semantic search, RAG, recommendation systems, and similarity matching by enabling the model to find related information based on meaning rather than exact keywords.


9. Define fine-tuning in the context of language models ?

ans. **Interview Answer:**

**Fine-tuning** is the process of **taking a pre-trained Large Language Model (LLM) and training it further on a smaller, domain-specific dataset** to improve its performance for a specific task or application.

Instead of building a model from scratch, fine-tuning **adapts the existing knowledge** of the LLM to a particular domain, such as healthcare, finance, or legal services.

---

### How Fine-tuning Works

```text
Pre-trained LLM
       ↓
Domain-Specific Data
       ↓
Fine-tuning
       ↓
Customized LLM
```

---

### Example

A general LLM can answer general questions.

After fine-tuning on:

* **Medical data** → Medical chatbot
* **Legal documents** → Legal assistant
* **Company support tickets** → Customer support chatbot

The model provides more accurate domain-specific responses.

---

### Why is Fine-tuning important?

* Improves domain-specific accuracy
* Learns business-specific terminology
* Produces more relevant responses
* Adapts the model for specialized tasks

---

### Fine-tuning vs RAG

| Fine-tuning                       | RAG                                        |
| --------------------------------- | ------------------------------------------ |
| Updates the model's parameters    | Retrieves external knowledge at runtime    |
| Requires retraining               | No retraining required                     |
| Best for domain-specific behavior | Best for up-to-date or private information |
| More time and cost                | Faster and easier to update                |

---

### **Short interview answer (30 seconds):**

> **Fine-tuning** is the process of training a pre-trained LLM on a smaller, domain-specific dataset to improve its performance for a particular task. It customizes the model by updating its parameters, enabling it to provide more accurate and relevant responses for specific business or industry use cases.


10 . What is the difference between GPT and BERT models?
ans. **GPT** and **BERT** are both Transformer-based language models, but they are designed for different purposes.

* **GPT (Generative Pre-trained Transformer)** is mainly used for **text generation**.
* **BERT (Bidirectional Encoder Representations from Transformers)** is mainly used for **understanding text**.

---

### Difference between GPT and BERT

| GPT                                           | BERT                                                |
| --------------------------------------------- | --------------------------------------------------- |
| Decoder-only Transformer                      | Encoder-only Transformer                            |
| Reads text left to right                      | Reads text in both directions (bidirectional)       |
| Best for text generation                      | Best for text understanding                         |
| Predicts the next token                       | Predicts masked words                               |
| Used for chatbots, content generation, coding | Used for sentiment analysis, classification, search |

---

### Example

**GPT:**

```text
Input:
"Once upon a time..."

Output:
"...there lived a king who ruled wisely."
```

GPT generates the next words.

**BERT:**

```text
Input:
"The capital of France is [MASK]."

Output:
Paris
```

BERT predicts the missing word using both the left and right context.

---

### Applications

**GPT**

* ChatGPT
* Content generation
* Code generation
* Summarization
* Translation

**BERT**

* Search engines
* Sentiment analysis
* Text classification
* Named Entity Recognition (NER)
* Question answering

---

### Short interview answer (30 seconds):

> GPT is a **decoder-based Transformer** designed for generating text by predicting the next token, making it ideal for chatbots and content generation. BERT is an **encoder-based Transformer** that understands text bidirectionally, making it better for tasks like text classification, sentiment analysis, and search.

11.Explain the concept of attention mechanism in transformers?
ans.

The **Attention Mechanism** is the core component of the **Transformer architecture**. It enables the model to **focus on the most relevant words in a sentence** when understanding or generating text.

Instead of treating every word equally, attention assigns **higher importance (weights)** to the words that are most relevant to the current token.

---

### Example

Sentence:

```text
"The animal didn't cross the road because it was tired."
```

When processing **"it"**, the model pays more attention to **"animal"** than **"road"**, understanding that **"it" refers to "animal"**.

---

### How Attention Works

```text
Input Sentence
      ↓
Tokens
      ↓
Embeddings
      ↓
Attention Scores
      ↓
Important Words Get Higher Weights
      ↓
Better Understanding
```

---

### Types of Attention

1. **Self-Attention**

   * A word attends to other words in the same sentence.
   * Used inside Transformer models.

2. **Cross-Attention**

   * Used in encoder-decoder models.
   * Decoder attends to the encoder's output.

---

### Why is Attention Important?

* Understands context better.
* Captures long-range dependencies.
* Processes text in parallel.
* Improves translation, summarization, and question answering.
* Forms the foundation of modern LLMs.

---

### Example

Sentence:

```text
"I deposited money in the bank."
```

The word **"bank"** refers to a **financial institution**.

Sentence:

```text
"I sat on the bank of the river."
```

The word **"bank"** now refers to the **side of a river**.

Attention helps the model determine the correct meaning from the surrounding words.

---

### Short interview answer (30 seconds):

> The attention mechanism allows a Transformer to focus on the most relevant words in a sentence by assigning different importance to each token. This helps the model understand context, capture long-range relationships, and generate more accurate responses, making it the key innovation behind modern LLMs like GPT and BERT.

12. Define autoregressive language modeling?

ans.  **Autoregressive Language Modeling** is a technique where a language model **predicts the next token (word) based on all the previous tokens** in a sequence.

The model generates text **one token at a time**, using each newly generated token as input for predicting the next one.

---

### How it works

```text id="pdhn57"
Input:
"I love"

      ↓

Predict:
"Python"

      ↓

New Input:
"I love Python"

      ↓

Predict:
"programming"

      ↓

Output:
"I love Python programming"
```

---

### Key Characteristics

* Predicts **one token at a time**
* Uses **previous context only** (left-to-right)
* Generates coherent and natural text
* Foundation of GPT-style models

---

### Example

Prompt:

```text id="xcvu1z"
"The weather today is"
```

Model generates:

```text id="uvm0l1"
"The weather today is sunny and pleasant."
```

Each new word is predicted based on the words generated before it.

---

### Where is it used?

* ChatGPT
* Text generation
* Chatbots
* Code generation
* Story writing
* Content creation

---

### Short interview answer (30 seconds):

> Autoregressive language modeling is a technique where the model predicts the next token using all previously generated tokens. It generates text sequentially, one token at a time, and is the approach used by GPT models for tasks like text generation and conversation.

13. What is the purpose of positional encoding in transformers?

ans.
**Positional Encoding** is a technique used in **Transformer models** to provide information about the **position or order of words** in a sentence.

Since Transformers process all tokens **in parallel**, they do not inherently know the sequence of words. Positional encoding adds this positional information so the model can understand word order.

---

### Why is it needed?

Without positional encoding:

```text
"I love Python"
```

and

```text
"Python love I"
```

would appear as the same set of words to the Transformer.

Positional encoding helps the model distinguish between these two sentences by encoding the position of each token.

---

### How it works

```text id="8q9m9q"
Input Sentence
      ↓
Tokenization
      ↓
Embeddings
      ↓
+ Positional Encoding
      ↓
Transformer
      ↓
Output
```

Each token embedding is combined with a positional encoding before being passed into the Transformer.

---

### Example

Sentence:

```text id="e5v81q"
"I love Python"
```

Position information:

```text id="eqmzlg"
I        → Position 1
love     → Position 2
Python   → Position 3
```

The model uses these positions to understand the sentence structure.

---

### Why is it important?

* Preserves word order
* Improves context understanding
* Helps distinguish sentences with the same words but different sequences
* Essential for accurate language understanding and generation

---

### Short interview answer (30 seconds):

> Positional encoding provides information about the order of tokens in a sentence. Since Transformers process all tokens simultaneously, positional encoding helps the model understand the sequence of words, which is essential for capturing the correct meaning and context.

14. What is the difference between encoder-only and decoder-only architectures?
ans. Interview Answer:

Encoder-only and Decoder-only are two Transformer architectures designed for different tasks.

Encoder-only models (like BERT) are mainly used for understanding text, while Decoder-only models (like GPT) are mainly used for generating text.

Difference between Encoder-only and Decoder-only

| Encoder-only                                        | Decoder-only                                  |
| --------------------------------------------------- | --------------------------------------------- |
| Used for understanding text                         | Used for generating text                      |
| Reads text bidirectionally                          | Reads text left-to-right                      |
| Uses the Transformer Encoder                        | Uses the Transformer Decoder                  |
| Best for classification, search, sentiment analysis | Best for chatbots, content generation, coding |
| Can see both past and future words                  | Can see only previous words                   |
| Example: BERT                                       | Example: GPT                                  |

### Encoder-only (BERT)

Text Understanding

Input:

“The capital of France is [MASK].”

Output:

Paris

The model looks at both left and right context to predict the missing word.

### Decoder-only (GPT)

Text Generation

Input:

“Once upon a time…”

Output:

“…there lived a king.”

The model generates text one token at a time using previous words only.

When to use which?

Encoder-only

* Text classification

* Sentiment analysis

* Search

* Named Entity Recognition

* Question answering

Decoder-only

* Chatbots

* Content generation

* Code generation

* Summarization

* Translation

Short interview answer (30 seconds)

Encoder-only architectures, such as BERT, are designed for understanding text using bidirectional context, making them suitable for tasks like classification and search. Decoder-only architectures, such as GPT, generate text left-to-right by predicting the next token, making them ideal for chatbots, content generation, and coding assistants.

15. Explain the concept of few-shot learning?
ans. 

**Few-shot learning** is a prompting technique where the model is given **a few example input-output pairs** before the actual question. These examples help the model understand the expected pattern or format and produce more accurate responses.

Unlike fine-tuning, **few-shot learning does not retrain the model**—it only guides the model through examples in the prompt.

---

### Example

Prompt:

```text
Translate English to French.

English: Hello
French: Bonjour

English: Thank you
French: Merci

English: Good Morning
French:
```

Output:

```text
Bonjour
```

The model learns the pattern from the provided examples and generates the correct translation.

---

### Types of Prompting

* **Zero-shot** → No examples provided.
* **One-shot** → One example provided.
* **Few-shot** → Two or more examples provided.

---

### Why is Few-shot Learning important?

* Improves response accuracy
* Helps the model understand the desired format
* Reduces ambiguity
* Useful when prompts require consistent output
* No additional model training required

---

### Real-world applications

* Text classification
* Information extraction
* Sentiment analysis
* Data formatting
* Question answering

---

### Short interview answer (30 seconds):

> Few-shot learning is a prompting technique where a few example input-output pairs are provided to the LLM before the actual query. The examples help the model understand the required task and output format, improving accuracy without retraining the model.

16. What is the role of pre-training in language models?
ans. **Pre-training** is the **first stage of training a Large Language Model (LLM)**, where it learns language patterns, grammar, facts, and context from **massive amounts of unlabeled text data**.

During pre-training, the model learns general language understanding by predicting the next word/token (or masked words, depending on the model), creating a strong foundation for many downstream tasks.

---

### How Pre-training Works

```text
Large Text Dataset
       ↓
Pre-training
       ↓
Learns:
• Grammar
• Vocabulary
• Context
• Language Patterns
• World Knowledge
       ↓
Pre-trained LLM
```

---

### Example

The model sees:

```text
"I love playing ____."
```

It learns to predict:

```text
"cricket"
```

By repeating this process billions of times, it learns language patterns.

---

### Why is Pre-training Important?

* Learns general language understanding
* Reduces the need to train from scratch
* Enables transfer learning
* Improves performance on multiple NLP tasks
* Provides the foundation for fine-tuning and prompting

---

### Pre-training vs Fine-tuning

| Pre-training                      | Fine-tuning                               |
| --------------------------------- | ----------------------------------------- |
| Uses massive unlabeled data       | Uses smaller labeled/domain-specific data |
| Learns general language knowledge | Learns task-specific knowledge            |
| Done once                         | Done for a specific application           |
| Computationally expensive         | Less expensive than pre-training          |

---

### Short interview answer (30 seconds):

> Pre-training is the initial phase where an LLM learns language patterns, grammar, context, and general knowledge from massive amounts of unlabeled text data. It creates a strong foundation that allows the model to be fine-tuned or prompted for specific tasks like question answering, summarization, and code generation.



Summary
These 15 fundamental concepts form the foundation of Generative AI. Understanding these concepts deeply will help you excel in GenAI interviews and build better AI applications.

Key Takeaways:

Generative AI creates new content vs. traditional AI's classification focus
LLMs are powerful but require understanding of their architecture
Transformers revolutionized NLP with attention mechanisms
Prompt engineering is crucial for practical applications
Pre-training provides the foundation for all downstream tasks
Next Steps:

Practice implementing these concepts
Experiment with different models and techniques
Build projects that demonstrate your understanding
Stay updated with the latest developments in the field






















