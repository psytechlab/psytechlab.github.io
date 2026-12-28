---
layout: post
title: "Devlog 8. Boo! Did I scare you?"
use_math: false
lang: en
permalink: "/2026/07/31/devlog-8-boo.html"
---

Don't be scared. It's an old meme. We haven't forgotten about you, either. Things have been so hectic that we looked up and it was nearly August. Hope you've been making the most of your summer. If you haven't, you've still got a whole month to catch up. As for us, here's what happened in the six months since our last post.

# CLPsych 2026

This year we actually caught the start of the shared task where ML folks build models for mental health problems. It's right up our alley. Our team lead first spotted it back in 2019 and kept remembering it just as it was wrapping up.

This year's data came from timelines of posts by Reddit users. There were three tasks.

1. Identify the components of each state under a given framework and estimate their intensity.
2. Find moments of emotional tension and abrupt shifts along the timelines.
3. Generate a descriptive summary using the framework and another summary of how things changed over time.

The framework is called MIND, and it treats mental health as something that changes over time. Its unit is the *self-state*, made up of Affect, Behavior, Cognition, and Desire (ABCD). Each component breaks down into more specific subcomponents that describe what the person is experiencing. A self-state can have either an adaptive or a maladaptive valence. A single post gives you one snapshot in those terms. Put the posts in order and you can see how the person's state changes. The first task was to predict that breakdown.

The second task was about spotting changes over time. Emotional tension is pretty much what you'd imagine. Things build up from “I've got an exam tomorrow and I'm so nervous” to “oh god I can't sleep, somebody help, I'm going to lose it” to “yaaaay, I passed!! I passed!!!” A shift happens when two consecutive posts show a sudden change in mental state. There's a metric under the hood that measures it.

For the last task, the idea was to use the results of the first two to put together a summary of what was going on with the user in MIND terms.

We tackled it in pieces. For the first task, we used two BERT models to handle both valences. The annotated data paired a long post with a highlighted passage, the *evidence* for one of the subcomponents. We split the post into sentences, had the first model predict a subcomponent for each, then aggregated the predictions. The second estimated intensity on a scale from 1 to 5 as a regression task. We were particularly interested in the second task because we'd like Kitoboy to do something similar. We tried representing posts with features from different models, including emotion features, and tried specialized models such as [Tempoformer](https://github.com/ttseriotou/tempoformer/) and HoRoBERT. Our scores stayed low. Funnily enough, one of the organizers had developed Tempoformer, and it later turned up as a baseline. The official baseline did ridiculously well. We'd used the official code from the earlier paper and still couldn't get those numbers. Weird. For the third task, we kept things fairly simple and tried a few prompting strategies.

We finished low in the overall standings. We'll see what we can do with that starting point next time. Our [system paper]({{ '/assets/pdfs/buyanovPsytechlabCLPsych20262026.pdf' | relative_url }}) was accepted, though, so you can read about the pipeline and our analysis of why it didn't take off. We think that analysis is the most valuable part of the paper, and the reviewers singled it out too. It's also the first international paper with Psytechlab's name on it.

# Psytechlab goes to school

In June our colleague Katya Mazurina defended her master's thesis on how large language models perform on our pre-suicidal and anti-suicidal signal dataset. That's right, we now have a whole master's graduate on the team. Katya fine-tuned classifiers with LoRA that comfortably beat our original BERT models. Macro-F1 went up by 6 points for the exact pre-suicidal classes and by 3 for the exact anti-suicidal classes. GPT-5 matched the BERT models with prompting alone, and DeepSeek-R1 was hot on its heels. Katya also compiled a list of linguistic markers from the literature and checked whether they could distinguish the texts at the level of individual signals. Her committee gave the thesis an excellent grade, 90 points. Congratulations, Katya!

At the end of last year we put out a call for anyone who wanted to work with us. A project coordinator at ITMO got in touch, and we ended up handing over five whole projects for students to work on as part of their placements. The [MCP server for Kitoboy](https://github.com/psytechlab/kitoboy-mcp) made it across the finish line, so we can now play around with agents on our main task. We also have results for a tool that splits complex sentences into simpler ones. We'd like to expand the gold-standard and training sets before turning it into a paper. Two projects are in limbo. One looks at what incels have in common in their pasts. The other builds a [journal of happy memories](https://github.com/psytechlab/YourGoodMemo) from chat histories. Our newest teammate, Ira Samsonova, a student at St Petersburg State University, has since picked up the journal project.

Naturally, the students who work with us turn their projects into coursework. If you'd like to do the same, drop us an email.

# Our collab with Open Doors

We've mentioned our training bot for therapists before. Here's what it's for. A lot of new therapists get nervous before their first session. A real person is about to walk in with real problems, and it's your job to help them. Clients sometimes have only a hazy idea of how therapy works. They might get upset and expect you to hand them a solution to a problem they haven't even told you about, or treat the session like a catch-up with their best friend. When you're just starting out, that's a lot. We're building the bot so therapists can get some practice with these “difficult” clients and feel a little less shaky when they meet one for real.

At the heart of the bot is a profile of how a typical client of a given kind behaves. Our own research suggested that new therapists were most nervous about aggressive and anxious clients. We used the literature and advice from experts to describe both types, then tested several LLM-based engines to drive their behavior. We spent a long time trying to collect real sessions with those types of clients, but it never came together. A lot of therapists were worried about crossing an ethical line. Getting an ML system to behave realistically is hard without real data, so we worked with a focus group of seasoned therapists instead. The results are encouraging.

We're writing up the results now. Once the paper is out, we'll post about the bot's architecture and the results in more detail. We're also hoping that Open Doors will run its first training program using the bot in the fall.

Open Doors also asked us to build a local transcription app. We gave it the modest name *Quiet Secretary*. Therapists sometimes record sessions to go over them later or discuss specific moments with their supervisors. Professional standards restrict sharing sessions with third parties, which is the problem we ran into above. Most transcription apps run in the cloud. That's a third party, so those apps are out. Ours does the whole job locally. The trade-off is speed. It's slow, and for this use case that's fine. Therapists rarely record every session and can leave the transcription running in the background while they see their next client.

At this point, all one and a half of you reading this are thinking, “I could build you a transcription app in Claude Code in five minutes. Some achievement.” Well, dear readers, Claude Code is still a bit of a mystery to many therapists. Imagine your job is working with people, and suddenly you need a VPN, a way to pay, and a program to install. You'd also have to know you could use it to build the thing in the first place. Our version takes the hassle out of it. Download it, click, and off it goes. People still appreciate that.

# What we're working on now

We're back to working on our psychology benchmark. Right now we're building a calibration set for models that evaluate translation quality, since most of the datasets in the benchmark will be translations. Nobody stocked the shelves with Russian data. We're also working on a synthetic data generator for detecting personal information. We'll be asking therapists and clients whether they'd share anonymized sessions with us. And we're still playing with the MCP server for Kitoboy to see how agents might help analyze social media accounts. For now it's just play. Who knows, we might get another benchmark out of it.
