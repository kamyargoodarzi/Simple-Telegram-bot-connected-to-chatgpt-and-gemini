# n8n Telegram Image Generation Bot

A compact Telegram bot workflow built with **n8n**. The bot accepts either a text message or a voice message, prepares the final prompt, generates an image through an image-generation API, and sends the generated image back to the Telegram chat.

## Project Summary

This project was created for a Generative AI homework assignment. The workflow has two input paths:

1. **Text input:** extracts the Telegram message text and uses it directly as the image prompt.
2. **Voice input:** downloads the Telegram voice file, sends it to a transcription API, extracts the transcribed text, and uses that text as the image prompt.

After the prompt is prepared, the workflow sends it to the image-generation endpoint and returns the generated image through Telegram.

## Workflow Overview

```text
Telegram Trigger
      |
      v
IF node: detect whether the message contains text
      |
      |-- Text path
      |      |-- Edit Fields: extract message text as prompt
      |
      |-- Voice path
             |-- Telegram Get File: download voice message
             |-- HTTP Request: transcribe audio to text
             |-- Edit Fields: extract transcription as prompt

Prepared prompt
      |
      v
HTTP Request: image generation
      |
      v
Telegram: send generated photo
```

## Features

- Telegram bot integration
- Text-to-image generation
- Voice-to-image generation
- Voice transcription before image generation
- n8n visual workflow automation
- HTTP Request node integration
- Telegram photo response

## Tools and Technologies

- n8n
- Telegram Bot API
- HTTP Request nodes
- Edit Fields nodes
- Speech-to-text API
- Image-generation API

## Repository Structure

```text
.
├── README.md
├── LICENSE
├── SECURITY.md
├── CLEANUP_REPORT.md
├── .gitignore
├── workflow/
│   └── image-generation-bot.workflow.json
└── docs/
    └── screenshots/
        ├── workflow-overview.png
        ├── node-settings/
        │   ├── telegram-trigger.png
        │   ├── input-router-if-node.png
        │   ├── edit-fields-text-prompt.png
        │   ├── telegram-get-file.png
        │   ├── transcription-http-request-01.png
        │   ├── transcription-http-request-02.png
        │   ├── transcription-http-request-03.png
        │   ├── edit-fields-voice-transcription.png
        │   ├── image-generation-http-request-01.png
        │   └── image-generation-http-request-02.png
        └── telegram-results/
            ├── telegram-text-result.png
            └── telegram-voice-result.png
```

## How to Run

1. Create a Telegram bot using BotFather.
2. Open n8n and import `workflow/image-generation-bot.workflow.json`.
3. Add your own Telegram credentials inside n8n.
4. Replace `YOUR_API_KEY_HERE` in the HTTP Request nodes with your own API key, preferably through n8n credentials or environment variables.
5. Activate the workflow.
6. Send either a text prompt or a voice message to the Telegram bot.
7. The bot generates an image and sends it back to Telegram.

## Important Security Note

This repository version is sanitized for GitHub. Private files and values from the original homework archive were removed or redacted, including bot identity files, raw voice audio, n8n credential IDs, webhook IDs, and API keys.

Do not commit real API keys, Telegram bot tokens, credential IDs, webhook secrets, personal chat IDs, or exported execution data.

## Limitations

This is a homework-scale automation project, not a production chatbot. The current workflow is designed for text and voice prompts only. It does not include advanced error handling, rate limiting, moderation, retry logic, or persistent user management.

## Demo Evidence

The `docs/screenshots` folder contains the workflow overview, node settings, and Telegram result screenshots for both text and voice inputs.

## License

This project is released under the MIT License.
