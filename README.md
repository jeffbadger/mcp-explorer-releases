# MCP Explorer

Browse and test MCP (Model Context Protocol) servers from your Android phone, foldable or tablet, and chat with a
model of your choice while it calls their tools.

## Features

- **Playground:** bring your own model (OpenAI or compatible, Claude, Ollama, cloud or local, or
  [Local AI](https://github.com/jeffbadger/local-ai-releases/releases/latest) on your phone) and let it call
  the tools of the servers you attach. Anything that changes state waits for your approval, and every call is shown.
  Replies show their formatting; chats are saved on the phone and can be shared or saved as Markdown.
- **Connect** over Streamable HTTP (the 2026-07-28 revision and earlier ones) or legacy HTTP+SSE; the app detects
  which one a server uses.
- **Browse and run tools:** search and filter tools, read their schemas, and run them from a form built from the
  schema or from raw JSON. Destructive tools ask first; read-only mode blocks anything else.
- **Read results** as text, JSON trees, images, audio and resources, with the raw request and response.
- **Directory:** suggested servers that work without a sign-in, and a search of the official MCP Registry.
- **Built-in servers:** Files (folders you choose) and Zip tools, with no network needed.
- **History** of every call, with run again.
- **Sign-in:** OAuth 2.1 as the MCP spec describes, and header keys.
- **HTTP traffic log** for debugging, off by default, with credentials masked.
- **Every screen size:** phones, tablets and foldables, including book and tabletop postures.
- **Help** in the app explains each feature.

## Privacy

No account, ads or analytics. Header values, sign-in tokens and model API keys are encrypted with a key in the
Android Keystore. Nothing is backed up: chats and History stay on the phone.

## Install

Needs Android 8.0 or later. Download `mcp-explorer-<version>.apk` from the [latest release](../../releases/latest) and open
it on your phone. Android asks once to allow installs from your browser or file manager. Updates install over the
top and keep your settings.

## Check the download

Each release lists the APK's SHA-256 and has it as a `.apk.sha256` file. Every release is signed with the
certificate whose SHA-256 is:

```
3b1c84b4dc53f26c377bc439b2f0e49b153719b45bb5ec8053c0d00cf1b26d3e
```

```bash
sha256sum -c mcp-explorer-<version>.apk.sha256
apksigner verify --print-certs mcp-explorer-<version>.apk   # compare the certificate SHA-256
```

This repository holds releases only.
