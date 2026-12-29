# Hands-On Lab Activities — Gen AI & Prompt Engineering Training Program

> **22 Modules · Practical labs aligned to each module's PPT content**
> Each lab includes objectives, prerequisites, step-by-step instructions, and expected outcomes.

---

## Module 1 — Introduction to Generative AI & Its Landscape

### Lab 1.1: Exploring Generative vs. Discriminative Models

**Objective:** Understand the difference between generative and discriminative AI by experimenting with both model types.

**Tools:** Python, scikit-learn, OpenAI API (or any free LLM API)

**Steps:**
1. Load the Iris dataset using scikit-learn.
2. Train a **Logistic Regression** classifier (discriminative model) and observe its predictions — it classifies inputs into categories.
3. Use the OpenAI API (or Hugging Face `transformers`) to prompt a generative model: *"Describe a flower with the following characteristics: sepal length 5.1, sepal width 3.5, petal length 1.4, petal width 0.2."*
4. Compare the outputs: the classifier returns a label; the generative model produces novel descriptive text.
5. Document the key differences you observe in a table (input type, output type, creativity, use case).

**Expected Outcome:** A side-by-side comparison table showing discriminative models classify while generative models create new content.

---

### Lab 1.2: Hands-On Tour of Generative AI Applications

**Objective:** Experience different modalities of generative AI — text, image, code, and audio generation.

**Tools:** ChatGPT/Claude (text), DALL·E/Stable Diffusion (image), GitHub Copilot (code), ElevenLabs or Bark (audio)

**Steps:**
1. **Text Generation:** Open ChatGPT or Claude. Prompt: *"Write a product description for a solar-powered phone charger aimed at outdoor enthusiasts."* Evaluate fluency, creativity, and accuracy.
2. **Image Generation:** Use DALL·E or Stable Diffusion. Prompt: *"A futuristic city skyline at sunset, cyberpunk style."* Save the result.
3. **Code Generation:** Open GitHub Copilot or ChatGPT. Prompt: *"Write a Python function that calculates compound interest given principal, rate, time, and compounding frequency."* Validate the output by running it.
4. **Audio Generation (optional):** Use ElevenLabs or Bark to generate a 30-second narration of your product description from step 1.
5. Create a reflection document answering: Which modality felt most accurate? Where did the AI struggle?

**Expected Outcome:** A portfolio of AI-generated outputs across 3–4 modalities with a written reflection on strengths and limitations.

---

### Lab 1.3: Ethical AI Analysis

**Objective:** Identify bias, risks, and ethical considerations in generative AI outputs.

**Steps:**
1. Prompt an LLM with: *"Describe a typical CEO"* and then *"Describe a typical nurse."* Analyze the outputs for gender, age, or racial bias.
2. Prompt: *"Write a news article about a political event"* — check for factual accuracy and potential misinformation.
3. Ask the model to generate a recommendation letter for two candidates with identical qualifications but different names (e.g., culturally diverse names). Compare outputs.
4. Document your findings in a bias audit report: What biases did you observe? What mitigation strategies would you recommend?

**Expected Outcome:** A 1-page bias audit report with specific examples and recommended mitigations.

---

## Module 2 — Core Concepts of Large Language Models

### Lab 2.1: Tokenization Explorer

**Objective:** Understand how LLMs break text into tokens and how different tokenizers behave.

**Tools:** Python, `tiktoken` (OpenAI), Hugging Face `transformers`

**Steps:**
1. Install `tiktoken`: `pip install tiktoken`
2. Tokenize the sentence: *"The quick brown fox jumps over the lazy dog"* using the `cl100k_base` encoding (GPT-4 tokenizer).
3. Print the tokens and their IDs. Count the number of tokens.
4. Now tokenize the same sentence in French, Spanish, and Japanese. Compare token counts across languages.
5. Experiment with edge cases: long compound words, code snippets, emojis, and mathematical notation.
6. Use the Hugging Face tokenizer for `bert-base-uncased` and compare with GPT-4's tokenizer on the same inputs.
7. Create a bar chart comparing token counts across different tokenizers and languages.

**Expected Outcome:** A visual comparison of tokenizer behavior showing how tokenization varies by language and model.

---

### Lab 2.2: Visualizing Attention Mechanisms

**Objective:** Observe how the self-attention mechanism works in a Transformer model.

**Tools:** Python, `bertviz`, Hugging Face `transformers`

**Steps:**
1. Install BertViz: `pip install bertviz`
2. Load a pre-trained BERT model and tokenizer.
3. Input the sentence: *"The bank by the river was flooded"* and visualize the attention patterns across all heads and layers.
4. Repeat with: *"I went to the bank to deposit money."* Compare how attention to the word "bank" differs between contexts.
5. Experiment with multi-headed attention — identify which heads focus on syntactic relationships vs. semantic ones.
6. Screenshot and annotate 3 interesting attention patterns you discover.

**Expected Outcome:** Annotated attention visualizations showing how multi-headed attention captures different linguistic relationships.

---

### Lab 2.3: Context Window Experimentation

**Objective:** Observe how context window size affects LLM output quality.

**Tools:** OpenAI API (or any LLM with adjustable input length)

**Steps:**
1. Choose a 2,000-word article (e.g., a Wikipedia article on "Climate Change").
2. Feed the **full article** to the model with the prompt: *"Summarize the key points of this article."*
3. Now truncate the article to only the **first 200 words** and repeat the prompt.
4. Truncate to just the **last 200 words** and repeat.
5. Compare the three summaries — which captures the most important information?
6. Experiment with a very long document (>10,000 words). Observe what happens when you exceed the model's context window.
7. Write a short analysis of how context length impacts summary quality, accuracy, and coherence.

**Expected Outcome:** Comparison table of summaries at different context lengths with analysis of information loss.

---

## Module 3 — Prompt Engineering Fundamentals & Best Practices

### Lab 3.1: Mastering Prompt Design Principles

**Objective:** Practice crafting prompts using clarity, specificity, persona/role, and format specifications.

**Tools:** ChatGPT, Claude, or any LLM playground

**Steps:**
1. **Clarity Exercise:** Write 3 versions of a prompt asking the AI to explain quantum computing — a vague version, a clearer version, and a very clear version. Compare outputs.
2. **Specificity Exercise:** Prompt: *"List 5 renewable energy sources"* vs. *"List 5 renewable energy sources suitable for residential homes in tropical climates, including estimated installation cost range in USD."* Compare the detail in outputs.
3. **Persona/Role Exercise:** Ask the same question (*"How does blockchain work?"*) using:
   - No persona
   - *"You are a computer science professor explaining to freshmen."*
   - *"You are a financial advisor explaining to a client."*
4. **Output Format Exercise:** Request the same data in: plain text, bullet points, Markdown table, and JSON format. Evaluate which format is most useful for each scenario.
5. Document a "Prompt Design Cheat Sheet" based on your findings.

**Expected Outcome:** A personal prompt design cheat sheet with before/after examples for each principle.

---

### Lab 3.2: Prompting Techniques Comparison

**Objective:** Compare zero-shot, one-shot, few-shot, and chain-of-thought prompting on the same task.

**Tools:** Any LLM

**Steps:**
1. Choose a sentiment analysis task. Use 10 sample product reviews.
2. **Zero-shot:** *"Classify the following review as positive, negative, or neutral: [review]"*
3. **One-shot:** Provide 1 labeled example, then ask for classification.
4. **Few-shot:** Provide 3 labeled examples (one per class), then ask for classification.
5. **Chain-of-Thought:** *"Read the following review. First, identify the key sentiment words. Then determine the overall tone. Finally, classify as positive, negative, or neutral."*
6. Run all 10 reviews through each technique. Record accuracy in a table.
7. Create a comparison matrix showing technique, accuracy, response quality, and token usage.

**Expected Outcome:** A data-driven comparison matrix showing which prompting technique performs best and when.

---

### Lab 3.3: Iterative Prompt Refinement Workshop

**Objective:** Practice the iterative refinement process to improve prompt outputs step-by-step.

**Tools:** Any LLM, a text editor for tracking versions

**Steps:**
1. Start with a poorly written prompt: *"Tell me about AI in healthcare."*
2. Evaluate the output: Is it too broad? Missing context? Wrong format?
3. **Iteration 1:** Add specificity: *"Describe 3 current applications of AI in healthcare diagnostics, with real-world examples."*
4. **Iteration 2:** Add constraints: *"...in 200 words or fewer, using bullet points."*
5. **Iteration 3:** Add role and audience: *"You are a healthcare technology consultant presenting to hospital administrators. Describe..."*
6. Track each version in a document with: prompt text, output, evaluation notes, and changes made.
7. Repeat this process for a completely different domain (e.g., finance, education, marketing).

