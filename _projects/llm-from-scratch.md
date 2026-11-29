---
layout: project
title: "LLM From Scratch"
description: "A GPT-style large language model built and pretrained entirely on my own machine - from data scraping and BPE tokenisation through to the transformer architecture and training loop. No downloaded weights."
date: 2026-08-01
tags: ["Python", "PyTorch", "LLMs", "Transformers", "NLP", "Jupyter"]
icon: "🧠"
status: "Completed"
featured: true
featured_order: 2
github: "https://github.com/TomCampbellOulton/LLM-From-Scratch"
ai_assisted: true
ai_credits: "The Rust BPE trainer (bpe_train/) was written with Claude. All Python code is my own."
---

## Overview

A personal project to understand large language models by building one, end to end, with nothing pre-trained. I followed Sebastian Raschka's *Build a Large Language Model (From Scratch)*, but went beyond the book in several places. **Every model weight was trained on my own machine. None were downloaded.**

This project is what inspired my [final year project]({{ site.baseurl }}/projects/final-year-project/).

## What I Built

- **Data pipeline:** the training texts are scraped and cleaned by my own functions, so the whole dataset can be regenerated or modified at any time.
- **Tokeniser:** a byte-pair encoding (BPE) tokeniser, based on the book's simple version with various performance improvements.
- **Architecture:** a GPT-style transformer that isn't tied to GPT-2's dimensions. Everything adjusts to the values you choose (within reason).
- **Training:** a full pretraining loop with **early stopping** to prevent overfitting. The book doesn't need this because it loads pre-trained weights.

## The Rust Part (and an Honest Disclosure)

Training the BPE merges in Python was far too slow: it couldn't finish within **36 hours** on my hardware. I had **Claude** rewrite my Python merge algorithm in **Rust**, which brought it down to **under 20 seconds**.

> **To be clear:** I didn't write the Rust code, and I don't know Rust. The Rust BPE trainer is a refactor of my Python implementation, written by AI. Everything else in this project I wrote by hand.

## Takeaways

Does the pipeline work? **Yes!** Is the model any good? ...it's a small model trained on a single machine. Building it from scratch taught me more about tokenisation, attention, and training dynamics than any amount of reading could, and I'd recommend it to anyone.
