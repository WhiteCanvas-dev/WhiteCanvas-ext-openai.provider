**English** | [日本語](README.ja.md)

# OpenAI Compatible Provider

Lets AI Chat use OpenAI's Chat Completions API, or any service with a compatible API. Install it together with AI Chat; it does nothing on its own.

## What it does

- Adds a provider to the list in AI Chat, under a name you choose
- Connects to OpenAI, or, by changing the base URL, to compatible services such as OpenRouter, Groq and DeepSeek, or to local servers such as LM Studio and ollama
- Shows answers as they arrive (streaming)
- Lets the model use AI Chat's tools to search and edit your library
- Sends attached thumbnails as images

## How to use

1. Under Settings → Extension → OpenAI Compatible Provider, enter the base URL of the service, including the trailing `/v1`. For example `http://localhost:1234/v1` (LM Studio) or `https://openrouter.ai/api/v1`.
2. Enter an API key if the service needs one. Leave it empty for local servers that don't.
3. Save. The model list is then fetched from the service.
4. In AI Chat, choose this provider.

## Settings

Change these under Settings → Extension → OpenAI Compatible Provider.

| Setting | What it controls | Default |
|---|---|---|
| Display name | The name shown in AI Chat's provider list. Change it to match where you connect. When empty, the default name in the display language is used | Empty (`OpenAI Compatible`) |
| Base URL | Where to connect, including `/v1` | `https://api.openai.com/v1` |
| API key | The service's API key. Shown masked. Leave empty if not needed | Empty |
| Default model | The model AI Chat uses unless you pick another in the panel. The list comes from the service's `/models`; ↻ fetches it again, ✎ lets you type a model ID | `gpt-5` |
| Max output tokens (0 to leave unset) | The longest answer the model may write at once. 0 leaves it to the service | 0 |

The instructions sent to the AI (system prompt) are not set here. They are shared by all providers and set in AI Chat.

## Good to know

- The API key is stored in the OS credential store. WhiteCanvas itself keeps only a placeholder.
- Your messages and what AI Chat reads from your library are sent to the base URL you set. With a cloud service, it bills you by its own pricing. With a local server, nothing leaves your PC.
- To search and edit your library, the model must support tool calling. To look at attached thumbnails, it must accept images.

## Source

Start with `manifest.json` and `plugins/main.js`.
