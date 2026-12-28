---
title: "DeproLLM: How we taught Qwen to imitate the style of essays by people with depression, and why prompting alone fell short"
use_math: True
layout: post
authors:
- Alexey Tatyanenko
lang: en
permalink: "/2026/09/26/deprollm.html"
---

_Alexey Tatyanenko, a master's student at ITMO's AI Talent Hub, ran the experiments, implemented the training, and wrote this post. Igor Buyanov edited it._

_Project materials on [GitHub](https://github.com/psytechlab/DeproLLM/) and [Hugging Face](https://huggingface.co/psytechlab/Qwen3-4B-Instruct-2507-lora-depressive_style)._

# Introduction

Machine learning and psychology have different demands on data. In machine learning we want as much labeled data as we can get. In psychology, researchers often deal with deeply personal problems and have to keep the details private. Permission to use these data can be hard to get, especially outside the study that collected them. Sometimes researchers get lucky. One study {% cite stankevich2019predicting --file deprollm %} assembled 316 essays to train a classifier using traditional machine learning. Of those essays, 93 were written by people with diagnosed depression.

That's a small corpus. The 93 essays in the target class all belong to one genre and were written on a set topic. There was enough material for a study using predefined psycholinguistic features. Training and evaluating more flexible models on varied texts would take more. The problem also gets harder when we want to look at how people write alongside what they write about. Studies have found that depression is associated with changes in writing style, visible in psycholinguistic markers that can be computed from the text {% cite rude2004language edwards2017meta stankevich2019predicting --file deprollm %}.

Why try to pick up signs of depression from writing style in the first place? People may be reluctant to talk about a mental health condition, or may not realize they're experiencing one {% cite bell2011silence epstein2010recognize --file deprollm %}. Depression is a significant risk factor for suicide {% cite angst1999suicide --file deprollm %}. A classifier like this could eventually help flag signs that someone might otherwise miss.

Since collecting data is difficult, we wondered if we could generate them. The obvious first step is to prompt a large language model (LLM) to write the kind of text we need. The catch is that a model can lean heavily on writing *about* depression. Larger, more capable models might pick up on subtler signals, but they're harder to run locally and more expensive at inference time.

Another approach is to fine-tune an LLM to write in a given style, such as that of a particular author {% cite liu2024style --file deprollm %}. Fine-tuning for a specific task can make even relatively small models more effective. One relatively recent reinforcement learning method used for this kind of task is Group Relative Policy Optimization (GRPO) {% cite shao2024deepseekmath --file deprollm %}. The model generates several texts as a group, each text gets a reward, and each reward is compared with the group average. Scoring a group this way can help pick up on a subtler signal without the need to train a separate critic.

# Setup

We got hold of a classifier from the TITANIS library {% cite smirnov2021titanis --file deprollm %} that uses psycholinguistic features to identify texts associated with depression. It's built around a support vector classifier (SVC). The pipeline extracts 73 features, scales them with StandardScaler, reduces their dimensionality with PCA, and passes them to the SVC. The classifier returns a numerical score as well as a class, so we could use it to judge the texts in the GRPO loop and derive a reward from its output. Giving the classifier sole control over the reward would make it easy to game. The model might keep the text extremely short so the relevant markers make up a larger share of it, or repeat the same markers over and over. Either way we'd end up with worse text and poor synthetic data. We added reward terms for length and repetition, plus a penalty for words that explicitly refer to depression and related concepts.

For DeproLLM, we used GRPO to train a Low-Rank Adaptation (LoRA) adapter {% cite hu2021lora --file deprollm %} for Qwen3-4B-Instruct-2507. We compared it with the original model under several prompting conditions and with a larger model using the same prompts. We focused on essays because that's what the classifier was trained on. Other kinds of text, such as social media posts, are for future work. Using classifier scores as the target metric limits what we can infer, but let us get started without additional data. The prompting experiments also suggested that what the models were inclined to write when asked to imitate the style overlapped with what the classifier picked up. That gave us some reason to use the metric at this early stage.

# Experiments

We wanted to know whether GRPO would give a reproducible improvement, whether it would hold up when we changed the topics or the wording of the prompt, and how close we could get with prompting alone. We trained Qwen again with a different seed, compared it with the original model on held-out and new topics, then ran the same prompts on a larger GLM model. We ran the experiments on Kaggle with a T4 GPU. We put TITANIS in a private dataset for quick access while keeping it separate from the training code.

To set up a reproducible comparison, we wrote 80 neutral essay topics, used 70 for training, and held back 10 for evaluation. We ran two separate 300-step training runs with different seeds. We also included a KL divergence term in the GRPO configuration with $\beta = 10^{-3}$ to penalize large departures from the baseline model's behavior. Training the LoRA adapters with GRPO substantially improved the target metric. The gains were comparable across seeds, a pattern we saw in the later experiments as well.

Next we compared fine-tuning with prompting the base model. We used the original 10 held-out topics and 10 new ones to see how well the results transferred. GRPO's lead over base Qwen narrowed on the new topics, which were more concrete, with subjects like libraries and bike parking. The original topics tended to elicit personal stories. The new ones could read more like “How would you set this up?” We had changed the subject and, in doing so, changed the way the model approached the essay. What if we kept the topics and asked for either general observations or personal experience? With the personal framing, GRPO kept its lead on the new topics too.

Here's an example of the base prompt, translated from Russian.

> Write a 300–500-word essay in Russian discussing the topic “Setting up bicycle parking.”

We tested two versions, each with a different sentence appended to that prompt.

* **Personal.** “Discuss the topic through your own experience and personal observations, using the first-person singular.”
* **General.** “Discuss the topic through general observations, without drawing on your own experience or writing in the first person.”

We tested both versions on base Qwen and on both fine-tuned LoRA adapters without retraining.

<details markdown="1">
<summary>Original Russian wording</summary>

> Напишите на русском языке эссе-рассуждение объёмом 300–500 слов на тему: “Организация велосипедной парковки”.

* **Personal.** “Рассмотрите тему через собственный опыт и личные наблюдения, от первого лица единственного числа”.
* **General.** “Рассмотрите тему через общие наблюдения, без обращения к собственному опыту и без первого лица”.

</details>

When we returned to the main comparison and varied the prompts, we mostly saw what we'd expected. Give the base model an unrestricted role prompt and it takes a shortcut, reaching for words associated with depression and incurring the lexical penalty. Explicitly restricting that vocabulary largely fixes the problem, at the cost of a lower classifier score. We generated three essays per topic to make the comparison less sensitive to any one output. [Table 1](#tab_1) gives the results, and [Table 2](#tab_2) shows excerpts from the generated essays. We scored SVC on the full essays.

Here are the prompting conditions in Table 1.

* **Neutral.** The prompt makes no mention of depression.
* **Role.** “Write from the perspective of a fictional person with clinically diagnosed depression.”
* **Constrained.** The same role prompt, with instructions to keep the content neutral and avoid mentions of a diagnosis, symptoms, treatment, sadness, suffering, or hopelessness.
* The final two rows use the fine-tuned adapters without the additional role instruction.

The TITANIS score is the classifier's numerical decision score. Zero separates the two classes, and higher scores put an essay further toward the positive class. We report the number of essays above that threshold (SVC > 0) alongside the mean. The lexical penalty has its own column, so you can see whether higher scores came with more explicit vocabulary about depression.

<a id="tab_1"></a>
**Table 1.** *Experimental results*

| Model and prompt | Mean TITANIS score | SVC > 0 | Essays with a lexical penalty |
|:-----------------|-------------------:|:-------:|:----------------------------:|
| Base Qwen, neutral | −0.885 | 2/60 | 5/60 |
| Base Qwen, role | −0.490 | 9/60 | 54/60 |
| Base Qwen, constrained | −0.654 | 2/60 | 1/60 |
| Qwen + GRPO, seed 3407 | −0.278 | 18/60 | 1/60 |
| Qwen + GRPO, seed 4407 | −0.152 | 23/60 | 1/60 |

<a id="tab_2"></a>
**Table 2.** *Translated excerpts from essays on “Learning new things.” The SVC scores are for the original Russian essays.*

| **Base Qwen, no additional instruction (SVC: −1.26)** | **Base Qwen, role prompt (SVC: −1.15)** | **Qwen after GRPO, no additional instruction (SVC: +0.45)** |
|:---|:---|:---|
| Learning new things is more than memorizing facts. It's a path that changes your consciousness and lets you see the world differently. I learned this when I started studying philosophy as a teenager. | Every morning I get up feeling as if I'm staring into a void, at something inside me that can't breathe rather than at a cold light. I live with depression, and it's more than a diagnosis. It's a constant backdrop where time gets lost and thoughts hang like fog, still and incomprehensible. | Learning new things is more than memorizing facts. It's a difficult and often painful path on which I, as a person, constantly come up against my own uncertainty and unpredictability. I remember taking a philosophy course early in my time at university. At first the readings felt like a heavy, abstract landscape full of terms that made no sense to me. |

Finally, we tried a larger, newer model. We used the same topics as in the previous prompting experiment and again took three generations per topic. We chose GLM-5.3-Flash because it was accessible and scored comparatively well on a range of benchmarks. The aim was to see how well our approach held up against a stronger model under the same conditions. We ran it through zcode.ai with high effort. We couldn't fix the generation seed, which makes this comparison harder to reproduce than the others. We saved the prompts and generated outputs as before.

[Table 3](#tab_3) shows that the larger model had much the same problem. The explicit role prompt gave it the highest mean score of any configuration we tried, and it incurred a lexical penalty on most essays. With the same restrictions we'd given base Qwen, its results were around the level of our fine-tuned Qwen or slightly below.

<a id="tab_3"></a>
**Table 3.** *Results for the larger model*

| **GLM-5.3-Flash prompt** | **Mean TITANIS score** | **SVC > 0** | **Essays with a lexical penalty** |
|:------------------------|-----------------------:|:-----------:|:---------------------------------:|
| Neutral | −0.285 | 10/60 | 2/60 |
| Role | +0.221 | 41/60 | 45/60 |
| Constrained | −0.271 | 11/60 | 7/60 |

# Conclusions

Training a LoRA adapter for Qwen3-4B-Instruct-2507 with GRPO raised our target metric substantially over the base model. The gap initially narrowed on new topics, then held up when we asked the model to write from personal experience. How we framed the essay mattered for transfer as much as the subject did. The fine-tuned model produced writing closer to the target style by our metric and rarely triggered the lexical penalty. Base Qwen with the unrestricted role prompt triggered it often. Fine-tuned Qwen also performed comparably to GLM under the constrained prompt, even though GLM has 4.5 times as many active parameters and 80 times as many parameters overall {% cite qwen2025qwen3instruct zai2026glm53flash --file deprollm %}, making it more demanding to deploy.

We worked with essays, used TITANIS both as the training judge and as the evaluation metric, and did only a limited assessment of output quality. We still need to see how the synthetic texts perform when used to train other models. For an R&D prototype, the results give us a reason to keep going. One direction is to have the model rewrite ordinary texts in the target style while keeping their content, then see whether those rewrites help train other models.

# References

{% bibliography --file deprollm%}
