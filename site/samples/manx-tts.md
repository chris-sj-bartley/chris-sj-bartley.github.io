---
layout: default
title: Manx text-to-speech
description: >-
  A demonstration of the Gaelg AI text-to-speech system speaking Manx Gaelic.
permalink: /samples/manx-tts/
---

<style>
  .video-embed { max-width: 340px; margin: 1.4rem auto; }
  .video-embed .ratio { position: relative; padding-bottom: 177.78%; height: 0; }
  .video-embed iframe {
    position: absolute;
    inset: 0;
    width: 100%;
    height: 100%;
    border: 0;
    border-radius: 12px;
  }
</style>

<header class="page-header">
  <h1>Manx text-to-speech</h1>
</header>

A demonstration of the Manx Gaelic text-to-speech system I built for
<a href="https://gaelgai.im">Gaelg AI</a>. You type or paste Manx text and the
model reads it aloud in a choice of voices. The short below shows it in use.

<div class="video-embed">
  <div class="ratio">
    <iframe src="https://www.youtube.com/embed/3GyQQlM79bc"
            title="Manx text-to-speech demonstration"
            loading="lazy"
            allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
            allowfullscreen></iframe>
  </div>
</div>

<p>
  Prefer YouTube? <a href="https://www.youtube.com/shorts/3GyQQlM79bc">Open the
  video</a>, or try the system yourself at <a href="https://gaelgai.im">gaelgai.im</a>.
</p>

<p>
  This video shows v1. To hear it side by side with the newer v2 (Orry) model, see
  <a href="{{ '/samples/manx-tts-orry/' | relative_url }}">v1 and v2 compared</a>.
</p>
