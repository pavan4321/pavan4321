# Hi, I'm PK

I'm a developer who likes building things that are both useful and ambitious —
from entrepreneur-themed strategy games to automated trading bots and apps that
solve everyday problems. I'm driven by big goals and I learn by shipping:
every project here is a step toward building software at the highest level.

## What I build

- **Business & strategy games**: tycoon-style games where players build, manage, and grow ventures
- **Trading bots**: automated strategies, exchange API integrations, market data tools, and backtesting
- **Everyday apps**: small, practical tools that make day-to-day tasks faster and simpler

## Tech stack

**Languages:** Python · C  
**Game development:** Pygame · Godot · Unity  
**Trading & data:** pandas · NumPy · Broker & exchange APIs  
**Databases:** SQLite · PostgreSQL  
**Tools & workflow:** Git & GitHub · VS Code · Jira · ALM · Claude (AI-assisted development)

## Featured projects

### 🏠 HOMELAB: a trading bot built like real money is on the line
Most trading bots are a script and a prayer. HOMELAB is the opposite: an always-on
Python system on a Linux server that trades Alpaca's paper (simulated) accounts and
reports everything to Discord, engineered with the guardrails you'd want if every
order were real.

- **Can't go live by accident**: paper trading is enforced in code, and the build fails if a live address ever appears
- **Big red button**: a kill switch and pause that survive restarts and fail safe
- **Never double-orders**: a request budget and retry logic that will never resend an order
- **Reads the market's calendar**: holidays, 1 p.m. early closes, and daylight-saving switches
- **Watches itself**: Discord health alerts, versioned SQLite storage, and 400+ tests in CI

**Built with:** Python · Alpaca API · Discord · SQLite · GitHub Actions · Linux server

### 🤖 max-bot: meet Max, the bot that runs the server
Max is the host of a gaming community on Discord, from the first welcome card to
the last roast award.

- **Levels that open doors**: a rules gate, welcome cards, and level roles that unlock access
- **Knows who's playing**: game and voice tracking, squad pings, pop-up rooms, and birthdays
- **Race-day ready**: live F1 race control, plus Steam and RSS feeds
- **Talks back**: an opt-in voice mode where Max can listen and speak
- **Server Wrapped**: roast awards and a Hall of Fame for the community's best moments

**Built with:** Python · discord.py

> Both repositories are private. Happy to walk through the code on request.

## Currently learning

- Building cleaner, well-tested Python projects
- Strategy design and backtesting for trading systems
- Game design and mechanics for business simulation games

## Get in touch

The best way to reach me right now is through GitHub. Feel free to open an
issue on any of my projects or start a discussion.
