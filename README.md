# Discord Credits Bot

A simple Discord bot for managing user credits with slash commands. Balances are kept separately for each server and stored in SQLite.

## Features

- Add and remove credits, with an optional reason
- Balances can’t go below zero
- Top 10 leaderboard
- History of recent credit changes
- Optional log channel for credit changes

## Commands

| Command | What it does | Who can use it |
|---|---|---|
| `/check_credits [user]` | Show a balance | Everyone (checking others needs Manage Server) |
| `/leaderboard` | Show the top 10 users | Everyone |
| `/add_credits user amount [reason]` | Add credits | Manage Server |
| `/subtract_credits user amount [reason]` | Remove credits | Manage Server |
| `/credit_history user` | Show the last 10 changes | Manage Server |

## Requirements

- Python 3.10 or newer
- A bot token from the [Discord Developer Portal](https://discord.com/developers/applications)

## Setup

1. Clone the repository

   ```bash
   git clone https://github.com/kaushik180167/discord-credits-bot.git
   cd discord-credits-bot
   ```

2. Install the dependencies

   ```bash
   pip install -r requirements.txt
   ```

3. Copy `.env.example` to `.env` and fill it in

   | Variable | Required | Purpose |
   |---|---|---|
   | `DISCORD_TOKEN` | Yes | Your bot token |
   | `GUILD_ID` | No | Server ID, so slash commands appear instantly |
   | `LOG_CHANNEL_ID` | No | Channel for credit change logs |

4. Invite the bot to your server with the `bot` and `applications.commands` scopes, and allow it to send messages in the log channel.

5. Start the bot

   ```bash
   python bot.py
   ```

## Data

The bot creates `credits.db` on first run. Back it up to keep your balances, and don’t commit it to GitHub.
