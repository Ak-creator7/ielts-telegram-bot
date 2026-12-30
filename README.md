# IELTS Qadam — Telegram Bot

A Telegram bot for learning English vocabulary and practising IELTS Speaking and Writing. It is designed for Uzbek-speaking learners, with Russian translations as well.

## Features

- 40 useful English words in four categories: education, environment, society and technology.
- IPA pronunciation, Uzbek and Russian translations, definitions, two example sentences and YouGlish links.
- Interactive 10-question vocabulary quizzes with instant feedback and a final score.
- IELTS Speaking practice prompts and Writing Task 2 practice topics.
- Vocabulary search and inline Telegram menus.

## Technologies

- JavaScript (ES modules)
- Telegram Bot API and webhooks
- Cloudflare Workers (serverless runtime)

## How it works

Telegram sends updates to the Worker endpoint via HTTPS. The Worker processes messages or menu callbacks and sends responses through the Telegram Bot API. The webhook secret verifies incoming updates.

## Getting started

1. Create a bot with [BotFather](https://t.me/BotFather) and securely save its token.
2. Create a Worker in the [Cloudflare dashboard](https://dash.cloudflare.com/).
3. Use the code in `worker.js` as the Worker script and deploy.
4. In the Worker's Settings → Variables and Secrets, add these as **Secret** bindings:
   - `BOT_TOKEN` — the BotFather token.
   - `WEBHOOK_SECRET` — a unique random secret, at least 32 characters using letters, numbers, underscores or hyphens.
5. Deploy the updated configuration.
6. Open the Worker's public URL, enter your webhook secret in the setup form and connect the bot.
7. Send `/start` in Telegram.

Never put either secret in the repository, source code, screenshots or public messages.

## Bot commands

| Command | Purpose |
| --- | --- |
| /start | Main menu |
| /vocab | Vocabulary topics |
| /quiz | Ten-question test |
| /speaking | Speaking practice |
| /writing | Writing practice |

## Limitations

This version uses a fixed vocabulary bank and does not store long-term user progress or grade Speaking and Writing with an IELTS band score. Hosting is subject to Cloudflare's free-plan limits.

## Project context

A practical learning project. Developed with AI assistance; deployed and tested on Telegram by the project owner. The source code demonstrates a serverless webhook architecture, quiz logic and safe configuration of secrets.

## Documentation

- [Telegram Bot API](https://core.telegram.org/bots/api)
- [Cloudflare Workers documentation](https://developers.cloudflare.com/workers/)
