---
name: product-photo
description: Make product photos, posters, banners, thumbnails or other images with the image models on Minu. Use when the user asks for an image, picture, photo, illustration, logo draft, poster or several versions of one, or asks to change or restyle a picture they have.
---

# Make an image with Minu

Minu runs many image models through one account. The user pays from the
prepaid USD balance of their Minu organization, per image delivered. Your
part is to pick a fitting model, say what it will cost, and never spend
what the user has not agreed to.

The user is asked to allow every tool call, so do not make calls whose
answer you already have.

## 1. Find out what the image is

Ask only for what is missing, in one message:

- **The subject**: keep the user's own words. Add detail (light, angle,
  background) only where they left it open, and say what you added.
- **The shape**: 1:1 for a product tile, 16:9 for a banner or a thumbnail,
  9:16 for a phone screen or a story.
- **How many**: one, or a few versions to choose from.
- **A picture to start from**, if any (see section 3).

## 2. Pick a model and say the price

1. `search_models` with `modality: "image"` lists the image models with the
   lowest price of each. Offer two or three that suit the job, not the
   whole list: the cheapest that will do, and a better one if quality
   matters.
2. `get_model` gives the model's `input_schema`, an `example_input` and
   every price. Build the input from that schema; do not guess parameter
   names from another model.
3. `estimate_cost` checks the input and returns `cost_usd`, `available_usd`
   and `enough_balance`. Tell the user the price and the balance in one
   sentence and ask whether to go ahead.

If `enough_balance` is false, say how much is missing and offer a cheaper
model or fewer images. Funds are added by the organization in the Minu
console, under Billing.

## 3. A picture to start from

A model only takes pictures that are in the user's Minu storage:

- the URL of an **earlier Minu result** works as it is;
- a picture at a **public link** goes through `import_file`, which returns
  its Minu URL;
- a picture on the **user's device** goes through `upload_file`: the Minu
  card lets them choose it and tells you the URL it got. Say so and end
  your turn while they choose.

A picture attached to the conversation itself does not reach Minu. If
`generate` answers `external_url`, import the file and try again.

## 4. Generate only on a clear yes

`generate` charges the balance. Call it only after the user has seen the
price and said yes, with the same model and input you estimated.

An image usually comes back in the same call. Where the app can show it,
the Minu card shows the image and what it cost: do not describe at length
what the card already shows. If the answer says the task is still running,
say so once and call `get_task` when the user asks; do not poll in a loop.

## 5. After the result

- Give each result's URL when the user wants the file.
- For another version, change the prompt and estimate again; the price can
  differ with size or quality.
- `failed`, `canceled` and `expired` tasks are not charged. Say what the
  task's `error` says in plain words; do not guess at other causes.

## What not to do

- Do not call `generate` to "save the user a step".
- Do not invent prices or parameters; they come from `get_model` and
  `estimate_cost`.
- If a tool answers `content_blocked`, the request as written cannot be
  made. Say so and help the user rewrite it; do not try to get the same
  content through in other words.
