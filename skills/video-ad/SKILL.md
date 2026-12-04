---
name: video-ad
description: Make a short video with the video models on Minu, from a text idea or from a first-frame picture, and join clips or add music to them. Use when the user asks for a video, clip, ad, reel, animation of a picture, a video with a song or a voice-over on it, or several clips merged into one.
---

# Make a short video with Minu

Minu runs video models through one account and charges the prepaid USD
balance of the user's Minu organization for each video delivered. A video
costs far more than an image and takes minutes, so the price and the plan
are agreed before anything runs.

The user is asked to allow every tool call, so do not make calls whose
answer you already have.

## 1. Plan the video

Ask only for what is missing, in one message:

- **What happens**: one clear action per clip. A model makes one clip of a
  few seconds; a longer video is several clips joined (section 5).
- **The shape**: 16:9 for a screen, 9:16 for a phone.
- **A first frame**, if the look matters: a product or a character stays
  the same far better when the clip starts from a picture than when it is
  only described. The picture can be made first with an image model.
- **Sound**: some models produce sound with the picture, some do not;
  `get_model` says which parameters a model has.
- **A voice**, if someone speaks and the same person appears in more than
  one clip: some models take `voices`, a named voice for each person in a
  reference picture, in the order of the pictures. The schema lists the
  voices and says what each sounds like. Without it the model picks a
  voice again for every clip, so a character may not sound the same twice.
  A voice needs a picture of the person; with none, describe the voice in
  the prompt instead.

## 2. Pick a model and say the price

1. `search_models` with `modality: "video"`.
2. `get_model` for the one or two that fit: read the `input_schema` for
   the lengths, sizes and inputs it takes, and the prices.
3. `estimate_cost` with the real input. Tell the user `cost_usd` per clip,
   the total for all the clips you plan, and `available_usd`.

Agree the whole plan and its total before the first clip. If the balance
covers only part of it, say how many clips it covers.

## 3. Pictures and clips given to a model

Anything passed in an input must be a file in the user's Minu storage: the
URL of an earlier Minu result as it is, a public link through
`import_file`, or a picture from the user's device through `upload_file`
(the Minu card lets them choose it). A file attached to the conversation
does not reach Minu.

## 4. Generate, then wait once

Call `generate` only after a clear yes. A video does not finish in the
call: the answer comes back with the task still running and a `task_id`.

- Where the app shows the Minu card, it follows the task by itself and
  plays the video when it is ready. Say once that it takes a few minutes
  and end your turn.
- Without a card, call `get_task` when the user asks or comes back. Never
  call it in a loop.

Start the clips of a plan one after another only if the user agreed to
the total; each `generate` call is one clip and one charge.

A task that fails is not charged. Say what its `error` says, then offer to
try again or to change the prompt.

## 5. Join clips and add sound

Two tools run as models, through `generate` like any other. Estimate them
first as well.

- `minu/video-merge` joins 2 to 10 clips in the order given in
  `video_urls`. Clips of different sizes are fitted to the first one.
- `minu/video-add-audio` puts a song or a voice on a video: `video_url`,
  `audio_url`, and `mode` (`replace` drops the video's own sound, `mix`
  keeps it under the new one).

Use the URLs of the results you just made. `get_model` gives their limits.

## What not to do

- Do not start a clip the user has not agreed to pay for.
- Do not promise a length or a size a model does not list in its schema.
- Do not retry a refused prompt in other words: on `content_blocked`,
  say so and help the user change the idea.
