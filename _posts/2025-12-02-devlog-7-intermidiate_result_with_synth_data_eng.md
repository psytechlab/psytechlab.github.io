---
layout: post
title: "Devlog 7. To generate or not to generate? Early results with synthetic mental health data"
use_math: false
lang: en
permalink: "/2025/12/02/devlog-7-intermidiate_result_with_synth_data.html"
---

We have a data problem. There's not much of it in mental health, and what does exist can be hard to get. Therapy has its own rules about confidentiality, and psychiatric diagnoses are protected medical information. Generating data with LLMs might make life easier for ML engineers. The question is how much it helps. Here's what we've found so far.

We picked three datasets: sentiment, emotion, and the anti-suicidal portion of our own dataset. The papers for all three describe their classes, so we could build prompts that followed the original annotation guidelines.

We tried zero-shot prompting, few-shot prompting with eight examples, and few-shot prompting with keywords (FSKW). Bet you haven't heard of that last one. We came up with it because there's only so much of a class's typical vocabulary you can squeeze into a handful of examples. Some studies even report that quality starts to drop as you add more examples. So we put words associated with the class right into the prompt.

We tested six models, three open and three closed, at temperatures of 0.7 and 1.0. For every combination of settings and every class in each dataset, we kept generating until we had at least as many unique examples as in the original. Some configurations got there on the first pass. Others took up to fifteen thousand outputs. Fifteen thousand! All to get a couple thousand unique texts. Once we had them, we tried different mixes of real and generated data and trained classifiers on them.

We started with three setups. One used generated data only. Another used a fifty-fifty mix. The third used all the real data plus an equal amount of generated data. We'll focus on the first setup here. The other two came out roughly level with the all-real baseline.

Across the three settings, Llama 4 Maverick (remember that one?) was the best generator on average, as measured by the resulting classifiers' macro-F1. Temperature only made a difference on the anti-suicidal dataset, where 0.7 scored four points higher on average than 1.0. Our FSKW approach gave the best results on all three datasets.

The fifty-fifty setup came close to the all-real baseline. How close could we get if we had very little real data to start with?

We first looked for a workable minimum, which turned out to be 10% of the original data for all three datasets. We then added synthetic examples equivalent to 25%, 50%, 75%, or 100% of each class's original size. The first addition gave the classifier a sharp boost on two of the three datasets, roughly what we'd get by going from 10% to 20% real data. We saw smaller gains past that point. The best mixes came within three to five points of the all-real model, and the largest dose of synthetic data didn't always give the best result. The trick didn't work on the sentiment dataset.

Next up, we're trying different metrics for the data itself. We'd like to be able to look at a couple thousand samples from a generator and tell whether they're worth training on.
