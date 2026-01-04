# AI Financial Tracker

A self-hosted system that automates personal finance tracking. I simply take a picture of a receipt, and this system handles the rest using AI.

## How It Works

The goal was to make expense tracking zero-effort. The logic follows a simple four-step process:

1.  **Capture:** I send a photo of a receipt to my private Telegram bot.
2.  **AI Processing:** The system uses Google Gemini (AI) as OCR to "read" the image. It automatically identifies the merchant name, the total amount, the date, and categorizes the expense (e.g., "Groceries" or "Fuel").
3.  **Storage:** The data is cleaned and saved instantly into a Google Sheets.
4.  **Visualization:** A live Grafana dashboard updates immediately, showing my total spending for the month and a breakdown by category.

## Visuals

### 1. Telegram Interaction
The bot confirms it has read the sample receipt and shows the data it extracted.

![Telegram Bot Screenshot](./screenshots/telegram_chat.png)

### 2. Live Dashboard
The data is visualized in real-time, allowing me to track budget limits and spending habits.

![Dashboard Screenshot](./screenshots/grafana_dash.png)

## Architecture

* **Telegram:** Acts as the user interface for input.
* **n8n:** Connects all the services together.
* **Google Gemini 1.5 Flash:** The AI model used for extracting text from images.
* **Grafana:** The visualization tool used for the dashboard.
* **Docker:** Used to host the entire system privately on my own server.

