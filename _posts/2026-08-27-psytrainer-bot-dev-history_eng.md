---
layout: post
title: "How Psytechlab built an AI therapy client for Open Doors"
use_math: false
lang: en
permalink: "/2026/08/27/psytrainer-bot-dev-history.html"
---

_This post was originally published on the [Open Doors website](https://socialcabinet.ru/tpost/1009ydut51-istoriya-sozdaniya-ii-klienta-dlya-otkri)._

# Why build an AI therapy client?

It seems like everyone's building therapy bots with big data. Far fewer people have tried turning the idea around and using AI to play the client. Who needs a bot that comes to you for therapy, anyway?

A lot of new therapists get nervous. Will they be able to help? What if the client is particularly hard to work with? We all second-guess ourselves when we're starting out, and that's where a simulated client could come in handy. It gives the therapist a chance to sit in that chair and get a feel for what's coming. Having some idea of what to expect makes the prospect a little less scary. You can make mistakes without worrying that you've hurt the bot, then talk them over with your supervisor. By the time a real person comes in, you've got a little experience to hang on to.

# Do we still need to train therapists if more people are turning to AI for help?

Research suggests that AI can handle straightforward requests well, sometimes well enough to stand in for an “incompetent” therapist. It still struggles with skills that are central to therapy, like empathy, and with problems that take more than a session or two. New therapists are under pressure to build up their skills quickly. A simulator can give them somewhere to practice running a session while they're getting started.

# Our first attempt at a client bot

In surveys within Open Doors, aggressive clients came up most often among the client types people found difficult. Hardly a surprise. Put yourself in the shoes of a new therapist who's already feeling unsure, then throw in insults, blatant manipulation, and resistance from the client. At that point, you're doing well just to stay in your role and avoid taking the bait. Helping the client is a tall order.

We began by sketching a profile of a typical aggressive client, including things they might say and the tactics they might use. We drew on the counseling literature and on Vera Dementyeva's expertise. Once we had the profile, we built a first version and started testing it. It certainly came across as aggressive. In fact, it was a wall of insults, swearing, and manipulation, no matter what the therapist said. Good luck getting it to tell you why it had come in.

By the time we'd found a balance that let a session actually take place, it was October 2025 and time for Open Doors.CONF. We decided to show the bot to a wider audience. We'd never had to run the service for an unknown number of people before, and with therapists at all levels of experience in the room, we wanted to see how the bot would hold up. Nearly 100 people tried it. The feedback averaged 4 out of 5. People saw the potential for training and pointed out where it fell short. One problem stood out. The bot was aggressive in exactly the same way every time.

# Round two

For the second round, we put together a focus group of Open Doors supervisors. We wanted to give the aggressive client more range, add new client types, and run experiments with a proper protocol so we could trust our conclusions. Whether a client feels repetitive is fairly subjective, so we needed several people to weigh in.

At the same time, we reworked the bot's architecture and ended up with something rather human. We gave it a dedicated personality module with basic character traits, the main problem that brought the client to therapy, and memories tied to that problem. We also built several versions of the mechanism that controls how it behaves over the course of a session. And we made it more resilient to interruptions. At the conference, some people had lost their sessions to technical glitches elsewhere in the system.

Once we started getting a handle on the repetitiveness, we took on a second client type, an anxious client. When we'd written up the profile, our technical colleagues couldn't see what would be so difficult about this one. But it's easy for a new therapist to let an anxious client take the lead. Before long the session turns into an endless monologue, with the client circling one problem after another and the therapist seemingly there to keep them company.

# Anxious and aggressive clients

We described the anxious client the same way we'd described the aggressive one. What came out of that was a reusable template for typical client behavior. Because it was developed alongside the bot, the profiles are easy to swap in and out. That saved us a lot of time on the anxious client and should save us more as we add new types. The templates on their own would be of little use in teaching theory. They're essentially tables with a description of a behavior, the therapist's line that triggers it, and the client's response.

So far, the focus group has found the two types easy to recognize, and they're behaving the way we intended. We've managed to vary what brings the client in and which behaviors show up when. Now we're working on the bot reaching for the same lines too often. We're preparing a paper to document the work and plan to present it at several research conferences, including some abroad.

Right now the bot can run a single session with a given character. Our next big step is to let therapists see that same character across multiple sessions. All we have to do is figure out how to simulate what happens in the character's life between appointments. It's an ambitious job, and we think we can pull it off.

There's more to the story. We'll keep you posted!
