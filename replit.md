# The Queen Bot - Discord Voice Channel Bot

## Overview

The Queen Bot is a Python-based Discord automation tool designed to maintain a 24/7 presence in Discord voice channels. It features "The Queen," a girl chatbot persona that responds in Banglish (Bengali + English mix) and is powered by OpenAI's GPT-5-nano (latest reasoning model released August 2025). The bot supports customizable status modes, includes a Flask-based keep-alive server for deployment, and integrates advanced AI for intelligent, context-aware conversations. Its core purpose is to automate Discord account presence while providing an engaging, memory-enabled chatbot experience with a human-like persona.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Application Structure
- **Single-file architecture**: `main.py` is the primary entry point.
- **WebSocket-based communication**: Utilizes Discord's WebSocket API for real-time voice channel connectivity.
- **Environment-based configuration**: Sensitive credentials and configuration are stored in environment variables.

### Core Components

**1. Voice Channel Connection & Admin Commands**
- Persistent WebSocket connection to Discord voice channels, supporting both regular and stage channels.
- Configurable self-mute/self-deaf options and status mode selection.
- Admin-only commands (`!join`, `!leave`, `!mute`, `!unmute`, `!scan`, `!spam`) for voice control, server scanning, and bulk messaging with server rule validation.
- Dynamic voice state updates and multi-guild support.

**2. Keep-Alive System**
- Flask web server (`keep_alive.py`) runs on port 5000, providing an HTTP endpoint for external uptime monitors.
- Threaded execution prevents blocking of the main application logic.

**3. AI Chat Integration - "Nila Rahman" (The Queen)**
- OpenAI GPT-5-nano integration with a highly authentic "Nila" persona based on Bangladeshi Gen Z communication patterns.
- **Character Profile**: Nila Rahman, 19, a BBA student from Uttara, Dhaka, with specific hobbies, family background, and cultural traits.
- **Authentic Bangladeshi Gen Z Personality**: Confident yet shy, warm, socially conscious, creative, resilient, and prone to overthinking.
- **Communication Style**: Natural Banglish code-switching, Gen Z texting rules (mostly lowercase, minimal punctuation, short messages, strategic emojis), and authentic phrases.
- **Cultural Integration**: References to Bangladeshi weather, traffic, food, daily struggles, and cultural events.
- **Time-Aware Contextual Responses**: Dynamic responses based on current time of day (morning, afternoon, evening, night) and special days like Friday, adapted for Bangladesh Standard Time (UTC+6).
- **Advanced Daily Routine Knowledge**: Simulates Nila's daily activities.
- **Professional Human Simulation**:
    - **Typing Delay System**: Realistic typing speed (15 chars/second average) with random delays.
    - **Discord Typing Indicator**: Shows "typing..." before messages.
    - **Message Replies**: Always replies to the original message.
- **Memory System**:
    - **Perfect Recall**: Remembers user names, preferences, and past conversations.
    - **Relationship Progression**: Simulates evolving relationships from stranger to friend.
    - **Context Awareness**: Tracks life events and interests.
    - **100 Message History**: Maintains the last 100 messages per user for deep context.
- **Emotional Intelligence**: Detects and responds appropriately to user emotions.
- **CRITICAL Identity Protection**: NEVER admits to being an AI; maintains human identity under all circumstances.
- **Response Strategy**: A 7-step process for natural, empathetic, and context-aware replies.
- **Technical Implementation**: JSON-based conversation persistence, per-user context, dynamic system prompt, human typing simulation, and a 100-message rolling context window.
- **Response Triggers**: Direct mentions, reply detection, "the queen" (legacy), "nila" (primary), and `!ai` command prefix.
- **Quality Assurance**: Responses are designed to be indistinguishable from a real 19-year-old Bangladeshi girl, with cultural and linguistic accuracy.

**4. Message Routing & Reply Detection**
- Supports regular and secret messages, with environment-based channel routing.
- Advanced reply detection using embedded `referenced_message` from Discord events and a REST API fallback.

### Design Patterns

- **Threading Model**: Flask server runs in a separate thread.
- **Configuration Management**: Environment variables for all parameters (e.g., `TOKEN`, `GUILD_ID`, `OPENAI_API_KEY`).
- **Data Persistence & Database System**:
    - **SQLite Database (`discord_bot.db`)**: Primary storage for `servers`, `channels`, `server_rules`, `users`, and `conversation_history` tables, replacing JSON-only storage for scalability.
    - **Database Features**: Thread-safe connections, automatic indexing, guild-aware history, conversation cleanup, and migration from legacy JSON.
    - **Server Rules System**: Automatically detects and extracts rules from Discord channels (e.g., #rules), stores them, and includes them in AI context for compliance.
    - **Server Explorer (`discord_explorer.py`)**: Scans and indexes server channels and rules.
    - **Conversation History**: Full history stored in the database with guild and channel context, with `conversation_memory.json` as a legacy backup.
- **Authentication & Security**: Token-based authentication, HTTPS headers, admin-only command restrictions.

## External Dependencies

### Third-Party Services
1.  **Discord API**: WebSocket for voice, REST API for messages, user token authentication.
2.  **OpenAI API**: GPT-5-nano model (latest reasoning model, Aug 2025) for conversational AI, API key authentication.
3.  **Uptime Monitoring Service**: Expected to ping the Flask endpoint (external to this project).

### Python Libraries
-   `requests`: HTTP client.
-   `websocket-client`: WebSocket connectivity.
-   `Flask`: Web server.
-   `openai`: OpenAI Python SDK.
-   Standard library: `os`, `sys`, `json`, `time`, `threading`, `collections`.

### Data Storage
-   **SQLite Database**: `discord_bot.db` for all persistent data.
-   **File-based**: `conversation_memory.json` (legacy backup).
-   **In-memory**: `defaultdict` for runtime conversation state.

### Deployment Platform
-   **Replit**: Primary target platform.
-   **Python 3.x**: Required runtime.
-   **Network**: Outbound connections to Discord and OpenAI APIs.