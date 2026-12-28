---
layout: post
title: "Devlog 9. Knowledge Day, the dead internet, and the paper that wouldn't die"
use_math: true
lang: en
permalink: "/2026/09/04/devlog-9-knowledge-day.html"
---

Hello, dear readers. Fall is here, so happy belated Knowledge Day, Russia's first day of school. To the students, we wish you patience and strength with your studies. To the teachers, patience and strength with the students.

On to our news.

# The dead internet and the decline of freelance annotation

You've probably heard the story that there are hardly any people left on the internet and bots are doing all the posting. The LLM boom is making that story feel a lot less far-fetched. We got a taste of it ourselves. We're putting together a validation set for English-to-Russian translation quality and needed a third annotator to weigh in when the first two disagreed by too much. We put out a call and got a flood of this.

![](/assets/images/devlog-9-dead_internet.png)

It was a little eerie watching people all start sounding like the same GPT. Those replies went straight in the trash. A question or a simple “I can do it” would've been fine. When someone feeds your own brief back to you via AI and even offers to “come up with an MQM rubric” (we hadn't mentioned MQM), you start to wonder who'll actually be doing the scoring. At some point we gave up and got in touch with the annotators we'd worked with last year. They might still use AI, but at least we know there's a real person on the other end and we've worked with them before.

We think this is about to become commonplace. A year ago it wasn't an issue at all, and now here it is. How do you know the work you commission from a freelancer was done by a person? Ask them to stream it on Twitch? It's scary to think what it'll be like once everybody and their dog can spin up an agent. Anyway, keep your freelancers in your contacts.

# Putting an interface on an annotation quality library

Ever wondered how to make sure your annotated data is any good? If you're still looking for a way to check, we've got something you can use out of the box. There's a [paper](https://arxiv.org/abs/2405.11919) that goes through several approaches, including acceptance sampling. The method came out of factories some 80 years ago. They needed to make sure the defect rate in a batch stayed below a certain level. How many items do you inspect, and how many defects can you find before you reject the batch? There are a few ways to make that call.

* **Single sampling** gives you a fixed sample size and a cutoff for the number of defects.
* **Double sampling** starts with a smaller sample. If the batch is good, you can accept it after that first check. If you're unlucky and need a second check, you can end up inspecting more than you would with a single sampling plan.
* **Sequential sampling** extends the same idea. As you find defects, the results tell you whether to accept the batch, reject it, or keep inspecting. A very good or very bad batch lets you stop quickly. A less clear-cut batch can take a little longer, often still with fewer checks than double sampling. If you keep landing in the “check another one” region, the single-sample size serves as a practical cutoff.

All three plans take four parameters.

* $\alpha$ is the probability of rejecting a good batch, also called the producer's risk because the producer bears the cost.
* $\beta$ is the probability of accepting a bad batch, or the consumer's risk.
* $p_a$ is the acceptable defect rate.
* $p_b$ is the unacceptable defect rate.

The paper goes into more detail, and the README has a shorter account. You can also calculate a confidence interval for a preset quality level, which we'll leave for another time.

Where do we come in? The authors kindly put their code on GitHub as a library, and it could really use an interface. So we [built one](https://github.com/psytechlab/ml-sampleplan). Well, Egor Shevchenko did, in two versions. The CLI is available as soon as you install the package from GitHub. You can run the web version with Docker.

```
docker run --rm -p 8000:8000 ghcr.io/psytechlab/ml-sampleplan:latest
```

# The paper that wouldn't die

We've got a paper with a long history. It uses a task adapted from neuropsychology to compare people and LLMs on their ability to assemble grammatically well-formed Russian sentences from individual words in their dictionary forms. Igor first sent it to AIST in 2023, long before Psytechlab. Rejected. No inter-annotator agreement, too few human judgments, and a pile of small methodological problems. Fair enough, he'd basically [speedrun the paper](https://t.me/yet_another_nlp_notes/121). Right after the rejection he collected a decent number of responses on Toloka, but at the start of 2024 he had to put the whole thing on hold. The paper slept until 2026.

By then we had Psytechlab. We had three linguists cross-check the Toloka data, got decent numbers for Krippendorff's alpha, and tested a bunch of models that had come out in the meantime. Off it went to Dialogue this year. Rejected again. This time the analysis was too thin, the dataset specifications were missing, there were more errors, and someone asked why we hadn't used RuCoLA. Fair question, it does have related tasks. Okay, one last try. We expanded the analysis, published the stats, checked the wording (we'd been told more than once that we hadn't described things we had in fact described), and spelled out the connection to RuCoLA.

The next conference was AIST again. Three years later, we'd come full circle. Aaaand… rejected. This time “Yoda-like” was deemed too unscientific a way to describe unusual word order. One reviewer thought it was unscientific to adapt an actual test, even with all our caveats about the lack of clinical relevance and the study's other limitations. Someone else thought we were building a grammaticality classification dataset, in which case we'd merely made another RuCoLA. Oh, and this time someone wondered why we'd mentioned RuCoLA at all. The minds of reviewers move in mysterious ways.

So it's a [blog post]({% post_url 2026-09-03-measure-machines-as-human %}) now, and that's where it'll stay. The project started as a way to show what could be done with this kind of task. We'd need specialists to validate the test, and we don't have the resources to bring them in. That leaves us with quite a few limitations, which we've put in the post. Ideas, on the other hand, we have plenty of. Take the faux pas test, which checks whether you can tell when somebody's said something socially awkward. It's used to study social cognition in conditions such as autism and schizophrenia. How would an LLM answer? Would its answers change if we asked it to play a person with one of those conditions? If they did, how closely would they match people's answers? This test has 2 versions: for children and adults, while the test set we used had only one version. Come to think of it, what if we'd asked models to be five-year-olds in our own test? 🤔 Anyway, you can reach us at psytechlab24@gmail.com.

On the bright side, almost everyone on the team now has an OpenReview account. A whole saga in itself. Turns out one does not simply sign up for OpenReview. You enter your details, and it can take up to two weeks for someone to review them. An email address from a university OpenReview recognizes helps a lot. To sign up as an Independent Researcher, you have to know to type it into certain fields because there's no such option in the dropdowns. We found this out two or three days before the deadline. You can imagine how much we were sweating, and we weren't the only ones. Luckily the organizers said in the chat that they'd endorse us. All we could do was hope the link would arrive in time. As you've probably guessed, it worked out.

# A real course with our training bot

In a couple of weeks our partner Open Doors is running its [first course](https://socialcabinet.ru/vzlet-light-2026) to use our training bot. Afterwards we'll decide where to take it. We already know what we'd like to build, of course. More client types, and a way to see the same client across sessions. The question is whether we can build a course around the bot. We'll see what people say when it's over.

We've also submitted a short paper on the work to [CONVERSATIONS](https://2026.conversations.ws/) in Amsterdam. In the meantime, you can read the [story of how we built the bot](https://socialcabinet.ru/tpost/1009ydut51-istoriya-sozdaniya-ii-klienta-dlya-otkri).
