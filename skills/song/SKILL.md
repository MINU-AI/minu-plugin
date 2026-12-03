---
name: song
description: Make a song, a jingle or an instrumental with the music models on Minu, and put it on a video. Use when the user asks for a song, music, a jingle, a backing track, lyrics set to music, or music for a video they made.
---

# Make a song with Minu

Minu runs music models through one account and charges the prepaid USD
balance of the user's Minu organization for each track delivered.

The user is asked to allow every tool call, so do not make calls whose
answer you already have.

## 1. Find out what the song is

Ask only for what is missing, in one message:

- **What it is about**, or the user's own lyrics. Keep their lyrics as
  written; do not rewrite them unless asked.
- **How it sounds**: genre, mood, tempo, a voice or an instrumental.
- **How long**, where the model lets you choose.

## 2. Pick a model and say the price

1. `search_models` with `modality: "music"`.
2. `get_model` for the model you will use: the `input_schema` says whether
   it takes lyrics, a style description, a length, and how many tracks one
   request returns.
3. `estimate_cost` with the real input. Tell the user `cost_usd` and
   `available_usd` in one sentence and ask whether to go ahead.

## 3. Generate only on a clear yes

`generate` charges the balance. A song takes a minute or more, so the call
usually answers with the task still running.

- Where the app shows the Minu card, it follows the task and plays the
  song when it is ready. Say once that it takes a few minutes and end your
  turn.
- Without a card, call `get_task` when the user asks. Never in a loop.

A request can return more than one track; each delivered track is charged
as `estimate_cost` said. A task that fails is not charged.

## 4. Put it on a video

`minu/video-add-audio` runs through `generate`: give it the `video_url` of
a Minu video and the `audio_url` of the song, with `mode: "replace"` to
drop the video's own sound or `mode: "mix"` to keep it underneath. Estimate
it first, like any other model.

## What not to do

- Do not generate again "to get a better take" without asking: every
  request is charged.
- Do not ask for a song in the voice or the style of a named artist if the
  tool refuses it (`content_blocked`); help the user describe the sound
  instead.
