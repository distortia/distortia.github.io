---
layout: post
title: "Wandering Past the Curated Crate"
date: 2026-12-07 09:00:00 -0500
categories: [engineering, typescript]
tags: [airshift, typescript, youtube, radio]
author: Nick Stalter
excerpt: "Wander adds songs beyond the curated seed without turning the hour into a broken shuffle. The pool can arrive late. The song that is on does not move."
image: /img/airshift-home.png
---

[Airshift](https://airshift.fly.dev) is personal web radio in the tab. Each station starts from a crate I actually picked. That crate is not big enough for a station you leave on. I wrote about [keeping the board live](/airshift-keeping-the-board-live). This is how the hour grows past the seed without sounding like a shuffle that forgot the format.

## The seed is the compass

Wander is on by default. It does not apply to The Wire, OC ReMix, or Yours — those hours are already a mount, a channel, or a list you pasted. Deep cuts stay on the deep-cut crate. Hits and Mix may grow.

While the extra pool is empty, the queue prefers the seed. There is something to play before the network answers. Once the pool is warm, seed and wander are one bag. The seed is what the hour is *about*. It is not a block of songs you have to finish before anything else is allowed.

That rule is `preferSeedFirst`: wander on, a non-empty seed, library not deep, and a still-empty pool. Otherwise the hour does not get a special opener.

## Fetch, then forget the network

The expand call is one GET, `/airshift/crate-expand`, with the station and the crate. The reply is capped, and a track without a video id, artist, and title is dropped. A bad response is `null`. The hour keeps the seed.

A good pool is stored in IndexedDB, keyed by station and crate, and remembered in memory so the next tune does not hit the database first. The cache also stores a fingerprint of the seed ids. Edit the crate and the fingerprint misses, the old pool is deleted, and we ask again. Same crate, same seed: the cached tracks come back and the fetch does not run.

Banned and dampened artists are folded out of the extras when the lists merge. Duplicates of the seed are dropped. Deep-only mode never merges wander in.

## What we will not do mid-song

The pool often lands after On Air. `refillAroundCurrent` rebuilds the rest of the queue and passes `keep: current()`. The track that is playing stays at the front. A late expand does not skip you, and it does not restart the embed.

A dead video is the other failure. The embed errors, we log it, POST the id to `/airshift/video-id-bad`, and advance. That is a skip, not a new hour. The generation check still applies: if you tuned away while the error was in flight, the skip does not play on the new station.

Previewing another station on the dial prefetches *that* station's pool. It does not pour those tracks into the queue you are hearing. Same rule as browsing the dial: look around for free, commit when you Tune.

## What it feels like

On Air on a crate you know. The first songs are the ones from the crate. A little later the hour is wider, still the same song, still the same station. If wander is off, the status line says so and the hour stays on the crate.

**[Try it on airshift.fly.dev](https://airshift.fly.dev)** — pick a format, hit On Air, and leave it.
