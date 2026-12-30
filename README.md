# IELTS Qadam — Telegram Bot

An interactive Telegram bot designed to help English learners improve their vocabulary and prepare for the IELTS exam.

The bot contains 3,000 vocabulary entries from the Cambridge IELTS 10–21 Academic Reading vocabulary list.

## Features

- 📚 3,000 English vocabulary entries with Uzbek translations.
- 📊 Three vocabulary tiers, organised by frequency.
- 🗂️ 120 vocabulary groups with 25 words each.
- 🧠 Interactive meaning-based vocabulary quizzes.
- ✅ Instant feedback and automatic test results.
- 🔎 English and Uzbek vocabulary search.
- 🔊 Pronunciation links.
- 📝 Grammatical word forms and frequency information.
- 🗣️ IELTS Speaking practice questions.
- ✍️ IELTS Writing Task 2 practice topics.
- 🤖 Optional AI-powered vocabulary explanations.

## Vocabulary Structure

| Tier | Vocabulary ranks | Groups |
|---|---|---:|
| Tier 1 | 1–1000 | 40 |
| Tier 2 | 1001–2000 | 40 |
| Tier 3 | 2001–3000 | 40 |
| **Total** | **3000 words** | **120** |

Each group contains 25 vocabulary entries. Quizzes focus on understanding word meanings rather than spelling.

## Technologies Used

- JavaScript (ES Modules)
- Telegram Bot API
- Cloudflare Workers
- Webhooks
- GitHub
- JSON data structures
- Optional Cloudflare Workers AI

## Bot Commands

| Command | Description |
|---|---|
| `/start` | Open the main menu |
| `/vocab` | Explore vocabulary |
| `/quiz` | Start a vocabulary quiz |
| `/speaking` | Practise IELTS Speaking |
| `/writing` | Practise IELTS Writing |
| `/search` | Search vocabulary |
| `/word 600` | Find a word by its rank |

## Architecture

Telegram → Webhook → Cloudflare Workers → Bot Logic → Telegram Bot API

The application uses a serverless architecture and processes incoming Telegram messages without requiring a continuously running local computer.

## Installation and Deployment

1. Create a Telegram bot using [BotFather](https://t.me/BotFather).
2. Create a Cloudflare Worker.
3. Upload the JavaScript source code.
4. Configure the required secrets.
5. Deploy the Worker.
6. Open the Worker's URL and connect the Telegram webhook.
7. Send `/start` to the Telegram bot.

## Environment Variables

| Variable | Description |
|---|---|
| `BOT_TOKEN` | Telegram Bot API token |
| `WEBHOOK_SECRET` | Secret used to verify webhook requests |

Never expose these values in public repositories.

The optional `AI` binding enables additional vocabulary explanations. Basic vocabulary learning and meaning-based quizzes do not require AI.

## Current Version — 3.0

- Expanded the vocabulary database from 40 to 3,000 entries.
- Added Uzbek translations directly to the bot.
- Redesigned navigation for all three vocabulary tiers.
- Introduced 25-word vocabulary groups.
- Replaced spelling quizzes with meaning-based quizzes.
- Improved vocabulary search and navigation.
- Improved callback handling to reduce duplicate messages.

## Limitations

- Some words have multiple meanings depending on context.
- 19 unclear or incomplete source entries are excluded from meaning-based quizzes.
- Long-term learning progress is not stored in a database.
- Speaking and Writing answers do not receive automated IELTS band scores.

## Future Improvements

- Personal learning statistics.
- Spaced repetition system.
- Daily vocabulary reminders.
- Progress tracking.
- Grammar exercises.
- AI-powered Speaking and Writing feedback.

## Project Purpose

This project was created to make IELTS vocabulary learning more accessible and interactive, while developing practical skills in JavaScript, API integration, serverless architecture and cloud deployment.

Developed with AI assistance and deployed by the project owner.

## Author

**Akmal**

GitHub: [@Ak-creator7](https://github.com/Ak-creator7)
