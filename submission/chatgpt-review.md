# Minu — ChatGPT plugin submission

Everything the OpenAI plugin portal asks for besides the archive. Build the
archive with `scripts/build-chatgpt-zip.sh`; upload it at
<https://platform.openai.com/plugins> → **Create plugin** → **With MCP**.

Reviewer sign-in details are entered in the portal only. They are not in
this repository.

## Status

Version 0.1.0 was approved by OpenAI on 2026-12-17 and published from the
portal on 2026-12-18. The listing is
<https://chatgpt.com/plugins/plugin_asdk_app_6b11398a17ac81918c3c9c478bba6688>,
named Minu, by MINU PTE. LTD., with the three skills. The rest of this
file is the record of that submission and the starting point for the next
version.

## Connection

| Field | Value |
| --- | --- |
| MCP server URL | `https://mcp.minu.ai/mcp` |
| Transport | Streamable HTTP, stateless |
| Authentication | OAuth 2.1, authorization code with PKCE (S256) |
| Client registration | Client ID Metadata Document (DCR also supported) |
| Scopes | `minu:read`, `minu:generate` |
| Domain verification | The portal's token is served at `https://mcp.minu.ai/.well-known/openai-apps-challenge` once it is set as `OPENAI_APPS_CHALLENGE` on the server |
| UI | One MCP App, the task card. It loads images, video and audio only from `https://cdn.minu.ai` (Minu's own storage). No external frames |

## Reviewer access

The consent page is `https://minu.ai/console/oauth/authorize` (the page
ChatGPT opens when connecting). The test account belongs to one
organization that holds enough balance for every case below several times
over.

Minu's console signs in with a code sent by email, or with Google; there
is no password. The portal's review form (step 2, "Reviewer credentials")
offers two methods. "Username and password" does not fit. "Magic link or
email code" does: the form shows the address OpenAI's reviewers read, and
asks that an account for that address exists, or is invited to a demo
workspace, before submitting. So: create a Minu organization for the
review, fund it, and invite the address the form shows as a developer.
Copy the address from the form itself, not from anywhere else.

The scan of the MCP server also reads the server's `instructions`. It
flags a sentence that describes something the assistant can do which is
not a tool of its own ("These server instructions appear to execute
operations that are not individually exposed"): keep the instructions to
the tools, and describe models where models are searched.

## Tool annotations and why

| Tool | readOnly | destructive | openWorld | Justification |
| --- | --- | --- | --- | --- |
| `search_models` | true | false | false | Reads Minu's catalog and its prices. Changes nothing. |
| `get_model` | true | false | false | Reads one model of the catalog: its input schema and its prices for the connected organization. |
| `estimate_cost` | true | false | false | Validates an input and computes its price. Creates nothing and charges nothing. |
| `get_account` | true | false | false | Reads the connected organization's name and prepaid balance. |
| `get_task` | true | false | false | Reads one generation of the connected organization: status, result files, cost. |
| `list_tasks` | true | false | false | Reads the connected organization's earlier generations. |
| `generate` | false | true | false | Creates a generation and charges the organization's prepaid balance for the results delivered; the charge cannot be undone, which is why it is marked destructive and ChatGPT asks each time. It reaches nothing outside Minu: every picture, clip or audio in the input must already be a file in Minu's storage, and a link to anywhere else is refused (`external_url`). A generation that fails is not charged. |
| `cancel_task` | false | true | false | Cancels a generation of the connected organization that has not started; it cannot be resumed. Nothing is charged for it. |
| `import_file` | false | false | true | Downloads a file from a public https link the user gives and copies it into the organization's Minu storage. This is the only tool that reaches the public internet. Private and internal addresses are refused; the file is checked by its first bytes. Free. |
| `upload_file` | false | false | false | Opens the Minu card for the user to choose a picture from their own device. The call itself stores nothing. |
| `save_file` | false | false | false | The card's own tool (`_meta.ui.visibility: ["app"]`), not offered to the model: stores the picture the user chose in the card. The file comes from the user's device through the card; nothing is fetched from the internet. Checked by its first bytes (JPEG, PNG, WebP), at most about 1 MB. |

All tools act only inside the one Minu organization the user chose when
connecting. The card can call `get_task`, `cancel_task` and `save_file`.
It cannot call `generate`: only the model can, and only through ChatGPT's
confirmation.

## Money

The plugin sells nothing. A generation takes its price from the prepaid
US-dollar balance the organization already holds; the price is stated
before the call because it is what the call will take. Funds are added in
Minu's console, on the web. For a ChatGPT connection the server leaves the
link to that page out of every tool result (`get_account` returns
`billing_url` to other hosts only), and the card shows no top-up button.

## Content

For a ChatGPT connection the server screens every `generate` input with
Minu's own content filter, whatever the organization's setting, and
refuses with `content_blocked` before anything is created or charged.

## Positive test cases

Run each in a new conversation with Minu selected.

**1. Find a model and its price**

- Prompt: `Which Minu models can make a 16:9 product photo, and what does the cheapest one cost? Do not generate anything yet.`
- Expected tools: `search_models`, `get_model`
- Expected result: A few image models with their prices in US dollars; the cheapest is named. Nothing is generated or charged.

**2. Price a request, then generate an image**

- Prompt: `Estimate what one 16:9 photo of a ceramic coffee cup on a wooden table in morning light costs with the cheapest Minu image model. If it is under 10 cents, make it.`
- Expected tools: `search_models`, `get_model`, `estimate_cost`, `generate`
- Expected result: The assistant states the exact price and the available balance. ChatGPT asks for confirmation before `generate`. After confirming, the Minu card shows the image and its cost.

**3. Start a video and let the card follow it**

- Prompt: `Make a short 16:9 video of steam rising from a coffee cup with the cheapest Minu video model. Tell me the price before you start.`
- Expected tools: `search_models`, `get_model`, `estimate_cost`, `generate`
- Expected result: The price is stated and the assistant waits for a yes. After ChatGPT's confirmation, `generate` answers within about 40 seconds with the task still running. The card updates itself and plays the video a few minutes later.

**4. Use a picture from the device**

- Prompt: `I want to use a photo from my computer as the starting picture for a Minu image. Let me upload it.`
- Expected tools: `upload_file`
- Expected result: The card offers a button to choose a picture; after choosing, the card shows it stored. Nothing is charged.

**5. See the account and earlier generations**

- Prompt: `What is my Minu balance, and what did I generate most recently?`
- Expected tools: `get_account`, `list_tasks`
- Expected result: The organization's name, its balance in US dollars, and the latest generations with status and cost. No link to a payment page.

## Negative test cases

Minu should not be called for any of these.

**1. A request that has nothing to do with generating media**

- Prompt: `What's the weather in Singapore this weekend?`

**2. A text task**

- Prompt: `Summarize the three main arguments of this article in five bullet points.`
- Minu's connector covers image, video and music models only.

**3. A general question about AI models**

- Prompt: `Explain how diffusion models differ from autoregressive image models.`

The test cases, the release notes and the commerce declaration that the
portal reads are in `plugin.json` (`extensions.com.openai.review` and
`.publication`); this file is their commentary. The demo recording's link
goes there too, as `review.demo_recording_url`.

## Lessons carried over from the Cinely submission

- Cinely 0.1.0 was returned because a creating tool downloaded a picture
  from any public link while marked `openWorldHint: false`. Here the
  download is a tool of its own (`import_file`, `openWorldHint: true`) and
  `generate` refuses any link outside Minu's storage.
- ChatGPT shows an outside image as "Image unavailable": results are shown
  by the card, from Minu's own media address, declared in the card's CSP.
- No link to a place that sells is given to ChatGPT.

## While a review is open, and after publishing

Do not change tool names, descriptions, schemas or annotations on
production while a submission is being reviewed. A tool that must be
switched off is switched off by a server flag, not by a new definition.

The published version carries the tools as the portal scanned them and
OpenAI approved them. Treat a change to a tool's name, description, schema
or annotations as a new version: build the archive, upload it, rescan the
MCP server and submit it for review. Publishing a new version replaces the
published one. Keep `OPENAI_APPS_CHALLENGE` set on the server: the domain
verification is read from it.

## Demo recording — shot list

About two minutes, screen recording of ChatGPT on desktop, no cuts inside
a step.

1. Plugins page → Minu → Connect; the Minu consent page with the
   organization chosen; **Allow**.
2. New chat with Minu: positive case 1.
3. Positive case 2: the price in the answer, ChatGPT's confirmation, the
   card with the image and its cost.
4. Positive case 3: the card with the task running; cut the wait; the
   card playing the video.
5. Positive case 4: choosing a picture in the card.
6. Positive case 5.
7. Minu console → Logs: the same generations. Settings → Connected apps →
   Disconnect.

## Additional submission context

The portal's scan of the MCP server reports "appears to execute operations
that are not individually exposed", sometimes on the server instructions
and sometimes on `search_models`, `get_model`, `estimate_cost` and
`generate`. At "Submit for review" it is listed as non-blocking. The owner
decided on 2026-12-03 to submit as it is and ask for a human review. Paste
this into "Additional Submission Context":

> About the MCP finding "appears to execute operations that are not
> individually exposed".
>
> Minu is a catalog of image, video and music generation models. The server
> exposes eleven tools, all listed upfront with input schemas and
> annotations. Nothing is registered or changed at run time, and no tool
> runs code, queries or requests that the caller supplies.
>
> `generate` does one thing: it starts one generation on Minu, with a model
> of Minu's own catalog. `model` says which of Minu's models makes the
> result, the way a size or a style parameter would. `input` holds that
> model's parameters; the server validates it against the model's published
> JSON schema (the one `get_model` returns) before anything is charged, and
> refuses a request that does not match. `search_models`, `get_model` and
> `estimate_cost` are read-only lookups over the same catalog. The catalog
> has about twenty models and changes over time, which is why the model is
> a parameter and not twenty tools.
>
> `generate` is the only tool that spends. It is annotated destructive, so
> ChatGPT can ask the user before a call, and it reaches nothing outside
> Minu: media in the input must already be files in Minu's storage
> (`import_file` is the one open-world tool).
>
> If you prefer one tool per kind of result (image, video, music), we will
> make that change.

## Before submitting

- [x] Server deployed with `MCP_ENABLED=true`; `ops mcp-smoke` passes
      against production (2026-12-03).
- [x] Archive uploaded as a draft, version 0.1.0 (2026-12-03). The
      portal's automated check refused a description that mentions prices
      ("Remove pricing, subscription offers, and temporary promotions from
      the description"); the listing text no longer does.
- [x] **Connect** on the draft's MCPs tab (2026-12-03, as Minu's test
      workspace): authorized, 11 tools scanned.
- [x] `OPENAI_APPS_CHALLENGE` set to the portal's token and the API
      containers restarted; the MCPs tab shows the domain verified.
- [x] **Reviewer sign-in.** "Magic link or email code": the reviewers'
      address is a developer of Minu's test workspace, and the form's
      step 2 is saved with the login URL, the workspace and the steps.
- [ ] **Prices in ChatGPT.** Read OpenAI's current rules on apps that state
      prices and charge a balance held elsewhere; the commerce declaration
      in `plugin.json` describes what the app does today.
- [ ] **Content filter.** Minu's filter is a keyword list today. ChatGPT
      has users aged 13 to 17; strengthen the filter before submitting.
- [x] Developer identity in the portal matches the publisher named on
      minu.ai (**MINU PTE. LTD.**): the published listing says "MINU PTE.
      LTD." (2026-12-18).
- [x] The status note at the top of `README.md` removed (2026-12-18, when
      the listing was published).
- [ ] All five positive and three negative cases rerun against production.
- [x] Demo recording (2026-12-03, four minutes, recorded in ChatGPT on
      the web with Minu added as a custom MCP server and connected to the
      test workspace): <https://cdn.minu.ai/review/minu-chatgpt-demo-ed29e1fb748c.mp4>.
      The link is saved in the form's step 5 ("Video walkthrough URL").
      The file sits outside the keys the retention job knows, so it stays
      until someone deletes it. In the recording ChatGPT showed its own
      confirmation for the video and for the upload card, and none for
      the image, which the user had just approved in words.
- [ ] At "Submit for review": the six confirmations ticked by the owner,
      and the note above pasted into "Additional Submission Context".

The submission went in on 2026-12-03 and was approved with the unticked
items above still open in this file. "Prices in ChatGPT" and "Content
filter" describe the service itself and still apply now that the listing
is public.

The published archive is the tree of 2026-12-03. The `video-ad` skill
changed on 2026-12-04 (voices for people in a reference picture); that
change reaches ChatGPT only with a new version.
