🤖 AI-Powered Telegram Chat Assistant with Google Calendar Integration
🌟 Overview
This n8n workflow creates an intelligent Telegram chatbot that can interact with users, manage Google Calendar events, and provide contextual responses using AI. The bot can schedule appointments, check availability, and maintain conversation memory across sessions.

✨ Features
🤖 AI-Powered Conversations - Uses OpenRouter's MiMo V2 Flash model for intelligent responses

📅 Google Calendar Integration - Create and retrieve calendar events seamlessly

💾 Conversation Memory - Maintains context across chat sessions

⏰ Smart Time Management - Dynamic date/time handling with timezone support

📱 Telegram Integration - Full Telegram bot functionality

🔄 Automated Workflow - End-to-end automation from chat trigger to response

📋 Workflow Components
Trigger Nodes
Telegram Trigger - Listens for incoming messages

Chat Trigger - Alternative chat message handler

AI Processing Nodes
AI Agent - Main agent coordinating tools and memory

OpenRouter Chat Model - MiMo V2 Flash model for language processing

Simple Memory - Context window memory for conversation history

Calendar Tools
Create Google Calendar Event - Schedule new appointments

Get Google Calendar Events - Check availability and view events

Date & Time Tool - Timezone-aware date handling

Output Node
Telegram Send Message - Send responses back to users

🛠️ Configuration
Prerequisites
n8n instance

Telegram Bot Token

Google Calendar API credentials

OpenRouter API key

Environment Variables
env
TELEGRAM_BOT_TOKEN=your_telegram_token
GOOGLE_CALENDAR_CREDENTIALS=your_google_credentials
OPENROUTER_API_KEY=your_openrouter_key
🔧 Setup Instructions
1. Import the Workflow
Navigate to your n8n instance

Go to Workflows → "New" → "Import from File"

Upload the workflow.json file

2. Configure Credentials
Telegram Bot Token

Create a bot via @BotFather on Telegram

Copy the API token

Add in n8n credentials section

Google Calendar

Enable Google Calendar API

Create OAuth 2.0 credentials

Add to n8n credentials

OpenRouter

Sign up at OpenRouter.ai

Generate API key

Configure in chat model node

3. Deploy
Activate the workflow

Start chatting with your Telegram bot

Test calendar functionality