# Ollama API Chat

Simplest possible client for interacting with [Ollama](https://github.com/ollama/ollama) services, with support for text and vision-based queries.

![Ollama API Chat](./screenshot.png)

I made this because Ollama's official client only connects to localhost, and I don't want to downgrade my Windows python for [Open WebUI](https://github.com/open-webui/open-webui).

Note that you can't run this from Github Pages or any internet-hosted URL. This project exists because no combination of hacking CORS off, allowing mixed content, allowing insecure content, making permissions exceptions, etc. will get a modern browser to let you effectively port scan a local network and talk to the internet at the same time.

Don't make this into an electron app. That's what got us here in the first place.

## Features

- Connect to anything your browser allows in context. Great for SOCKS tunneling.
- Familiar chat interface, ctrl+enter to send.
- Supports sending images for vision models.
- Gives average token speed on responses (remember, first message might include model load.)
- Refresh the page for a new chat.
- It's just bootstrap and javascript.

## Getting Started

1. Download `index.html`
2. Host it locally, and visit it with Firefox or Chrome or something. You can use `start.cmd` for Windows if you have python.
3. Enter your Ollama server URL (default: `http://localhost:11434`).
4. Click **Connect** to load available models
5. Select a model and start chatting

### 

## License

MIT License - see LICENSE file for details
