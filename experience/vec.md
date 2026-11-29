---
layout: page
title: "VEC - Software and Data Science Intern"
label: "Experience · Jun 2026 - Present"
description: "Smart glasses applications, local LLM infrastructure, AI-powered robots, speech-to-text research, and a bug report that RayNeo thanked me for."
permalink: /experience/vec/
---

**Software and Data Science Intern** · Liverpool, UK<br>
Full-time **June - September 2026**, and part-time (**1 day a week**) since October 2026.

My internship at VEC was all about finding real uses for emerging technology, mainly **smart glasses**, **local AI**, and **robots**. The role covered both software engineering and data science, so here's an overview of what I've worked on.

---

## 🥽 Smart Glasses Applications

I built a **lot** of applications for smart glasses, including:

- **3D scene reconstruction:** capturing the wearer's surroundings and rebuilding them as a 3D scene.
- **Healthcare applications:** exploring how hands-free, heads-up displays can support healthcare settings.
- **Zoom & read-aloud app:** an accessibility app for people who need glasses (for example, for reading) or who have **dyslexia**. It magnifies text in front of the wearer and can **read it aloud** to them.

**Tech:** Kotlin, Android Studio, Unity

## 🎙️ Speech-to-Text Benchmarking (Data Science)

The glasses' built-in microphone is low quality, which makes noise cancellation and transcription a real problem. To find out which models would actually work on the device:

- I built a **custom benchmark dataset recorded entirely on the glasses' own low-quality microphone**, so results reflect real-world conditions rather than clean studio audio.
- I **benchmarked over 100 speech-to-text models** against it.
- I investigated the microphone's **noise cancellation problems** and how they affect transcription accuracy.

## 🐞 Diagnosing a System-Critical Bug in the RayNeo X3 Pro

While working with the **RayNeo X3 Pro** smart glasses, I found a **system-critical bug**. I traced it to the root cause: an SDK retry loop that kept writing data excessively until the device's **storage was exhausted**. I reported exactly what caused it and how to fix it.

RayNeo's technical support team replied to confirm the issue and that they had shipped a fix:

> *"Your investigation was exceptionally thorough, and your explanation of the SDK retry loop, excessive data writing, and eventual storage exhaustion was both professional and accurate."*
>
> *"We have identified the issue in this area and have implemented a fix."*
>
> **RayNeo Technical Support Team**

## 🧠 Local LLM Infrastructure

I experimented extensively with **local LLMs**, and then set one up on local hardware that I manage myself, serving both me and a colleague.

- **Over 30 days of continuous uptime, with zero crashes**
- Processed **hundreds of millions of tokens**, and still counting

**Tech:** llama.cpp, LM Studio, vLLM, Docker

## 🤖 AI Assistants for Robots

I've worked on VEC's **robots**, and I'm currently deploying AI to them as **smart assistants with realistic memory**, so they can remember people and past conversations the way a person would.

## 🌐 Networking & Security

- Used **Wireshark** to monitor network traffic and see which sites each device on the network was contacting.
- Used **Cloudflare Tunnels** and **Tailscale** to work around **eduroam**'s restrictions, which block direct device-to-device connections, so our devices could reach each other securely.

## 🎤 Local LLMs Workshop

I gave a **workshop** to my colleagues on local LLMs, covering:

- how LLMs work
- how to select a model on Hugging Face, and what all the labels mean
- how to run models locally
- how to modify a model for your own needs, through **fine-tuning** and **hereticing** (removing a model's built-in refusals)

For attendees who wanted to go deeper, I also wrote a **~650-slide deep-dive guide** and emailed it to them. The guide is internal, but you can [read more about the workshop here]({{ site.baseurl }}/projects/local-llm-workshop/).

---

**Tech used across the role:** Kotlin · Android Studio · Unity · Python · llama.cpp · Docker · Wireshark · Tailscale · Cloudflare Tunnels

[← Back to About]({{ site.baseurl }}/about/)