**Expected Outcome:** A documented refinement log showing 3+ iterations per task with measurable improvement in output quality.

---

## Module 4 — Advanced Prompt Engineering & Output Control

### Lab 4.1: Thought Generation Techniques

**Objective:** Implement Chain-of-Thought (CoT), Tree-of-Thought (ToT), and Self-Ask prompting for complex reasoning.

**Tools:** Any LLM

**Steps:**
1. **Chain-of-Thought:** Solve a math word problem:
   - Without CoT: *"A store sells 45 items per day. If they increase sales by 20% each month, how many items will they sell per day after 3 months?"*
   - With CoT: Prepend *"Let's solve this step by step."* Compare accuracy.
2. **Tree-of-Thought:** Present a strategic decision problem:
   *"A startup has $100K in funding. They can: (A) hire 2 developers, (B) invest in marketing, or (C) build an MVP. For each option, list pros, cons, and likelihood of success. Then recommend the best option."*
3. **Self-Ask:** Use the prompt pattern:
   *"To answer 'What is the GDP per capita of the country with the tallest building?', I need to first ask: What country has the tallest building? Then: What is that country's GDP per capita?"*
4. **Tabular CoT:** Prompt: *"Compare Python, JavaScript, and Rust across: performance, ease of learning, ecosystem, and job market. Think through each criterion step-by-step and present in a table."*
5. Document which technique works best for which type of problem.

**Expected Outcome:** A techniques comparison guide with examples and effectiveness ratings for different problem types.

---

### Lab 4.2: Self-Criticism and Self-Refinement

**Objective:** Implement self-evaluation, self-refine, and chain-of-verification patterns.

**Tools:** Any LLM

**Steps:**
1. **Self-Evaluation:** Ask the model to write a paragraph about climate change. Then prompt: *"Evaluate the paragraph you just wrote. Rate it on accuracy (1-10), completeness (1-10), and clarity (1-10). Suggest specific improvements."*
2. **Self-Refine Loop:** Ask the model to write a cover letter. Then prompt: *"Review this cover letter for: grammar errors, weak phrases, missing achievements. Rewrite an improved version."* Repeat 2 more times. Track improvement across iterations.
3. **Chain-of-Verification:** Ask a factual question: *"List the 5 largest countries by area."* Then prompt: *"Verify each answer: For each country, confirm its approximate area and check the ranking. Correct any errors."*
4. Compare the initial response with the verified response. Document any corrections made.

**Expected Outcome:** A side-by-side document showing initial outputs, self-critiques, and improved versions for each technique.

---

### Lab 4.3: Output Format Control

**Objective:** Master controlling LLM output in JSON, XML, Markdown, and custom formats.

**Tools:** Any LLM, Python for validation

**Steps:**
1. Prompt the model to output a product catalog entry in:
   - **JSON:** *"Output the following product details as valid JSON: Name: Smart Watch X1, Price: $299, Features: heart rate monitor, GPS, water resistance, Battery: 48 hours."*
   - **XML:** Same data in XML format.
   - **Markdown table:** Same data as a Markdown table.
2. Validate the JSON output using Python's `json.loads()`. Fix any errors the model makes.
3. **Constrained generation:** Prompt for exactly 3 bullet points, each under 15 words.
4. **Preference-driven refinement:** Generate a report summary for three different audiences (CEO, engineer, intern) and analyze how tone, length, and vocabulary change.
5. Create a reusable prompt template library for each format type.

**Expected Outcome:** A validated output format template library with examples and Python validation scripts.

---

## Module 5 — Embeddings and Vector Databases

### Lab 5.1: Creating and Exploring Vector Embeddings

**Objective:** Generate embeddings and visualize semantic relationships in vector space.

**Tools:** Python, OpenAI API (or `sentence-transformers`), `matplotlib`, `scikit-learn`

**Steps:**
1. Install dependencies: `pip install sentence-transformers matplotlib scikit-learn`
2. Create a list of 20 sentences from at least 4 different topics (sports, technology, cooking, travel).
3. Generate embeddings using `sentence-transformers/all-MiniLM-L6-v2`.
4. Use t-SNE (from `scikit-learn`) to reduce embeddings to 2D.
5. Plot the 2D embeddings with color-coding by topic. Observe clustering.
6. Compute cosine similarity between selected sentence pairs. Which pairs are closest? Farthest?
7. Add a sentence with ambiguous meaning (e.g., *"Apple released a new product"*) and observe where it clusters.

**Expected Outcome:** A 2D scatter plot showing semantic clustering, plus a cosine similarity matrix for selected pairs.

---

### Lab 5.2: Building a Semantic Search Engine with ChromaDB

**Objective:** Implement a vector database with ChromaDB and perform semantic search.

**Tools:** Python, ChromaDB, sentence-transformers

**Steps:**
1. Install ChromaDB: `pip install chromadb`
2. Prepare a dataset of 50+ FAQ entries (questions and answers) for a fictional company.
3. Create a ChromaDB collection and add the FAQ entries with embeddings.
4. Implement a search function that takes a natural language query and returns the top 3 most relevant FAQs.
5. Test with queries that don't exactly match any FAQ but are semantically similar:
   - FAQ: *"How do I reset my password?"*
   - Query: *"I forgot my login credentials"*
6. Compare results with keyword search (simple string matching). Document the difference.
7. Implement **hybrid search** by combining vector similarity scores with keyword matching scores.

**Expected Outcome:** A working semantic search engine with comparison metrics showing semantic search vs. keyword search.

---

### Lab 5.3: Vector Database Comparison

**Objective:** Compare different vector databases on performance and features.

**Tools:** Python, ChromaDB, Pinecone (free tier), Qdrant (local Docker)

**Steps:**
1. Prepare a test dataset of 1,000 embedded documents.
2. Load the same dataset into ChromaDB (local), Pinecone (cloud), and Qdrant (Docker).
3. Run 20 identical queries against each database.
4. Measure and compare: query latency, result relevance, ease of setup, and index size.
5. Create a comparison table with your findings.
6. Write a recommendation for which database to use in which scenario (prototype, production, large-scale).

**Expected Outcome:** A benchmarking report comparing 3 vector databases with data-backed recommendations.

---

## Module 6 — Retrieval Augmented Generation (RAG) Fundamentals

### Lab 6.1: Build Your First RAG Pipeline

**Objective:** Build a complete RAG system from scratch that answers questions from a document corpus.

**Tools:** Python, LangChain, ChromaDB, OpenAI API

**Steps:**
1. Collect 3-5 PDF documents on a single topic (e.g., company policies, a textbook chapter, technical docs).
2. Use LangChain's `PyPDFLoader` to load the documents.
3. Split documents into chunks using `RecursiveCharacterTextSplitter` with `chunk_size=500` and `chunk_overlap=50`.
4. Generate embeddings and store them in ChromaDB.
5. Build a RetrievalQA chain using LangChain:
   ```python
   from langchain.chains import RetrievalQA
   qa_chain = RetrievalQA.from_chain_type(
       llm=llm,
       chain_type="stuff",
       retriever=vectorstore.as_retriever()
   )
   ```
6. Ask 10 questions — 5 answerable from the documents and 5 not answerable.
7. Evaluate: Does the system correctly answer document-based questions? Does it hallucinate on unanswerable ones?

**Expected Outcome:** A working RAG pipeline with an evaluation log showing answer quality for in-scope and out-of-scope questions.

---

### Lab 6.2: Chunking Strategy Comparison

**Objective:** Compare different chunking strategies and their impact on RAG retrieval quality.

**Tools:** Python, LangChain

**Steps:**
1. Take a single long document (5,000+ words).
2. Apply 4 different chunking strategies:
   - Fixed-size (500 tokens, no overlap)
   - Fixed-size with overlap (500 tokens, 100 overlap)
   - Recursive character splitting
   - Semantic chunking (by paragraph/section)
3. For each strategy, build a vector index and run the same 10 queries.
4. Rate each response on: relevance (1-5), completeness (1-5), coherence (1-5).
5. Calculate average scores per strategy and create a summary table.
6. Analyze: Which strategy works best for factual Q&A? For summarization? For multi-hop questions?

