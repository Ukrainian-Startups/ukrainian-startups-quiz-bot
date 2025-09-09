# Quiz Bot

A Telegram bot that sends users a daily article link along with a quiz (10 questions).  
The bot alternates between articles added by admins and articles suggested by users.

---

## Features

- **Daily Quiz Delivery**
  - Triggers every day at **6:00 AM** (via AWS Lambda or equivalent).
  - Sends one article and generates **10 quiz questions** using the **OpenAI API**.

- **Article Management**
  - Articles are stored in a **Supabase database**.
  - Two types of articles:
    - **Admin Articles**: curated by admins.
    - **Suggested Articles**: submitted by users for review.
  - Scheduling:
    - Day 1 → Admin article
    - Day 2 → Suggested article
    - (repeats alternately)

- **Suggestion Workflow**
  - Any user can suggest an article link.
  - Admins review suggestions and mark them as `reviewed`.
  - Once reviewed, suggestions enter the quiz rotation.

---

## Tech Stack

- **Bot Framework**: Python (Telegram Bot API)
- **Deployment**: AWS Lambda (scheduled trigger)
- **Database**: Supabase (PostgreSQL)
- **AI Quiz Generation**: OpenAI API

---

## Installation & Setup

1. **Clone the repo**
   ```bash
   git clone https://github.com/your-org/quiz-bot.git
   cd quiz-bot

