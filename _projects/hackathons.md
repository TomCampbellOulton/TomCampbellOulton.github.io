---
layout: project
title: "Hackathons"
description: "An ongoing collection of hackathons - competing, and now judging as CompSoc Secretary. Projects range from behaviour-cloning a Mario Kart driver to mapping crime and deprivation data across the UK."
date: 2026-11-28
tags: ["Python", "Hackathon", "TensorFlow", "Deep Learning", "Data Science", "pandas"]
icon: "⚡"
status: "Ongoing"
featured: false
links:
  - label: "Mario Kart Repository"
    url: "https://github.com/TomCampbellOulton/Mario-Kart-Macro-Circuit-Driving"
  - label: "NextGen HomeHack Repository"
    url: "https://github.com/TomCampbellOulton/NextGen-HomeHack"
---

{% comment %}TODO: add event names, dates and results for each hackathon (including the one judged on 28 Nov 2026){% endcomment %}

I've attended a lot of hackathons, and they earned me the **Liverpool Advantage Award: Networking Confidence with Industry Experts** ([see Certifications]({{ site.baseurl }}/certifications/)). I'm still taking part, and I've now judged one too.

## Hackathon Judge

**Judge, as Secretary of the Computer Science Society (CompSoc)** · 28 November 2026

I judged teams' projects at a hackathon, representing CompSoc as its Secretary.

---

Here are a couple of the projects I've built at hackathons.

## Mario Kart - Behaviour Cloning

**University of Liverpool Deep Learning Workshop: Recap & Kaggle Competition** · February 2026

A Kaggle competition to train a model that drives Mario Kart (Macro Circuit) from gameplay footage alone.

- **Behaviour cloning:** learning to steer by imitating recorded human gameplay.
- Loaded recorded runs (video and per-frame steering labels), then preprocessed the frames by resizing and normalising them.
- Trained a convolutional neural network in **TensorFlow / Keras** to predict the steering input from each frame.
- Built on the competition's starter notebook, then retrained and iterated on the model.

[View repository →](https://github.com/TomCampbellOulton/Mario-Kart-Macro-Circuit-Driving)

---

## NextGen HomeHack

**Group hackathon** · November 2025

A team data project that combined UK public datasets to analyse areas by **crime, deprivation, and land availability**.

- Merged several years of **police crime data**, handling changes in the data format between years.
- **Reverse-geocoded** crime coordinates into postcodes (geopy / Nominatim, with caching to avoid repeat lookups).
- Calculated **crime per postcode per month**.
- Brought in the **English Indices of Deprivation 2025** and **brownfield land** data to place crime in context.

[View repository →](https://github.com/TomCampbellOulton/NextGen-HomeHack)
