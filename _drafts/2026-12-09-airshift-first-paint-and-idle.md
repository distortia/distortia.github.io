---
layout: post
title: "What Still Blocks On Air"
date: 2026-12-09 09:00:00 -0500
categories: [engineering, typescript]
tags: [airshift, typescript, performance]
author: Nick Stalter
excerpt: "The catalog is its own chunk. Weather and headlines wait for an idle callback. On Air still waits on the crate and the YouTube player, not on the news."
image: /img/airshift-home.png
---

[Airshift](https://airshift.fly.dev) is personal web radio in the tab. The board used to hitch while the DJ got ready. I wrote about [keeping that board live](/airshift-keeping-the-board-live), including moving `stations.json` off the module that paints the shell. This is the rest of that split: what is actually off the critical path, and what On Air still waits for.

I do not have a before-and-after waterfall sitting around. The code is the measurement I still trust.

## A chunk is not a delay

The production build names chunks in `chunkNameFromId`. Catalog JSON, Kokoro and the speech modules, weather and news and the other board-data modules, and the visualizer each get their own file. Vendor is its own file too.

A separate file only leaves the first download if nothing static pulls it in. Weather, news, and the visualizer are still imported by the main module, so the browser fetches those chunks with the page. The split is for cache and parse, not for "later."

Two imports are actually dynamic:

- `stations.json` and `deep-cuts.json`, from `loadCatalog()`
- Kokoro, the first time the DJ needs a voice

`loadCatalog()` starts while the main module is still evaluating. `boot()` then waits on that promise before it fills the presets. The shell can be in the document. The dial cannot, until the catalog chunk arrives. That wait is the right one. A preset with no crate is not a station.

## Idle is for the world, not the song

After the presets render, wander prefetch starts immediately. A crate you might play should be warm. Headlines are not on that list.

`runWhenIdle` uses `requestIdleCallback` with a 2.5 second timeout, and a zero-timeout fallback where the callback does not exist. The idle batch is weather, news, local events, on-this-day, and the station spotlight. Those paint into the board when they land. None of them are awaited before On Air can be clicked.

## What On Air still waits on

You, the catalog, and the player.

The crate has to be there or there is nothing to queue. The YouTube iframe still has to load the id. Kokoro is not on this path. A break can be the local skeleton — backsell, station ID, frontsell — if the facts have not arrived. That policy is the other post. The idle callback is just how the optional lines get a chance before the song ends.

## What it feels like

The mast shows up, then the frequencies. Weather and a headline catch up if you are still looking. Hit On Air as soon as the dial is there. The song does not wait on Columbus.

**[Try it on airshift.fly.dev](https://airshift.fly.dev)** — reload, watch the presets fill, and go On Air before the weather line does.
