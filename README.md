# Minu for Claude and ChatGPT

Generate images, video and music from a conversation. Say what you want to
make, and the assistant finds a model on [Minu](https://minu.ai), tells you
the price, and shows the result in the chat when you agree.

The plugin has two parts:

- the **Minu connector**, a remote MCP server at `https://mcp.minu.ai/mcp`
  that you sign in to with your Minu account;
- **skills** that teach Claude how to take a request from idea to result
  without spending what you have not agreed to: `product-photo`,
  `video-ad` and `song`.

## Install

**Claude (chat) and Cowork** — plugins need a paid Claude plan:

1. Go to **Customize → Plugins → Add → Add marketplace** and enter
   `MINU-AI/minu-plugin`.
2. Install **Minu**.
3. Open the plugin's **Connectors** tab, connect **Minu**, and sign in.

**Claude Code:**

```
/plugin marketplace add MINU-AI/minu-plugin
/plugin install minu@minu
/mcp
```

`/mcp` opens the sign-in for the Minu connector.

**Free Claude plan, or any other MCP client:** add
`https://mcp.minu.ai/mcp` as a custom connector. You get the same tools
without the skills. In Claude,
[this link](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Minu&connectorUrl=https%3A%2F%2Fmcp.minu.ai%2Fmcp)
opens **Add custom connector** with the name and the address filled in:
press **Continue**, then sign in with your Minu account.

**ChatGPT:** open
[Minu in the plugin directory](https://chatgpt.com/plugins/plugin_asdk_app_6b11398a17ac81918c3c9c478bba6688),
choose **Connect** and sign in with your Minu account. The plugin comes
with the same three skills.

**Cursor, Codex:** see the [setup guide](https://minu.ai/docs/mcp).

**With an API key**, for an agent that cannot open a browser:

```
claude mcp add --transport http minu https://mcp.minu.ai/mcp \
  --header "Authorization: Bearer $MINU_API_KEY"
```

## Use it

Ask in your own words:

- "Which Minu model is the cheapest for a 16:9 product photo? Tell me the
  price before you make anything."
- "Make four versions of a poster for a jazz night, then turn the best one
  into an eight-second video."
- "Write a 30-second upbeat song about a coffee shop opening, and put it
  on the video you just made."

The assistant tells you the price in US dollars before anything is made
and generates only after you say yes. An image usually comes back at once;
a video or a song takes a few minutes. Everything you make is also in the
Minu console, under Logs.

## What it can do

| Tool | What it does |
| --- | --- |
| `search_models` | Finds image, video and music models, with the lowest price of each |
| `get_model` | One model's parameters, an example input and its prices |
| `estimate_cost` | Checks an input and gives its exact price, without charging |
| `get_account` | The connected organization and its balance |
| `generate` | Creates an image, a video or a song, and charges the balance for what is delivered |
| `get_task`, `list_tasks` | The state, results and cost of one generation; earlier generations |
| `cancel_task` | Cancels a generation that has not started yet |
| `import_file` | Copies a file from a public link into your Minu storage, to use as an input |
| `upload_file` | Opens a card where you choose a picture from your device |

Clips are joined, and a song or a voice is put on a video, by two models
run through `generate`: `minu/video-merge` and `minu/video-add-audio`.

## Paying

Generations are charged to the prepaid balance of the Minu organization
you choose when you connect, at the same prices as the Minu API. A
generation that fails is not charged. There is no subscription and no
charge for connecting.

A connection has no spending limit of its own. Claude and ChatGPT ask
before each generation; if you tell the app to always allow it, the
assistant can spend up to the available balance of the organization.

## Privacy Policy

Full policy: <https://minu.ai/legal/privacy>

**What is collected.** To generate, the connector sends Minu the model you
chose and its input: the prompt, the settings, and the links to any
pictures, clips or audio you give. A picture you choose in the Minu card
is uploaded to Minu. From your Minu organization it reads the catalog and
its prices, the balance, and your generations, to show them to you in the
chat.

**How it is used and stored.** That data is used to run the generation,
to charge it and to show you the result, and is stored in your Minu
organization like any request made through the API. Files are deleted
after the organization's retention period. The connector does not read
the rest of your conversation, your memory or your files, and it cannot
see API keys, payment details, invoices or team members.

**Third parties.** Prompts and input files are processed by the model
providers that Minu routes the request to, as described in the full
policy.

**Your controls.** You connect by signing in to Minu and approving the
access for one organization. You can disconnect at any time in the Minu
console, under Settings → Connected apps, which ends the access
immediately. You can also remove the connector in the app itself.

**Contact.** <support@minu.ai>

## Support

Questions about a generation, the balance or your account:
<support@minu.ai>. Problems with this plugin: open an issue in this
repository.

## License

MIT — see [LICENSE](LICENSE). The license covers the files in this
repository; Minu's service is governed by its
[terms](https://minu.ai/legal/terms).
