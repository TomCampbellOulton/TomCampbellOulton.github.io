---
layout: project
title: "LangGraph Experiments"
description: "Experiments building agentic workflows with LangGraph on fully local LLMs - from a minimal graph up to a Dockerised agent with memory, RAG, human-in-the-loop, and hand-off to a coding agent."
date: 2026-08-01
tags: ["Python", "LangGraph", "LangChain", "Docker", "llama.cpp", "LLMs", "AI"]
icon: "🕸️"
status: "Completed"
featured: false
github: "https://github.com/TomCampbellOulton/LangGraph-Experiments"
---

## Overview

A hands-on exploration of **LangGraph** for building agentic LLM workflows, run entirely **locally** with no cloud APIs.

## Base Version

A minimal LangGraph `StateGraph`: a single node that prompts a local model (Qwen 3.5 9B) and appends its reply to the message state. This was the starting point for understanding how graphs, nodes, edges, and state fit together.

## Docker Version

A more complete agent, split into two containers with Docker Compose:

- **LLM container:** a CUDA-enabled **llama.cpp** server hosting a local GGUF model behind an OpenAI-compatible API.
- **Agent container:** a LangGraph agent with:
  - a **custom graph state** in place of the default message state
  - **conversation memory** through LangGraph checkpointing
  - **retrieval-augmented generation (RAG)** using an in-memory vector store and local Hugging Face sentence embeddings, so everything stays offline
  - **human-in-the-loop** interrupts, so the agent can pause and ask for approval
  - **hand-off to a coding agent** that works inside a sandboxed workspace

## What I Learned

How to structure stateful agent graphs, how to keep a whole AI stack offline and containerised, and how the pieces of a modern agent fit together (memory, retrieval, tool use, human approval).
