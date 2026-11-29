---
layout: project
title: "Local LLMs Workshop & Deep-Dive Guide"
description: "A workshop I gave at VEC on running, choosing and customising local LLMs, backed by a ~650-slide deep-dive guide I wrote for attendees who wanted to go further."
date: 2026-09-01
tags: ["LLMs", "Fine-Tuning", "Hugging Face", "llama.cpp", "Teaching", "AI"]
icon: "🎤"
status: "Completed"
featured: true
featured_order: 5
private_note: "The slides are internal and not publicly available"
---

## Overview

In September 2026 I ran a workshop for colleagues at **VEC** on **local large language models**: how they work, how to run them on your own hardware, and how to adapt them to your needs.

## What It Covered

- **How LLMs work:** tokenisation, transformer architecture, and what actually happens during inference.
- **Choosing a model on Hugging Face:** what the parameter counts, quantisation levels (e.g. `Q4_K_M`), file formats (GGUF, safetensors) and model-card terminology mean, and how to pick the right model for your hardware and task.
- **Running models locally:** serving models with tools such as llama.cpp, LM Studio, and vLLM.
- **Modifying models:** fine-tuning on your own data, and "hereticing" (removing a model's built-in refusals).

## The Deep-Dive Guide

For attendees who wanted to go further, I wrote a **~650-slide deep-dive guide** covering the topic from first principles through to advanced customisation, and sent it to everyone who asked for it.

The slides are internal to VEC, but the guide brings together much of what I learned running and managing local LLMs during my [internship at VEC]({{ site.baseurl }}/experience/vec/).
