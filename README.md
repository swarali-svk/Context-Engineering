# Context Engineering

A hands-on collection of Jupyter notebooks exploring **Context Engineering for LLM-powered applications**. This repository covers techniques for managing, structuring, optimizing, and controlling the context provided to Large Language Models (LLMs).

The focus is on understanding how context is constructed, how information is retrieved and stored, and how to prevent context overload in AI applications involving RAG, memory systems, MCP, and tool calling.

## Topics Covered

- Prompt Engineering and Delimiter Prompting
- Retrieval-Augmented Generation (RAG)
- Context Compression and Optimization
- Memory Management for LLMs
- Key-Value (KV) Cache
- Model Context Protocol (MCP)
- Tool Calling and Programmatic Tool Execution
- Context Management and Deferred Loading

## Repository Structure

### 1. Prompt Engineering and Context Structuring

| Notebook | Description |
|---|---|
| `Delimiter_Prompting.ipynb` | Explores delimiter-based prompting techniques to structure instructions, separate different sections of input, and help LLMs distinguish between instructions and contextual information. |

### 2. Retrieval-Augmented Generation (RAG)

| Notebook | Description |
|---|---|
| `Document Loaders[RAG].ipynb` | Explores document loaders and how external documents can be ingested and prepared for RAG pipelines. |
| `Only Chunks[RAG}.ipynb` | Explores chunk-based retrieval and the role of document chunks in providing relevant context to LLMs. |

### 3. Context Compression and Optimization

| Notebook | Description |
|---|---|
| `LosssLess Compression.ipynb` | Explores lossless compression techniques for reducing context size while preserving the original information. |
| `Session 2 Lossy Compression.ipynb` | Explores lossy compression approaches where less important information can be removed or summarized to reduce token usage. |
| `Session 2_- Preventing MCP from becoming context problem.ipynb` | Examines how MCP tool definitions and results can increase context consumption, and approaches to prevent MCP from becoming a context-management bottleneck. |
| `Session 4 Prevention Mechanism for Managing Tool results.ipynb` | Explores mechanisms for controlling and managing tool outputs so that unnecessary information does not accumulate in the context window. |
| `deferred_loading_complete.ipynb` | Explores deferred loading techniques, where information or resources are loaded only when required rather than including everything upfront. |

### 4. Memory Management

| Notebook | Description |
|---|---|
| `Memory Writing.ipynb` | Explores how information can be identified, extracted, and written into memory for future use by an AI system. |
| `Reading Memory.ipynb` | Explores how stored memory can be retrieved and incorporated into the context when needed. |
| `Summary+Memory (1).ipynb` | Explores the relationship between summarization and memory, including maintaining useful information across interactions. |
| `mem0_library_Part_1.ipynb` | Introduction to the Mem0 library and its approach to implementing persistent memory in LLM applications. |
| `Mem0_Library_part_2.ipynb` | Continues exploring Mem0 and its memory capabilities for building context-aware AI applications. |

### 5. Caching and Context Efficiency

| Notebook | Description |
|---|---|
| `KV cache using Gemini.ipynb` | Explores Key-Value (KV) caching concepts and their role in improving inference efficiency by reusing previously computed attention states. |

### 6. Model Context Protocol (MCP) and Tool Calling

| Notebook | Description |
|---|---|
| `Session - 1 MCP Demo.ipynb` | Introduces the Model Context Protocol (MCP) through a practical demonstration of connecting AI applications with external tools and resources. |
| `Session 1 Tool Calling_class.ipynb` | Explores the fundamentals of LLM tool calling, including how models identify when to invoke external functions. |
| `Session_5- programmatic_tool_calling.ipynb` | Explores programmatic tool calling, where application logic controls tool execution rather than relying entirely on model-driven interactions. |

## Key Learning Objectives

Through these implementations, this repository aims to develop an understanding of:

1. **Context Construction:** Structuring prompts and contextual information effectively.
2. **Context Retrieval:** Fetching relevant information from external documents and memory.
3. **Context Compression:** Reducing token consumption while retaining useful information.
4. **Memory Architecture:** Separating short-term conversational context from persistent memory.
5. **Tool Orchestration:** Integrating external capabilities through MCP and function calling.
6. **Context Optimization:** Managing tool outputs, caching, and deferred loading to improve LLM application efficiency.

## Tech Stack

- Python
- Jupyter Notebook
- Large Language Models (LLMs)
- Gemini
- Retrieval-Augmented Generation (RAG)
- Mem0
- Model Context Protocol (MCP)

## Purpose

This repository serves as a practical learning space for exploring **Context Engineering** — moving beyond simply writing better prompts towards designing systems that efficiently manage information, memory, retrieval, and tool interactions.

The ultimate goal is to understand how to build more reliable, efficient, and context-aware AI agents.