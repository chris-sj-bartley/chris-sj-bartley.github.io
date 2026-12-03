---
layout: post
title: "What's the point of speech and language technologies: creating a searchable corpus of spoken Manx."
date: 2026-12-03
description: "What's the point of speech and language technologies: creating a searchable corpus of spoken Manx."
crosspost: true   # propagate this post to the Gaelg AI blog
---

## What's the point?

What is the point of speech and language technology? The obvious answer is: it depends... It depends on who you are, the problems you face, and what you need the technology to do. For an avid traveller, translation tools are often indispensable. For a business, it may be about automating workflows or engaging with customers. Or, if you're my friend Luke, you use Alexa to pop the kettle on, saving yourself an arduous 5-metre trek to the kitchen.

What about endangered languages? What do their communities need from technology, if anything? I ask myself this question a lot, partly as a consequence of my PhD work, but also because I feel it's in some way tied to my identity, being a (not so good) speaker of Manx Gaelic from the Isle of Man. I can't claim to be close to an answer, but I do feel I've picked up a few experiences along the way that may be slightly interesting or relatable to those building things. 

<div style="margin: 1.6rem 0; padding: 0.9rem 1.2rem; border-left: 3px solid rgba(127, 127, 127, 0.5); background: rgba(127, 127, 127, 0.08); border-radius: 0 6px 6px 0;">
  <p style="margin: 0;"><strong>Verschlimmbesserung</strong> <span style="opacity: 0.7;"><em>n.</em> (German)</span></p>
  <p style="margin: 0.35rem 0 0; font-style: italic;">an honest attempt at improvement that ends up making things worse</p>
</div>

Modern technology is particularly prone to *Verschlimmbesserung*, and nowhere is this more evident than at the intersection of AI and endangered languages. For instance, large tech companies regularly claim support for endangered languages long before the technology becomes useful to the people who speak them. This means mistakes, and in a language with few speakers, there may be nobody around to spot them. The output may then end up being treated as a source of truth, with errors being passed on to learners. There are many more specific examples of harm, too many to list in fact, and not only from big tech, but also from independent researchers and linguists who have the best of intentions.

Going into my PhD, I was determined to avoid such a thing. But I'm a techno-optimist, and I often get overly excited about what speech and language tools can do. And like the proverbial toddler with a hammer, I find myself defaulting to similar habits to those I like to criticise. I've made mistakes as a result, some of which I can't go into, and some I can:

A few months ago, I finished developing [*Gaelg AI*](https://gaelgai.im/), a platform hosting a collection of AI-powered speech and language tools for Manx. Whilst it didn't go terribly, it didn't get the reaction I had hoped for. Media outlets that had covered my work before weren't interested, and more importantly, Manx speakers weren't as enthusiastic as I was about these new toys. I had spent so long working on them that, though I hadn't admitted it to myself, I had come to think they were rather good.

It wasn't until the hubris had passed that I realised I hadn't stopped to ask: *what's the point of all this?* I'd been so absorbed in whether these tools *could* be built that I hadn't asked whether anyone actually needed them, and if so, what for. I thought I knew that the technologies themselves are not as important as the problems they solve, but I have found that "knowing" this and learning it through experience are two very different things.

## The problem: decades of recordings you couldn't search

During one of my Manx classes, I noticed my teacher was leaning heavily on the [*Manx Corpus*](https://corpus.gaelg.im/) (a digital collection of Manx text) to explain things to the class. With it, you can search for a word or phrase, and the corpus returns a list of occurrences, showing the prevalence of your search, as well as the linguistic context in which it naturally occurred. I thought, *what an amazing resource*, and *wouldn't it be great if we had the same thing for speech?* 

Over decades, the Manx community has built up an incredibly large digital collection of audio for a language of its size, consisting of over 350 hours of speech (that I know of) from radio broadcasts, recorded conversations, text readings, and language-learning material. But, if you wanted to hear how a particular word or phrase is used by real speakers, there was no practical way to find it. So, I set about trying to fix this.

## Creating a searchable speech corpus for Manx

The first issue I ran into was that only around 10% of these recordings have been transcribed by Manx speakers, which presents an obvious problem if you want to search audio with text. Then there is the problem of timestamping, since indexing audio files with a text query requires precise timestamps for each word. 

Using the automatic speech recognition (ASR) and forced alignment tools hosted on [*Gaelg AI*](https://gaelgai.im/), I transcribed each recording and then ran it through the forced aligner to get word-level timestamps. ASR does make mistakes, of course, so I wanted a way to sort and filter transcriptions by how reliable they were likely to be. For now, I've transcribed the same recordings with a separate ASR system, and measured their agreement in character error rate (CER) as a proxy for confidence. Obtaining a more direct measure is something I intend to come back to.

With this, I had the main ingredients of a searchable corpus, but I still had nowhere to host it. I reached out to the creators of the Manx Corpus with a demo extension, and luckily, they were happy to build it into their site. For the first time, anyone could search the spoken archive as easily as the written one, and click straight through to hear the exact moment a word was said.

## How to use it

The speech corpus is available [here](https://speech.gaelg.im/speech).

You type a word or phrase, and the search returns every instance in which it is spoken, with a transcript showing it in its surrounding context. Each result has a timestamped link that takes you to the precise point in the original recording where it is said.

The corpus covers **11,903 recordings, 353 hours** in total.

<figure style="margin: 1.4rem 0; text-align: center;">
  <img src="{{ '/assets/images/blog/manx-speech-corpus/search-ayns-y-gharey.png' | absolute_url }}" alt="Search results for ayns y gharey, showing 154 matches in 64 recordings, each with a timestamp and the phrase highlighted in its transcript" style="max-width: 100%; height: auto; border-radius: 8px;" loading="lazy">
  <figcaption style="font-size: 0.85em; opacity: 0.7; margin-top: 0.4rem;">Searching for <em>ayns y gharey</em> ("in the garden") finds 154 matches across 64 recordings.</figcaption>
</figure>

## Who it's for

I hope the speech corpus can serve as a useful resource for Manx learners who want to hear a word or phrase used in real speech, by many different speakers. Perhaps also language teachers looking for examples, researchers studying the language, and anyone else who is interested in Manx.

## Thank you

The search is free and open to everyone. But none of it would exist without the people who created these recordings: the broadcasters, speakers, readers and teachers who, over decades, have put a huge amount of work into recording Manx and sharing it. This tool only makes their work easier to find. Every result links back to the original recording.

[Try the search](https://speech.gaelg.im/speech).
