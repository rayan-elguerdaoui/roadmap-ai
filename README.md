
---

# 1️⃣ LLM (Large Language Models)

### What is a Large Language Model?

An **LLM** is a neural network trained on massive text data to **predict the next word in a sentence**.

Examples:

* ChatGPT
* GPT‑4
* LLaMA

They can:

* answer questions
* write code
* summarize text
* translate languages

---

### How are LLMs trained?

Training happens in **3 main stages**:

1. **Pretraining**

   * Model reads huge internet datasets
   * Learns grammar, facts, patterns

2. **Fine-tuning**

   * Trained on curated datasets to behave better

3. **Alignment**

   * Uses techniques like **RLHF** to make answers safer and useful.

---

### Prompt Engineering

The skill of **writing prompts that guide the model to produce better outputs**.

Example:

Bad prompt

> explain docker

Better prompt

> Explain Docker like I'm a backend developer and include examples.

---

### Zero-Shot vs Few-Shot Prompting

**Zero-shot**
You give **no examples**.

Example:

> Translate to French: Hello

**Few-shot**
You give examples first.

Example:

English → French
Hello → Bonjour
Goodbye → Au revoir

Now translate:
Thank you →

---

### Temperature in LLMs

Temperature controls **randomness of output**.

Low temperature (0.2)

* deterministic
* factual

High temperature (0.9)

* creative
* more random

---

### Hallucination

When an LLM **makes up information that sounds correct but is false**.

Example:

> inventing fake research papers or citations.

This is why **RAG exists**.

---

### Instruction Tuning

Training the model on **instruction-response datasets**.

Example dataset:

Instruction:

> Summarize this text

Response:

> Short summary

---

### RLHF

**Reinforcement Learning with Human Feedback**

Steps:

1. Humans rank model answers
2. Reward model learns preferences
3. Model improves alignment.

---

### Context Window

How much text the model can read at once.

Example:

Small context
→ 4k tokens

Large context
→ 128k tokens

Large context = can read **long documents or codebases**.

---

### Embeddings

Embeddings convert text → **vectors (numbers)**.

Example:

```
"cat" → [0.25, -0.11, 0.83 ...]
```

Used for:

* semantic search
* RAG
* clustering

---

# 2️⃣ RAG (Retrieval Augmented Generation)

RAG = **LLM + external knowledge retrieval**.

Instead of relying on training data, the model **searches documents first**.

Example:
User question → search docs → feed to LLM → answer.

---

### What problem does RAG solve?

1️⃣ hallucination
2️⃣ outdated knowledge
3️⃣ private company data

Example:

Company chatbot uses **internal docs**.

---

### Vector Database

Stores embeddings to enable **semantic search**.

Popular ones:

* Pinecone
* Weaviate
* Milvus
* Chroma

---

### Chunking

Splitting documents into **small pieces before embedding**.

Example:

PDF → split into **500 token chunks**.

---

### Semantic Search

Search based on **meaning**, not keywords.

Example:

Search:

> "How to reduce server latency"

Finds:

> "Techniques to optimize API response time"

---

### How Retrieval Works

Pipeline:

1️⃣ User query
2️⃣ Convert query → embedding
3️⃣ Search vector DB
4️⃣ Retrieve top chunks
5️⃣ Send to LLM

---

### Improve RAG Accuracy

Methods:

* better chunking
* hybrid search (keyword + vector)
* reranking models
* metadata filtering
* prompt optimization

---

# 3️⃣ System Design & Production AI

This is **ML engineering / AI infrastructure**.

---

### Deploying ML models

Common ways:

* REST APIs
* Docker containers
* Kubernetes clusters
* cloud inference

Tools:

* Docker
* Kubernetes
* TensorFlow Serving
* TorchServe

---

### Model Monitoring

Track:

* latency
* error rate
* model accuracy
* drift

Tools:

* Prometheus
* Grafana

---

### Model Drift

**Data drift**
input distribution changes.

Example:
Model trained on 2022 data.

Now user behavior changed.

**Model drift**
model accuracy drops.

---

### A/B Testing

Compare two models.

Example:

50% users → model A
50% users → model B

Measure:

* click rate
* accuracy
* engagement

---

# 4️⃣ ML & Deep Learning Fundamentals

These are the **core ML concepts**.

---

### Supervised Learning

Training with labeled data.

Example:

images → label = cat/dog

---

### Unsupervised Learning

No labels.

Example:

customer segmentation.

---

### Reinforcement Learning

Agent learns via **rewards and penalties**.

Example:

AlphaGo.

---

### Overfitting

Model memorizes training data.

Bad generalization.

---

### Underfitting

Model too simple → can't learn patterns.

---

### Bias-Variance Tradeoff

Bias → model too simple
Variance → model too complex

Goal = **balance both**.

---

### Dataset Splits

Training set → learn
Validation set → tune model
Test set → final evaluation

---

### Gradient Descent

Optimization algorithm used to **minimize loss**.

Variants:

* SGD
* Adam
* RMSProp

---

### Backpropagation

Algorithm that **computes gradients for neural networks**.

Used to update weights.

---