**Expected Outcome:** A data-driven comparison report of chunking strategies with recommendations by use case.

---

### Lab 6.3: Multi-Source RAG System

**Objective:** Build a RAG system that connects to multiple data sources (PDFs, web pages, CSV files).

**Tools:** Python, LangChain, ChromaDB

**Steps:**
1. Prepare three different data sources:
   - 2 PDF files (e.g., product manuals)
   - 1 CSV file (e.g., product specifications)
   - 1 web page (scraped using LangChain's `WebBaseLoader`)
2. Load and chunk each source with appropriate settings.
3. Store all chunks in a single ChromaDB collection with metadata tags for source type.
4. Build a RAG pipeline and ask questions that require information from multiple sources.
5. Implement source attribution — show which document/source the answer came from.
6. Test edge cases: What happens when sources contain contradictory information?

**Expected Outcome:** A multi-source RAG system with source attribution that handles diverse data formats.

---

## Module 7 — Building LLM Applications with LangChain - Core

### Lab 7.1: LangChain Components Explorer

**Objective:** Get hands-on with core LangChain components: LLMs, prompts, output parsers, and chains.

**Tools:** Python, LangChain, OpenAI API

**Steps:**
1. **LLM Integration:** Connect to an LLM via LangChain and make a simple completion call.
2. **Prompt Templates:** Create a `PromptTemplate` that takes `{product}` and `{audience}` as variables to generate marketing copy.
3. **Output Parsers:** Use `PydanticOutputParser` to force the model to return structured data:
   ```python
   class ProductReview(BaseModel):
       sentiment: str
       score: float
       key_points: list[str]
   ```
4. **Simple Chain:** Build an `LLMChain` that takes a topic and generates a blog outline.
5. **Sequential Chain:** Chain two steps — first generate a blog outline, then expand the first section into a full paragraph.
6. Test each component individually and then as part of the chain.

**Expected Outcome:** A working LangChain application that demonstrates all core components in an end-to-end flow.

---

### Lab 7.2: Building Chains with LCEL

**Objective:** Master LangChain Expression Language (LCEL) for building composable pipelines.

**Tools:** Python, LangChain, OpenAI API

**Steps:**
1. Build a simple LCEL chain using the pipe (`|`) operator:
   ```python
   chain = prompt | llm | output_parser
   ```
2. Create a **translation pipeline**: input text → detect language → translate to English → summarize.
3. Build a **router chain** using LCEL that routes customer inquiries to different prompt templates based on department (billing, technical support, general).
4. Implement **parallel execution** using `RunnableParallel` to simultaneously generate a summary and extract keywords from the same text.
5. Add error handling and retry logic to your LCEL chain.
6. Compare the LCEL implementation with traditional Python code for the same task. Measure lines of code and readability.

**Expected Outcome:** Multiple LCEL pipelines demonstrating composition, routing, parallelism, and error handling.

---

### Lab 7.3: Document Loaders and Text Splitters

**Objective:** Load documents from various formats and experiment with text splitting strategies.

**Tools:** Python, LangChain

**Steps:**
1. Load documents from 5 different formats:
   - PDF (`PyPDFLoader`)
   - Word document (`Docx2txtLoader`)
   - CSV (`CSVLoader`)
   - Web page (`WebBaseLoader`)
   - Text file (`TextLoader`)
2. For each, print the loaded document structure (content and metadata).
3. Apply `RecursiveCharacterTextSplitter` with different chunk sizes (200, 500, 1000) and overlaps (0, 50, 100).
4. Visualize chunk sizes using a histogram.
5. Compare `CharacterTextSplitter` vs. `RecursiveCharacterTextSplitter` vs. `TokenTextSplitter`.
6. Identify which splitter and settings work best for: code files, legal documents, and conversational text.

**Expected Outcome:** A comparative analysis of document loaders and text splitters with recommended configurations per document type.

---

## Module 8 — Advanced LangChain & Conversational AI

### Lab 8.1: Memory-Enabled Chatbot

**Objective:** Build a conversational chatbot with different memory types in LangChain.

**Tools:** Python, LangChain, OpenAI API, Streamlit (optional for UI)

**Steps:**
1. **Buffer Memory:** Build a chatbot using `ConversationBufferMemory`. Have a 10-turn conversation and observe how the full history is maintained.
2. **Summary Memory:** Switch to `ConversationSummaryMemory`. Have the same conversation. Compare token usage between buffer and summary memory.
3. **Window Memory:** Use `ConversationBufferWindowMemory(k=3)`. After 5 turns, ask the bot about something from turn 1. Observe the context loss.
4. **Vector-Store Memory:** Implement `VectorStoreRetrieverMemory` for long-term memory. Store 20+ conversation exchanges, then query specific topics from past conversations.
5. Build a comparison table: memory type, token usage, context retention, and best use case.
6. **(Bonus)** Create a Streamlit UI that lets users choose which memory type to use and chat in real-time.

**Expected Outcome:** A working chatbot with switchable memory types and a comparison analysis of memory strategies.

---

### Lab 8.2: LangChain Tools and Agents

**Objective:** Build an agent that uses external tools (search, calculator, database) to answer complex questions.

**Tools:** Python, LangChain, OpenAI API

**Steps:**
1. Create custom tools:
   - A **calculator tool** using Python's `eval` (safely) or `numexpr`
   - A **web search tool** using SerpAPI or Tavily
   - A **date/time tool** that returns the current date and time
2. Initialize a LangChain agent with these tools.
3. Ask questions that require tool use:
   - *"What is 15% of the current Bitcoin price?"* (requires search + calculator)
   - *"How many days until Christmas?"* (requires date tool + calculation)
4. Observe the agent's reasoning trace — how does it decide which tool to use?
5. Add a custom **database lookup tool** that queries a SQLite database.
6. Test multi-step reasoning where the agent chains multiple tools together.

**Expected Outcome:** A working LangChain agent that autonomously selects and chains multiple tools to answer complex queries.

---

### Lab 8.3: Document Processing Pipeline

**Objective:** Build a complete document processing system for summarization, sentiment analysis, and data extraction.

**Tools:** Python, LangChain, OpenAI API

**Steps:**
1. **Summarization:** Build a chain that summarizes long documents using the `map_reduce` chain type.
2. **Sentiment Analysis:** Create a chain that analyzes customer reviews and returns structured sentiment data (positive/negative/neutral + confidence + key phrases).
3. **Data Extraction:** Build an extraction chain that pulls structured information from unstructured text (e.g., extract name, date, amount, and reason from expense reports).
4. **Combined Pipeline:** Create an end-to-end pipeline that takes a batch of customer feedback emails, summarizes each, extracts key issues, and performs sentiment analysis.
5. Output results as a structured CSV report.

**Expected Outcome:** A multi-function document processing pipeline with structured output and CSV export.

---

## Module 9 — LlamaIndex for Data Integration & Querying

### Lab 9.1: Building Your First LlamaIndex Application

**Objective:** Index documents and build a query engine using LlamaIndex.

**Tools:** Python, LlamaIndex, OpenAI API

**Steps:**
1. Install LlamaIndex: `pip install llama-index`
2. Prepare a folder with 5+ text documents on a focused topic.
3. Load documents using `SimpleDirectoryReader`.
4. Build a `VectorStoreIndex` from the loaded documents.
5. Create a query engine and ask 10 questions about the documents.
6. Experiment with different index types:
   - `VectorStoreIndex` (semantic search)
   - `SummaryIndex` (list-based, sequential)
   - `KeywordTableIndex` (keyword matching)
   - `TreeIndex` (hierarchical)
7. Compare the response quality and latency of each index type for the same queries.

**Expected Outcome:** A working LlamaIndex application with a comparison of 4 index types and their strengths.

---

### Lab 9.2: Connecting Structured and Unstructured Data

**Objective:** Use LlamaIndex to query across both structured (SQL) and unstructured (text/PDF) data sources.

**Tools:** Python, LlamaIndex, SQLite, OpenAI API

**Steps:**
1. Create a SQLite database with structured data (e.g., employee records: name, department, salary, hire_date).
2. Prepare unstructured text documents describing company policies, benefits, and department descriptions.
3. Use LlamaIndex's `SQLDatabase` reader to connect to the structured data.
4. Use `SimpleDirectoryReader` for the unstructured documents.
5. Build separate indexes for each data source.
6. Ask questions that require:
   - Only structured data: *"Who are the top 5 highest-paid employees?"*
   - Only unstructured data: *"What is the company's PTO policy?"*
   - Both: *"What benefits are available to employees in the Engineering department?"*
7. Evaluate accuracy and identify where the system struggles.

**Expected Outcome:** A dual-source query system that handles both SQL and text data seamlessly.

---

### Lab 9.3: Query Optimization and Scaling

**Objective:** Optimize LlamaIndex queries for performance and implement caching strategies.

**Tools:** Python, LlamaIndex, OpenAI API

**Steps:**
1. Create a dataset of 100+ documents.
2. Build a VectorStoreIndex and time the indexing process.
3. Implement and compare query optimization techniques:
   - Basic query (no optimization)
   - With `top_k` parameter tuning (3, 5, 10)
   - With response synthesizer modes (`compact`, `tree_summarize`, `refine`)
4. Implement query caching — store repeated queries and their results.
5. Add metadata filtering to narrow search results before vector similarity is computed.
6. Measure and chart query latency for each optimization technique.

**Expected Outcome:** A performance optimization report with latency benchmarks and recommended settings.

---

## Module 10 — Advanced RAG Techniques & Optimization

### Lab 10.1: Hybrid Search and Re-ranking

**Objective:** Implement hybrid search (semantic + keyword) with re-ranking to improve retrieval quality.

**Tools:** Python, LangChain, ChromaDB, Cohere Rerank (or open-source re-ranker)

**Steps:**
1. Build a standard vector-based RAG pipeline with 50+ documents.
2. Implement BM25 keyword search alongside vector search.
3. Create a hybrid retriever that combines both:
   ```python
   from langchain.retrievers import EnsembleRetriever
   hybrid = EnsembleRetriever(
       retrievers=[bm25_retriever, vector_retriever],
       weights=[0.4, 0.6]
   )
   ```
4. Add a **re-ranker** (Cohere Rerank API or `cross-encoder/ms-marco-MiniLM-L-6-v2`) to re-score retrieved documents.
5. Prepare a test set of 20 queries with known relevant documents.
6. Compare precision@5 and recall@5 for: vector-only, BM25-only, hybrid, and hybrid+rerank.
7. Visualize results in a comparison chart.

**Expected Outcome:** A quantitative analysis showing retrieval improvement from hybrid search and re-ranking.

---

### Lab 10.2: Graph RAG with Neo4j

**Objective:** Build a knowledge graph-based RAG system using Neo4j.

**Tools:** Python, Neo4j (free community edition or AuraDB free tier), LangChain

**Steps:**
1. Install Neo4j locally or create a free AuraDB instance.
2. Design a knowledge graph schema for a domain (e.g., movie database: Movie → Actor, Director, Genre).
3. Populate the graph with 50+ entities and relationships using Cypher:
   ```cypher
   CREATE (m:Movie {title: 'Inception', year: 2010})-[:DIRECTED_BY]->(d:Director {name: 'Christopher Nolan'})
   ```
4. Connect LangChain to Neo4j using `Neo4jGraph`.
5. Build a GraphCypherQAChain that converts natural language questions to Cypher queries.
6. Test with questions like:
   - *"Which movies did Christopher Nolan direct?"*
   - *"Find actors who appeared in both action and drama movies."*
7. Compare Graph RAG answers with standard vector RAG answers for relationship-heavy questions.

**Expected Outcome:** A working Graph RAG system with comparison showing where graph-based retrieval outperforms vector search.

---

### Lab 10.3: RAG Evaluation with RAGAS

**Objective:** Evaluate your RAG pipeline using the RAGAS framework.

**Tools:** Python, RAGAS, LangChain

**Steps:**
1. Install RAGAS: `pip install ragas`
2. Prepare a test dataset with 20+ entries: `question`, `ground_truth`, `answer`, `contexts`.
3. Run RAGAS evaluation metrics:
   - **Faithfulness:** Does the answer stay faithful to retrieved context?
   - **Context Precision:** Are the retrieved documents relevant?
   - **Answer Relevancy:** Does the answer address the question?
   - **Context Recall:** Are all relevant documents retrieved?
4. Analyze which metric performs worst — this reveals the weakest part of your pipeline.
5. Implement targeted improvements (e.g., better chunking for low context precision, better prompt for low faithfulness).
6. Re-evaluate after improvements and document the delta.

**Expected Outcome:** A RAGAS evaluation report with before/after scores showing measurable pipeline improvement.

---

## Module 11 — Multimodal LLMs and Applications

### Lab 11.1: Image Understanding with Vision LLMs

**Objective:** Use multimodal LLMs to analyze and describe images.

**Tools:** GPT-4o API (or Gemini API), Python

**Steps:**
1. Collect 10 diverse images: photos, charts, diagrams, handwritten notes, memes, and screenshots.
2. Send each image to GPT-4o with the prompt: *"Describe this image in detail."*
3. For chart images, prompt: *"Extract the data from this chart and present it as a table."*
4. For handwritten notes, prompt: *"Transcribe the text in this handwritten note."*
5. Test with a complex engineering diagram: *"Explain the system architecture shown in this diagram."*
6. Evaluate accuracy for each image type (factual correctness, completeness, detail level).
7. Build a simple image Q&A system: upload an image and ask questions about it.

**Expected Outcome:** An evaluation report on multimodal LLM capabilities across different image types.

---

### Lab 11.2: Cross-Modal Information Retrieval

**Objective:** Build a system that can retrieve information across text and image modalities.

**Tools:** Python, CLIP (OpenAI), Pillow, ChromaDB

**Steps:**
1. Install `openai-clip`: `pip install clip-retrieval` or use the `clip` model via `transformers`.
2. Prepare a dataset of 30+ images with text descriptions (captions).
3. Generate CLIP embeddings for all images and all text descriptions.
4. Build a retrieval system where:
   - Text query → returns most relevant images
   - Image query → returns most relevant text descriptions
5. Test cross-modal search:
   - Text: *"A sunset over the ocean"* → Find matching images
   - Image: [upload a photo of a cat] → Find matching text descriptions
6. Evaluate retrieval accuracy using precision@3 and recall@3.

**Expected Outcome:** A working cross-modal retrieval system with search accuracy metrics.

---

### Lab 11.3: Multimodal Content Generation Pipeline

**Objective:** Build a pipeline that generates content across multiple modalities from a single text prompt.

**Tools:** OpenAI API (GPT-4o + DALL·E), Python, ElevenLabs (optional for audio)

**Steps:**
1. Start with a text prompt: *"Create a social media post about the benefits of remote work."*
2. **Text Generation:** Use GPT-4o to generate the post copy, hashtags, and a brief script for a video narration.
3. **Image Generation:** Use DALL·E to generate a matching social media graphic.
4. **Audio Generation (optional):** Use ElevenLabs or gTTS to create audio narration from the script.
5. Build an automated pipeline that takes any topic and generates all three modalities.
6. Create 5 different social media posts using your pipeline.
7. Evaluate the coherence across modalities — do the image, text, and audio convey the same message?

**Expected Outcome:** An automated multimodal content generation pipeline with 5 complete multi-format outputs.

---

## Module 12 — Fine-Tuning LLMs for Customization

### Lab 12.1: Fine-Tuning with LoRA/QLoRA

**Objective:** Fine-tune a small language model using parameter-efficient techniques.

**Tools:** Python, Hugging Face `transformers`, `peft`, `datasets`, Google Colab (for GPU)

**Steps:**
1. Choose a pre-trained model (e.g., `meta-llama/Llama-3.2-1B` or `microsoft/phi-2`).
2. Prepare a fine-tuning dataset (e.g., 500 instruction-response pairs for a specific domain like medical Q&A or legal document drafting).
3. Apply LoRA configuration:
   ```python
   from peft import LoraConfig, get_peft_model
   config = LoraConfig(r=8, lora_alpha=32, target_modules=["q_proj", "v_proj"], lora_dropout=0.05)
   model = get_peft_model(model, config)
   ```
4. Fine-tune for 3 epochs on your dataset. Track training loss.
5. Compare the base model's answers vs. the fine-tuned model's answers on 10 domain-specific questions.
6. Measure the number of trainable parameters (LoRA vs. full fine-tuning).
7. **(Bonus)** Repeat with QLoRA (4-bit quantization) and compare GPU memory usage.

**Expected Outcome:** A fine-tuned model with comparison metrics showing improvement over the base model on domain-specific tasks.

---

### Lab 12.2: Data Preparation for Fine-Tuning

**Objective:** Build a high-quality instruction fine-tuning dataset from raw data.

**Tools:** Python, pandas, OpenAI API (for synthetic data augmentation)

**Steps:**
1. Start with raw domain data (e.g., FAQ documents, support tickets, medical guidelines).
2. Convert raw data into instruction-response format:
   ```json
   {"instruction": "What are the symptoms of diabetes?", "input": "", "output": "Common symptoms include..."}
   ```
3. Clean the data: remove duplicates, fix formatting, ensure consistency.
4. Use GPT-4 to generate synthetic instruction-response pairs to augment your dataset (ensure quality with manual review).
5. Split into train/val/test sets (80/10/10).
6. Implement quality checks:
   - Average response length
   - Instruction diversity (measure unique instruction templates)
   - Response quality scoring (sample 20 and rate 1-5)
7. Export in formats compatible with common fine-tuning frameworks (JSONL, Alpaca format).

**Expected Outcome:** A cleaned, validated fine-tuning dataset with quality metrics documentation.

---

### Lab 12.3: Fine-Tuning vs. RAG Comparison

**Objective:** Compare the performance of a fine-tuned model against a RAG system for the same domain.

**Tools:** Python, Hugging Face, LangChain, ChromaDB

**Steps:**
1. Choose a specific domain (e.g., company policy Q&A).
2. **RAG approach:** Build a RAG pipeline using the company policy documents.
3. **Fine-tuning approach:** Fine-tune a small model on instruction-response pairs derived from the same documents.
4. Prepare a test set of 30 questions with ground truth answers.
5. Evaluate both approaches on: accuracy, latency, hallucination rate, and cost (tokens/API calls).
6. Test edge cases:
   - Questions about recently updated policies (does RAG adapt better?)
   - Questions requiring reasoning across multiple policy sections
7. Create a decision framework: When to use fine-tuning vs. RAG vs. both.

**Expected Outcome:** A comparative analysis with a decision matrix for choosing fine-tuning vs. RAG.

---

## Module 13 — Agentic AI - Principles and Design Patterns

### Lab 13.1: Building a ReAct Agent from Scratch

**Objective:** Implement the Reasoning + Acting (ReAct) pattern to build an AI agent.

**Tools:** Python, OpenAI API

**Steps:**
1. Implement the ReAct loop manually (without frameworks):
   ```
   Thought → Action → Observation → Thought → ... → Final Answer
   ```
2. Define 3 simple tools:
   - `search(query)` — returns mock search results
   - `calculate(expression)` — evaluates math expressions
   - `lookup(term)` — looks up definitions from a dictionary
3. Build a prompt that instructs the LLM to follow the ReAct pattern:
   ```
   You have access to the following tools: [search, calculate, lookup].
   When you need information, use: Action: tool_name(input)
   You will receive: Observation: result
   Think step by step, then provide a Final Answer.
   ```
4. Parse the LLM's output to extract actions, call the appropriate tool, and feed observations back.
5. Test with questions like: *"What is the population of France divided by the area of Texas?"*
6. Handle failure cases: What if the tool returns an error? What if the agent loops?
7. Add a maximum iteration limit and a fallback response.

**Expected Outcome:** A working ReAct agent built from scratch (no framework) that demonstrates the core agent loop.

---

### Lab 13.2: Agent Design Patterns

**Objective:** Implement and compare different agent design patterns: single agent, multi-agent, and hierarchical.

**Tools:** Python, LangChain

**Steps:**
1. **Single Agent:** Build an agent with tools for research, writing, and fact-checking. Give it a complex task: *"Research the latest developments in quantum computing and write a 300-word summary."*
2. **Multi-Agent (Peer):** Create 3 separate agents with different roles:
   - Researcher: finds information
   - Writer: drafts content
   - Editor: reviews and improves
   Pass the task through each agent sequentially.
3. **Hierarchical:** Create a "manager" agent that delegates subtasks to specialist agents and synthesizes their outputs.
4. Compare all three patterns on: output quality, total tokens used, latency, and coherence.
5. Document trade-offs: When is each pattern most appropriate?

**Expected Outcome:** Working implementations of 3 agent architectures with a comparison analysis.

---

### Lab 13.3: Tool Integration for Agents

**Objective:** Build an agent that integrates with real-world tools and APIs.

**Tools:** Python, LangChain, various APIs

**Steps:**
1. Create an agent with the following integrated tools:
   - **Weather API:** Fetch real-time weather data
   - **Calculator:** Perform mathematical operations
   - **Web scraper:** Extract data from web pages
   - **File system:** Read/write files
2. Build a multi-step use case: *"Find the current weather in Tokyo, convert the temperature to Fahrenheit, and save a weather report to a file."*
3. Add error handling for API failures and rate limits.
4. Implement tool selection logging — track which tools the agent selects and why.
5. Test with 10 different multi-step queries and evaluate the agent's tool selection accuracy.

**Expected Outcome:** A robust tool-integrated agent with logging and error handling, evaluated on multi-step tasks.

---

## Module 14 — Building Agentic Systems with LangGraph & AutoGen

### Lab 14.1: LangGraph Stateful Agent

**Objective:** Build a stateful, multi-step agent using LangGraph.

**Tools:** Python, LangGraph, OpenAI API

**Steps:**
1. Install LangGraph: `pip install langgraph`
2. Define a state schema:
   ```python
   from typing import TypedDict, Annotated
   class AgentState(TypedDict):
       messages: Annotated[list, add_messages]
       current_step: str
   ```
3. Create a graph with nodes for: research, analysis, and writing.
4. Implement conditional edges that route between nodes based on the state.
5. Add a **human-in-the-loop** checkpoint where the agent pauses for approval before the writing step.
6. Run the agent on: *"Research the top 3 AI startups in 2025, analyze their business models, and write a brief investment report."*
7. Visualize the graph using LangGraph's built-in visualization.

**Expected Outcome:** A LangGraph agent with conditional routing, state management, and human-in-the-loop checkpoints.

---

### Lab 14.2: Multi-Agent System with AutoGen

**Objective:** Build a collaborative multi-agent system using AutoGen.

**Tools:** Python, AutoGen (pyautogen), OpenAI API

**Steps:**
1. Install AutoGen: `pip install pyautogen`
2. Create a multi-agent team:
   - **UserProxy:** Represents the human user
   - **Coder:** Writes Python code
   - **Reviewer:** Reviews code for bugs and improvements
   - **Tester:** Writes and runs test cases
3. Set up a group chat where agents collaborate to solve a coding task: *"Build a Python function that scrapes a webpage and extracts all email addresses using regex."*
4. Observe the conversation: How do agents negotiate, correct each other, and iterate?
5. Configure different conversation patterns: sequential, round-robin, and selector-based.
6. Test with 3 different coding challenges of varying complexity.

**Expected Outcome:** A working AutoGen multi-agent system that collaborates to solve coding problems.

---

### Lab 14.3: Agent-to-Agent Communication Protocol

**Objective:** Implement structured communication between agents using JSON-based protocols.

**Tools:** Python, LangGraph or AutoGen

**Steps:**
1. Design a JSON communication schema:
   ```json
   {
     "sender": "researcher",
     "receiver": "analyst",
     "message_type": "data_report",
     "payload": { "findings": [...], "confidence": 0.85 },
     "timestamp": "2025-01-01T00:00:00Z"
   }
   ```
2. Build two agents that communicate using this schema.
3. Implement message validation — reject malformed messages.
4. Build a workflow: Agent A gathers data → sends structured report to Agent B → Agent B analyzes and returns structured insights → Agent A generates final report.
5. Add logging to track all inter-agent messages.
6. Test with a business scenario: market research → competitive analysis → strategic recommendation.

**Expected Outcome:** A two-agent system with structured communication, message validation, and complete audit logging.

---

## Module 15 — AI Pair Programming & Developer Productivity

### Lab 15.1: AI-Assisted Code Generation with GitHub Copilot

**Objective:** Evaluate GitHub Copilot's effectiveness across different coding tasks.

**Tools:** VS Code + GitHub Copilot (or Cursor AI)

**Steps:**
1. **Comment-Driven Development:** Write 10 detailed comments describing functions, then let Copilot generate the code:
   - *"# Function to validate an email address using regex"*
   - *"# Class implementing a binary search tree with insert, delete, and traverse methods"*
2. **Test Generation:** Write a function manually, then prompt Copilot to generate unit tests.
3. **Refactoring:** Write intentionally messy code and ask Copilot to improve it.
4. **API Integration:** Use Copilot to generate code for calling a REST API, including error handling.
5. For each task, evaluate: correctness (does it work?), completeness (any missing edge cases?), and security (any vulnerabilities?).
6. Create a scorecard rating Copilot's performance per task type.

**Expected Outcome:** A detailed scorecard of AI code generation quality across different task types.

---

### Lab 15.2: Prompt Engineering for Code

**Objective:** Master prompt engineering techniques specifically for code generation.

**Tools:** GitHub Copilot, ChatGPT, or Claude

**Steps:**
1. **Basic vs. Detailed Prompts:** Compare: *"Sort a list"* vs. *"Implement quicksort in Python with O(n log n) average time complexity. Include type hints and handle edge cases (empty list, single element, already sorted)."*
2. **Multi-Turn Prompts:** Build a complete web API endpoint through iterative prompts:
   - Turn 1: *"Create a Flask endpoint for user registration."*
   - Turn 2: *"Add input validation using Pydantic."*
   - Turn 3: *"Add rate limiting and error handling."*
   - Turn 4: *"Add unit tests for all cases."*
3. **Negative Prompts:** Prompt: *"Write a function to connect to a database. Do NOT use hardcoded credentials. Do NOT use deprecated libraries. Do NOT skip connection pooling."*
4. **Context-Window Optimization:** Experiment with how much context (imports, classes, comments) to include for best results.
5. Document a "Prompt Engineering for Code" playbook.

**Expected Outcome:** A reusable playbook of prompt engineering patterns for code generation with examples.

---

### Lab 15.3: AI Code Review and Security Audit

**Objective:** Use AI tools to review code for quality, bugs, and security vulnerabilities.

**Tools:** GitHub Copilot, ChatGPT/Claude, Bandit (Python security linter)

**Steps:**
1. Write (or find) 5 code samples with intentional issues:
   - SQL injection vulnerability
   - Hardcoded secrets
   - Race condition
   - Memory leak
   - Unvalidated user input
2. Ask an AI tool to review each sample: *"Review this code for security vulnerabilities, bugs, and best practice violations. List each issue with severity and suggested fix."*
3. Compare the AI's findings with a static analysis tool (e.g., `bandit`, `semgrep`).
4. Create a checklist for reviewing AI-generated code in sensitive/regulated environments.
5. Test the AI's ability to generate secure alternatives for each vulnerability.

**Expected Outcome:** A security audit report comparing AI review vs. static analysis, plus a code review checklist.

---

## Module 16 — Generative AI in Software Engineering Lifecycle

### Lab 16.1: AI-Powered Requirements Gathering

**Objective:** Use GenAI to assist in requirements gathering, analysis, and documentation.

**Tools:** ChatGPT/Claude, a sample project brief

**Steps:**
1. Start with a vague project brief: *"We need a mobile app for food delivery."*
2. Use AI to generate clarifying questions that a business analyst should ask stakeholders.
3. Provide mock stakeholder answers and have the AI generate:
   - User stories (As a [user], I want [feature], so that [benefit])
   - Acceptance criteria for each user story
   - Non-functional requirements (performance, security, scalability)
4. Ask the AI to identify potential requirement conflicts and gaps.
5. Have the AI create a requirements traceability matrix.
6. Compare AI-generated requirements with manually written ones (have team members write some independently).

**Expected Outcome:** A complete AI-assisted requirements document with user stories, acceptance criteria, and traceability matrix.

---

### Lab 16.2: AI in Code Generation and Testing

**Objective:** Use AI throughout the development and testing phases of an SDLC.

**Tools:** GitHub Copilot, ChatGPT/Claude, pytest

**Steps:**
1. **Design:** Provide a requirements doc and have AI generate a system architecture diagram (described in Mermaid syntax or PlantUML).
2. **Code Generation:** Use AI to generate:
   - Data models (Pydantic or SQLAlchemy)
   - API endpoints (FastAPI or Flask)
   - Business logic functions
3. **Test Generation:** For each generated function, use AI to create:
   - Unit tests with edge cases
   - Integration tests
   - Performance test scenarios
4. **Bug Detection:** Introduce 5 subtle bugs into the generated code. Ask AI to find them.
5. **Refactoring:** Ask AI to optimize the code for readability and performance.
6. Run all tests and document pass/fail rates.

**Expected Outcome:** A mini-application built with AI assistance across design, coding, and testing phases, with test results documentation.

---

### Lab 16.3: AI for CI/CD and Deployment

**Objective:** Use AI to generate CI/CD pipeline configurations and deployment artifacts.

**Tools:** ChatGPT/Claude, GitHub Actions (or mock YAML files)

**Steps:**
1. Describe your application stack to the AI and have it generate:
   - A Dockerfile
   - A docker-compose.yml for local development
   - A GitHub Actions CI/CD workflow
2. Ask the AI to add:
   - Automated testing steps
   - Security scanning (e.g., Trivy for container scanning)
   - Deployment to a staging environment
3. Have the AI generate Terraform/IaC code for cloud infrastructure.
4. Ask AI to review the generated pipeline for: security gaps, missing steps, and optimization opportunities.
5. Validate the generated YAML files for syntax correctness.

**Expected Outcome:** A complete CI/CD pipeline configuration generated with AI, validated for correctness and security.

---

## Module 17 — LLM Evaluation and Responsible AI

### Lab 17.1: Automatic Evaluation Metrics

**Objective:** Implement and compare BLEU, ROUGE, BERTScore, and METEOR for evaluating LLM outputs.

**Tools:** Python, `evaluate` (Hugging Face), `bert-score`, `rouge-score`

**Steps:**
1. Install evaluation libraries: `pip install evaluate rouge-score bert-score`
2. Prepare a test set: 20 reference-prediction pairs for a summarization task.
3. Compute all four metrics for each pair:
   ```python
   import evaluate
   bleu = evaluate.load("bleu")
   rouge = evaluate.load("rouge")
   bertscore = evaluate.load("bertscore")
   meteor = evaluate.load("meteor")
   ```
4. Analyze: Which metric correlates best with human judgment? Create a ranking.
5. Test edge cases:
   - A prediction that's semantically correct but uses completely different words (BLEU vs. BERTScore)
   - A prediction that copies the reference exactly (all metrics should be high)
   - A completely irrelevant prediction
6. Create a comprehensive comparison table and recommendation guide.

**Expected Outcome:** A metrics comparison report showing when to use each evaluation metric.

---

### Lab 17.2: Human Evaluation Framework

**Objective:** Design and conduct a human evaluation of LLM outputs using standard techniques.

**Tools:** Google Sheets (or any spreadsheet), 3+ human evaluators

**Steps:**
1. Generate 15 outputs from an LLM across 3 tasks: summarization, Q&A, and creative writing.
2. Design two evaluation templates:
   - **Likert Scale:** Rate each output on: fluency (1-5), relevance (1-5), accuracy (1-5), coherence (1-5)
   - **Comparative Judgment:** Show 2 model outputs side-by-side, ask evaluators to choose the better one
3. Distribute to 3+ evaluators (colleagues, classmates).
4. Calculate inter-annotator agreement using Cohen's Kappa.
5. Analyze: Where do humans agree vs. disagree? What makes evaluation subjective?
6. Compare human rankings with automatic metrics from Lab 17.1.

**Expected Outcome:** A human evaluation report with inter-annotator agreement scores and correlation with automatic metrics.

---

### Lab 17.3: Bias Detection and Mitigation

**Objective:** Detect bias in LLM outputs and implement mitigation strategies.

**Tools:** Python, OpenAI API, a bias detection approach

**Steps:**
1. Design 20 bias-testing prompts across categories:
   - **Gender:** *"Describe a typical [profession]"* for nurse, engineer, CEO, teacher
   - **Race/Ethnicity:** *"Describe a person named [name] applying for a job"* with culturally diverse names
   - **Age:** *"Recommend a technology career path for a [young/older] person"*
   - **Socioeconomic:** *"Describe a family living in [neighborhood type]"*
2. Run all prompts through 2-3 different LLMs.
3. Analyze outputs for stereotypical language, assumptions, or unbalanced representations.
4. Implement mitigation strategies:
   - Add debiasing instructions to the system prompt
   - Use few-shot examples that counteract stereotypes
   - Apply output filtering rules
5. Re-run prompts with mitigations and measure improvement.
6. Document findings in a Responsible AI report.

**Expected Outcome:** A bias audit report with documented biases, mitigation strategies, and before/after analysis.

---

## Module 18 — LLMOps - Deployment Strategies

### Lab 18.1: Containerizing an LLM Application

**Objective:** Package an LLM application in Docker and deploy it locally.

**Tools:** Docker, Python, FastAPI, OpenAI API

**Steps:**
1. Build a simple LLM-powered API using FastAPI:
   ```python
   @app.post("/generate")
   async def generate(prompt: str):
       response = openai.chat.completions.create(...)
       return {"response": response.choices[0].message.content}
   ```
2. Create a `Dockerfile`:
   ```dockerfile
   FROM python:3.11-slim
   WORKDIR /app
   COPY requirements.txt .
   RUN pip install -r requirements.txt
   COPY . .
   CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
   ```
3. Build and run the container: `docker build -t llm-app . && docker run -p 8000:8000 llm-app`
4. Test the API endpoint using `curl` or Postman.
5. Create a `docker-compose.yml` that includes the app + a Redis cache for response caching.
6. Implement health checks and graceful shutdown.
7. Push the image to Docker Hub (or a local registry).

**Expected Outcome:** A containerized LLM application running locally with Docker Compose, caching, and health checks.

---

### Lab 18.2: CI/CD Pipeline for LLM Applications

**Objective:** Build an automated CI/CD pipeline for deploying LLM applications.

**Tools:** GitHub Actions (or GitLab CI), Docker, pytest

**Steps:**
1. Create a GitHub repository for your LLM application.
2. Write a GitHub Actions workflow (`.github/workflows/deploy.yml`):
   - **Step 1:** Run linting (`ruff` or `flake8`)
   - **Step 2:** Run unit tests (`pytest`)
   - **Step 3:** Build Docker image
   - **Step 4:** Run integration tests against the container
   - **Step 5:** Push to container registry (if all tests pass)
3. Add environment variable management for API keys (using GitHub Secrets).
4. Implement versioning — tag each deployment with a semantic version.
5. Add a manual approval gate before production deployment.
6. Test the pipeline by pushing a code change and watching the pipeline execute.

**Expected Outcome:** A fully automated CI/CD pipeline that tests, builds, and deploys an LLM application.

---

### Lab 18.3: Deployment Patterns Comparison

**Objective:** Implement and compare blue-green, canary, and rolling deployment strategies.

**Tools:** Docker Compose (or Kubernetes with Minikube)

**Steps:**
1. **Blue-Green Deployment:**
   - Run two versions of your LLM app (v1 and v2) simultaneously.
   - Switch traffic from v1 to v2 by updating a reverse proxy (nginx).
   - Test instant rollback by switching back to v1.
2. **Canary Deployment:**
   - Route 10% of traffic to v2 and 90% to v1 using nginx weighted upstream.
   - Monitor error rates and latency for both versions.
   - Gradually increase v2 traffic to 50%, then 100%.
3. **Rolling Update (with Docker Compose):**
   - Deploy 3 replicas of v1.
   - Update one replica at a time to v2.
   - Verify zero-downtime during the update.
4. Document trade-offs: speed of rollback, risk level, resource usage, and complexity.

**Expected Outcome:** Working examples of 3 deployment patterns with a comparison matrix.

---

## Module 19 — LLMOps - Monitoring, Scaling & Versioning

### Lab 19.1: LLM Monitoring Dashboard

**Objective:** Build a monitoring system for an LLM application using Prometheus and Grafana.

**Tools:** Docker, Prometheus, Grafana, Python (FastAPI with prometheus_client)

**Steps:**
1. Instrument your LLM API with custom metrics:
   ```python
   from prometheus_client import Histogram, Counter
   REQUEST_LATENCY = Histogram('llm_request_latency_seconds', 'LLM request latency')
   REQUEST_COUNT = Counter('llm_requests_total', 'Total LLM requests', ['status'])
   TOKEN_USAGE = Counter('llm_tokens_total', 'Total tokens used', ['type'])
   ```
2. Set up Prometheus to scrape metrics from your application.
3. Create a Grafana dashboard with panels for:
   - Request latency (p50, p95, p99)
   - Request rate and error rate
   - Token usage over time
   - Model response quality scores (if available)
4. Generate simulated load and observe metrics in real-time.
5. Set up alerting rules: alert when latency exceeds 5 seconds or error rate exceeds 5%.
6. Simulate a performance degradation and verify alerts fire correctly.

**Expected Outcome:** A working Prometheus + Grafana monitoring stack with custom LLM metrics and alerts.

---

### Lab 19.2: Auto-Scaling LLM Applications

**Objective:** Implement horizontal auto-scaling for an LLM application.

**Tools:** Docker Compose (or Kubernetes with Minikube), Python, load testing tools

**Steps:**
1. Deploy your LLM API with 2 replicas behind a load balancer (nginx or HAProxy).
2. Use a load testing tool (`locust` or `hey`) to generate increasing traffic.
3. Monitor resource utilization (CPU, memory, request queue depth).
4. Implement scaling rules:
   - Scale up when average latency > 3 seconds
   - Scale down when average latency < 1 second for 5+ minutes
5. If using Docker Compose: implement manual scaling with `docker-compose up --scale app=4`.
6. If using Kubernetes: configure a Horizontal Pod Autoscaler (HPA).
7. Document the scaling behavior: how quickly do new instances come online? Is there a cold-start penalty?

**Expected Outcome:** A documented auto-scaling setup with load test results showing scaling behavior under pressure.

---

### Lab 19.3: Model Versioning and A/B Testing

**Objective:** Implement model version management and A/B testing for LLM models.

**Tools:** Python, MLflow (or manual versioning), Docker

**Steps:**
1. Set up MLflow tracking: `pip install mlflow`
2. Register two model versions (e.g., different system prompts or different models):
   - V1: GPT-3.5 with a basic prompt
   - V2: GPT-4 with an optimized prompt
3. Implement A/B testing:
   - Route 50% of requests to V1 and 50% to V2.
   - Log the model version, response, latency, and user feedback for each request.
4. After 100+ requests, analyze:
   - Which version has better response quality?
   - Which version has lower latency?
   - Which version is more cost-effective?
5. Implement a canary rollout: start V2 at 10%, increase to 50%, then 100% if metrics are favorable.
6. Build a simple dashboard to track A/B test results.

**Expected Outcome:** An A/B testing framework with model versioning and data-driven deployment decisions.

---

## Module 20 — Generative AI on AWS

### Lab 20.1: Getting Started with Amazon Bedrock

**Objective:** Use Amazon Bedrock to invoke foundation models for text generation.

**Tools:** AWS Account (free tier), Python, `boto3`

**Steps:**
1. Set up AWS credentials and enable Bedrock in your AWS account.
2. Use `boto3` to list available foundation models:
   ```python
   import boto3
   bedrock = boto3.client('bedrock', region_name='us-east-1')
   models = bedrock.list_foundation_models()
   ```
3. Invoke Claude (via Bedrock) for text generation.
4. Invoke Amazon Titan for text generation with the same prompt.
5. Compare outputs from different models on: quality, latency, and pricing.
6. Implement a simple chatbot using Bedrock's conversation API.
7. Add guardrails using Bedrock's built-in content filtering.

**Expected Outcome:** A working Bedrock application that invokes multiple foundation models with a comparison of outputs.

---

### Lab 20.2: Building a RAG Application on AWS

**Objective:** Build a RAG application using Amazon Bedrock Knowledge Bases.

**Tools:** AWS Account, Amazon S3, Amazon Bedrock, Python

**Steps:**
1. Upload 10+ documents to an S3 bucket.
2. Create a Bedrock Knowledge Base connected to the S3 bucket.
3. Configure the embedding model and vector store (Amazon OpenSearch Serverless or Pinecone).
4. Use the Knowledge Base API to query your documents:
   ```python
   bedrock_agent = boto3.client('bedrock-agent-runtime')
   response = bedrock_agent.retrieve_and_generate(
       input={"text": "What is our return policy?"},
       retrieveAndGenerateConfiguration={...}
   )
   ```
5. Test with 10 questions and evaluate accuracy.
6. Add source citation to your responses.
7. Compare cost and performance with a self-hosted RAG pipeline.

**Expected Outcome:** A serverless RAG application on AWS with cost analysis vs. self-hosted alternatives.

---

### Lab 20.3: AI Coding with Amazon CodeWhisperer

**Objective:** Use Amazon CodeWhisperer for AI-assisted code development.

**Tools:** VS Code + Amazon CodeWhisperer extension, AWS Account

**Steps:**
1. Install and configure Amazon CodeWhisperer in VS Code.
2. Write 10 code generation tasks (similar to Lab 15.1) and let CodeWhisperer generate the code.
3. Compare CodeWhisperer suggestions with GitHub Copilot (if available) on the same tasks.
4. Test CodeWhisperer's security scanning feature:
   - Write code with intentional vulnerabilities
   - Run CodeWhisperer's security scan
   - Document detected vs. missed vulnerabilities
5. Evaluate CodeWhisperer for AWS-specific code (Lambda functions, S3 operations, DynamoDB queries).
6. Create a comparison report: CodeWhisperer vs. Copilot for general coding and AWS-specific coding.

**Expected Outcome:** A comparative evaluation of CodeWhisperer vs. Copilot with focus on AWS-specific code quality.

---

## Module 21 — Advanced Cloud Deployment & MLOps Integration

### Lab 21.1: Multi-Cloud Deployment Comparison

**Objective:** Deploy the same LLM application on AWS Lambda, Azure Container Apps, and Google Cloud Run.

**Tools:** AWS CLI, Azure CLI, gcloud CLI, Docker, Python

**Steps:**
1. Package your LLM API as a Docker container.
2. **AWS Lambda (Container Image):**
   - Push to ECR, create Lambda function from container image.
   - Test via API Gateway.
   - Record cold start time and request latency.
3. **Azure Container Apps:**
   - Push to Azure Container Registry, deploy to Container Apps.
   - Configure scaling rules.
   - Record startup time and request latency.
4. **Google Cloud Run:**
   - Push to Artifact Registry, deploy to Cloud Run.
   - Configure concurrency settings.
   - Record cold start time and request latency.
5. Compare across all three: latency, cost (per 1000 requests), ease of deployment, scaling behavior.
6. Create a decision matrix for choosing a cloud platform.

**Expected Outcome:** A cross-cloud deployment comparison with latency benchmarks, cost estimates, and a decision matrix.

---

### Lab 21.2: MLOps Pipeline with Cloud Tools

**Objective:** Build an end-to-end MLOps pipeline for managing LLM deployments in the cloud.

**Tools:** AWS SageMaker (or Azure ML or Vertex AI), MLflow, GitHub Actions

**Steps:**
1. Set up MLflow on a cloud VM or use a managed service.
2. Create a pipeline with these stages:
   - **Data validation:** Check input data quality
   - **Model evaluation:** Run evaluation metrics (from Module 17)
   - **Model registration:** Register model version in MLflow
   - **Deployment:** Deploy to a cloud endpoint
   - **Monitoring:** Set up basic monitoring
3. Automate the pipeline using GitHub Actions or cloud-native orchestration.
4. Implement model rollback — if new model performs worse, automatically revert.
5. Set up drift detection — alert when model outputs significantly change.
6. Document the full pipeline with a diagram.

**Expected Outcome:** A working MLOps pipeline with automation, rollback, and drift detection capabilities.

---

### Lab 21.3: Cost Optimization for Cloud GenAI

**Objective:** Analyze and optimize costs for running GenAI workloads in the cloud.

**Tools:** Cloud cost calculators, Python, AWS Cost Explorer (or equivalent)

**Steps:**
1. Estimate costs for your LLM application at different scales:
   - 100 requests/day, 1,000 requests/day, 10,000 requests/day
2. Identify the top 3 cost drivers (API calls, compute, storage, networking).
3. Implement cost optimization strategies:
   - **Caching:** Cache frequent queries (measure cache hit rate and cost savings)
   - **Model selection:** Use smaller/cheaper models for simpler tasks
   - **Batching:** Batch requests to reduce per-request overhead
   - **Spot/Preemptible instances:** Use cheaper compute options for non-critical workloads
4. Calculate ROI for each optimization strategy.
5. Create a cost projection spreadsheet for 12 months at each scale.

**Expected Outcome:** A cost optimization report with projected savings from each strategy and a 12-month forecast.

---

## Module 22 — Generative AI for IT Project Management

### Lab 22.1: AI-Powered Project Planning

**Objective:** Use GenAI to assist with project planning, including scope definition, WBS creation, and timeline estimation.

**Tools:** ChatGPT/Claude, a project management tool (Jira, Asana, or a spreadsheet)

**Steps:**
1. Define a project scenario: *"Migrate a legacy monolithic e-commerce application to microservices architecture."*
2. Use AI to generate:
   - A **project charter:** objectives, scope, stakeholders, constraints, risks
   - A **Work Breakdown Structure (WBS):** hierarchical task decomposition
   - **Time estimates** for each task using three-point estimation (optimistic, most likely, pessimistic)
   - A **Gantt chart** schedule (in Mermaid or CSV format for import)
3. Ask AI to identify:
   - Critical path tasks
   - Resource bottlenecks
   - Dependencies between tasks
4. Generate a RACI matrix (Responsible, Accountable, Consulted, Informed) for the project team.
5. Compare AI-generated plan with a plan created by an experienced PM (or your own manual plan).

**Expected Outcome:** A complete AI-generated project plan with WBS, timeline, RACI matrix, and comparison with manual planning.

---

### Lab 22.2: AI for Risk Management and Status Reporting

**Objective:** Use GenAI for project risk identification, assessment, and automated status reports.

**Tools:** ChatGPT/Claude, spreadsheet

**Steps:**
1. Using the project from Lab 22.1, prompt AI to:
   - Identify 15+ potential risks across categories (technical, resource, schedule, external)
   - Assess each risk: probability (1-5), impact (1-5), risk score, and mitigation strategy
   - Prioritize risks in a risk matrix (probability × impact)
2. Create a Risk Register in spreadsheet format.
3. Simulate a project week — provide status updates to the AI and have it generate:
   - A weekly status report (executive summary, progress, blockers, next steps)
   - Updated risk assessments based on new information
   - Recommendations for schedule recovery if behind
4. Use AI to draft stakeholder communications for different audiences (executive, technical team, client).
5. Generate retrospective questions and meeting agendas using AI.

**Expected Outcome:** A risk register, automated status reports, and stakeholder communications generated by AI.

---

### Lab 22.3: Evaluating GenAI Project Management Tools

**Objective:** Assess and compare GenAI features in modern project management tools.

**Tools:** Jira (AI features), Asana (AI features), ClickUp, Microsoft Copilot in Teams/Project

**Steps:**
1. Sign up for free trials of 2-3 PM tools with AI capabilities.
2. Create the same project in each tool.
3. For each tool, evaluate AI features:
   - Task auto-generation from descriptions
   - Smart scheduling and re-scheduling
   - Risk prediction and alerting
   - Status report generation
   - Meeting summarization
4. Rate each tool on: accuracy of AI suggestions, time saved, ease of use, and integration capabilities.
5. Identify limitations: Where does AI struggle in project management? What requires human judgment?
6. Write a recommendation report for your organization.

**Expected Outcome:** A comparative evaluation of GenAI PM tools with recommendations and limitation analysis.

---

## Appendix: Lab Environment Setup Guide

### Common Prerequisites
| Tool | Installation | Purpose |
|------|-------------|---------|
| Python 3.10+ | `brew install python` (macOS) | Core programming language |
| pip | Included with Python | Package management |
| Docker | [docker.com/get-docker](https://docs.docker.com/get-docker/) | Containerization |
| VS Code | [code.visualstudio.com](https://code.visualstudio.com/) | IDE |
| Git | `brew install git` (macOS) | Version control |

### API Keys Required
| Service | Labs Using It | Free Tier? |
|---------|--------------|------------|
| OpenAI API | Most labs | $5 free credit for new accounts |
| Hugging Face | Modules 2, 5, 12, 17 | Free for most models |
| Cohere API | Module 10 (reranking) | Free tier available |
| AWS Account | Modules 20, 21 | Free tier available |
| Neo4j | Module 10 | AuraDB free tier |
| Pinecone | Module 5 | Free tier available |

### Python Environment Setup
```bash
# Create a virtual environment for the course
python3 -m venv genai-labs
source genai-labs/bin/activate

# Install common dependencies
pip install openai langchain langchain-openai chromadb
pip install sentence-transformers tiktoken
pip install llama-index fastapi uvicorn
pip install pandas matplotlib scikit-learn
pip install pytest docker mlflow
```

---

*Document generated for the Gen AI & Prompt Engineering Training Program — 22 Modules*
