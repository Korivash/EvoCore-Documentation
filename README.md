# EvoCore Discord Bot

<div align="center">

![Discord](https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=node.js&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)

**A feature-rich, multi-guild Discord bot with advanced World of Warcraft integration, moderation tools, and community engagement features.**

[Features](#features) • [Installation](#installation) • [Configuration](#configuration) • [Commands](#commands) • [Support](#support)

</div>

---

## 📋 Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Configuration](#configuration)
- [World of Warcraft Integration](#world-of-warcraft-integration)
- [Command Reference](#command-reference)
- [Database Schema](#database-schema)
- [Development](#development)
- [Contributing](#contributing)
- [License](#license)

---

## 🎯 Overview

EvoCore is a powerful, production-ready Discord bot designed for gaming communities, with specialized World of Warcraft features. Built with Discord.js v14 and MySQL, it offers seamless multi-guild support, ensuring each server maintains its own isolated configuration and data.

### Why EvoCore?

- **🎮 WoW-Native**: Deep Blizzard API integration for real-time Mythic+ tracking
- **🔧 Multi-Guild Architecture**: Truly isolated per-server configurations
- **🛡️ Production-Ready**: Comprehensive error handling and logging
- **⚡ High Performance**: Optimized database queries and caching
- **📊 Rich Analytics**: Detailed tracking and leaderboard systems
- **🎨 Modern UI**: Beautiful embeds with emoji support and interactive components

---

## ✨ Key Features

### 🎮 World of Warcraft Integration

#### Mythic+ Tracking
- **Real-time keystone completion notifications** with enhanced embeds
- **Per-guild character tracking** - each Discord sees only their configured characters
- **Detailed run information**: dungeon, level, clear time, affixes, rating
- **Group composition display** with role icons and specializations
- **Multi-region support** (US, EU, KR, TW)

#### Trivia System
- **AI-generated WoW trivia questions** using Google Gemini
- **Multi-guild support** with independent channels and intervals
- **Configurable posting intervals** (15-1440 minutes)
- **XP and leaderboard system** with wrong-answer cooldowns
- **Difficulty levels**: Easy, Medium, Hard

#### Character Management
- **Blizzard OAuth integration** for secure account linking
- **Character registration system** with realm and region support
- **Raider.IO score tracking** with automatic updates
- **Armory lookups** with detailed character information

### 🛡️ Moderation System

- **Comprehensive mod actions**: warn, mute, kick, ban, tempban
- **Persistent mod logs** with reason tracking
- **Warning system** with configurable thresholds
- **Automatic unmute/unban** scheduling
- **Auto-moderation**: spam, links, invites detection

### 🎭 Self-Assignable Roles

- **Interactive role selection** with clickable buttons
- **Custom emojis and descriptions** for each role
- **Easy setup** with `/roles setup` command
- **Role management** per guild
- **Beautiful embed displays**

### 📊 Leveling & Engagement

- **XP system** for message activity
- **Leaderboards** with top users
- **Custom commands** per server
- **Event management** with participant tracking
- **Server statistics** and analytics

### 🎉 Events & Scheduling

- **Event creation system** with RSVP functionality
- **WoW class/role assignment** for participants
- **Calendar integration**
- **Automatic reminders**
- **Late/decline status tracking**

### 💻 Advanced Features

- **Heartbeat monitoring** with Discord notifications
- **Error logging** to dedicated channels
- **Command cooldowns** and rate limiting
- **Blizzard API health checks**
- **Graceful shutdown handling**
- **Cache system** for API responses

---

## 🔧 Prerequisites

Before installing EvoCore, ensure you have:

- **Node.js** v18.0.0 or higher
- **MySQL** v8.0 or higher
- **Discord Bot Token** ([Discord Developer Portal](https://discord.com/developers/applications))
- **Blizzard API Credentials** ([Blizzard Developer Portal](https://develop.battle.net/))
- **Google Gemini API Key** (optional, for trivia generation)
- **Top.gg Token** (optional, for bot list stats)

---

## 📦 Installation

### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/evocore-bot.git
cd evocore-bot
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Configure Environment Variables

Create a `.env` file in the root directory:

```env
# Discord Configuration
DISCORD_TOKEN=your_discord_bot_token
CLIENT_ID=your_discord_client_id
GUILD_ID=your_test_guild_id

# Bot Owner Configuration
BOT_OWNER_ID=your_discord_user_id

# Database Configuration
DB_HOST=localhost
DB_USER=your_database_user
DB_PASSWORD=your_database_password
DB_NAME=evocore_bot

# Blizzard API
BLIZZARD_CLIENT_ID=your_blizzard_client_id
BLIZZARD_CLIENT_SECRET=your_blizzard_client_secret

# OAuth Configuration
OAUTH_PORT=3000
OAUTH_REDIRECT_URI=http://localhost:3000/callback

# Logging Channels (Optional)
ERROR_LOG_CHANNEL_ID=channel_id_for_errors
HEARTBEAT_CHANNEL_ID=channel_id_for_heartbeats
SERVER_LOG_CHANNEL_ID=channel_id_for_server_logs

# Google Gemini (Optional - for trivia generation)
GEMINI_API_KEY=your_gemini_api_key

# Top.gg (Optional)
TOPGG_TOKEN=your_topgg_token
```

### 4. Database Setup

The bot will automatically create all required tables on first run. Ensure your MySQL server is running and accessible.

### 5. Deploy Commands

```bash
# Deploy commands globally (recommended for production)
node deploy-commands.js

# Or deploy to specific guild (for testing)
node deploy-commands.js --guild YOUR_GUILD_ID
```

### 6. Start the Bot

```bash
# Production
npm start

# Development (with auto-restart)
npm run dev

# Using PM2 (recommended for production)
pm2 start ecosystem.config.js
```

---

## ⚙️ Configuration

### Initial Server Setup

When the bot joins a new server, administrators should configure:

1. **Logging Channels** (optional but recommended)
```
/logging-setup
```

2. **Keystone Tracking** (if using WoW features)
```
/keystone-setup channel #mythic-plus-logs
/keystone-setup add-character name:Charactername realm:Area-52 region:us
```

3. **Trivia System** (optional)
```
/trivia-setup channel #trivia
/trivia-setup enable
/trivia-setup interval minutes:60
```

4. **Self-Assignable Roles** (optional)
```
/roles add role:@RoleName emoji:🎮 description:Gaming role
/roles setup channel:#role-selection
```

### Bot Owner Commands

Only users listed in `config.js` as bot owners can use:

- `/generate-trivia` - Generate AI-powered WoW trivia questions
- System maintenance commands

---

## 🎮 World of Warcraft Integration

### Setting Up Mythic+ Tracking

EvoCore's keystone tracking system allows each Discord server to monitor their own players independently.

#### 1. Configure Your Server

```bash
# Set the notification channel
/keystone-setup channel #mythic-plus

# Add characters to track
/keystone-setup add-character name:Souldrinker realm:Area-52 region:us
/keystone-setup add-character name:Healbot realm:Illidan region:us

# View tracked characters
/keystone-setup list
```

#### 2. How It Works

- The bot checks Blizzard's API every **5 minutes** for new completed runs
- When a tracked character completes a keystone, an embed is posted to your configured channel
- Each server only sees notifications for **their** tracked characters
- Duplicate runs are automatically filtered per server

#### 3. Embed Format

```
✅ Mythic+ Completed!

+15 Tazavesh: Streets of Wonder

⏱️ Clear Time: 31:53
📊 Rating: 368.3
👤 Character: Souldrinker - Area-52

🔮 Affixes:
👑 Tyrannical
🛡️ Fortified
🐙 Xal'atath's Guile

👥 Group Composition:
🛡️ Protection Paladin (Souldrinker)
💚 Restoration Druid (Healbot)
⚔️ Havoc Demon Hunter (Dpsmaster)
⚔️ Frost Mage (Frosty)
⚔️ Beast Mastery Hunter (Huntard)
```

### Character Registration

Players can register their characters for personal tracking:

```bash
# Register a character
/register name:Souldrinker realm:Area-52 region:us

# Link Blizzard account (OAuth)
/link-blizzard region:us

# View your characters
/characters

# Check character info
/armory character:Souldrinker realm:Area-52
```

### Trivia System

#### Owner: Generating Questions

```bash
# Generate 1-3 questions at once
/generate-trivia count:3
```

Questions are generated using Google Gemini AI with prompts focused on:
- WoW lore and expansions
- Current content (The War Within, Nerub-ar Palace)
- Raids, dungeons, and mechanics
- Mounts, achievements, and history

#### Server Setup

```bash
# Configure trivia for your server
/trivia-setup channel #trivia-channel
/trivia-setup enable
/trivia-setup interval minutes:60

# Check current settings
/trivia-setup status
```

#### How It Works

- Questions are posted to each server's configured channel at their set interval
- Players click buttons to answer (A, B, C, D format)
- Correct answers award **10 XP**
- Wrong answers trigger a **10-minute cooldown**
- Questions expire after **30 minutes** if unanswered
- Each player can only answer each question once

---

## 📚 Command Reference

### 🎮 World of Warcraft Commands

| Command | Description | Usage |
|---------|-------------|-------|
| `/register` | Register your WoW character | `/register name:Name realm:Realm region:us` |
| `/unregister` | Remove a character | `/unregister name:Name realm:Realm` |
| `/characters` | List your registered characters | `/characters` |
| `/link-blizzard` | Link your Blizzard account (OAuth) | `/link-blizzard region:us` |
| `/armory` | View character information | `/armory character:Name realm:Realm` |
| `/mythic-score` | Check Mythic+ rating | `/mythic-score character:Name realm:Realm` |
| `/trivia-leaderboard` | View trivia top scores | `/trivia-leaderboard` |

### 🛡️ Moderation Commands

| Command | Description | Permission Required |
|---------|-------------|---------------------|
| `/warn` | Warn a user | Moderate Members |
| `/warnings` | View user warnings | Moderate Members |
| `/clearwarnings` | Clear user warnings | Moderate Members |
| `/mute` | Mute a user | Moderate Members |
| `/unmute` | Unmute a user | Moderate Members |
| `/kick` | Kick a user | Kick Members |
| `/ban` | Ban a user | Ban Members |
| `/tempban` | Temporarily ban a user | Ban Members |
| `/unban` | Unban a user | Ban Members |
| `/lock` | Lock a channel | Manage Channels |
| `/unlock` | Unlock a channel | Manage Channels |
| `/purge` | Delete messages | Manage Messages |
| `/slowmode` | Set channel slowmode | Manage Channels |

### ⚙️ Admin Commands

| Command | Description | Permission Required |
|---------|-------------|---------------------|
| `/setup` | Initial server configuration | Manage Guild |
| `/keystone-setup` | Configure keystone tracking | Manage Guild |
| `/trivia-setup` | Configure trivia system | Manage Guild |
| `/logging-setup` | Set up logging channels | Manage Guild |
| `/roles` | Manage self-assignable roles | Manage Roles |
| `/automod` | Configure auto-moderation | Manage Guild |

### 🎭 Role Management

| Command | Description | Permission Required |
|---------|-------------|---------------------|
| `/roles setup` | Create role selector message | Manage Roles |
| `/roles add` | Add self-assignable role | Manage Roles |
| `/roles remove` | Remove self-assignable role | Manage Roles |
| `/roles list` | List all self-assignable roles | Manage Roles |

### 📊 Utility Commands

| Command | Description |
|---------|-------------|
| `/serverinfo` | Display server information |
| `/userinfo` | Display user information |
| `/ping` | Check bot latency |
| `/help` | Show help information |
| `/stats` | Show bot statistics |

### 🎉 Event Commands

| Command | Description | Permission Required |
|---------|-------------|---------------------|
| `/event create` | Create a new event | Manage Events |
| `/event list` | List upcoming events | None |
| `/event join` | Join an event | None |
| `/event leave` | Leave an event | None |
| `/event cancel` | Cancel an event | Manage Events |

---

## 🗄️ Database Schema

### Core Tables

#### `guild_config`
Stores per-guild configuration settings including prefixes, channels, and feature toggles.

#### `guild_settings`
Manages guild-specific settings for keystone tracking, error logging, and heartbeat channels.

#### `users`
User profiles with XP, trivia stats, and Blizzard OAuth tokens.

#### `wow_characters`
WoW character data including name, realm, region, and Mythic+ scores.

#### `guild_characters`
Junction table linking guilds to the characters they track.

### WoW Integration Tables

#### `keystone_posts`
Per-guild deduplication for keystone run notifications.

#### `trivia_questions`
AI-generated trivia questions with options, answers, and difficulty.

#### `trivia_answered`
Tracks which users have answered which questions.

#### `guild_trivia_settings`
Per-guild trivia configuration (channel, interval, enabled status).

### Moderation Tables

#### `mod_logs`
Complete audit log of all moderation actions.

#### `warnings`
User warning records with timestamps and reasons.

#### `temp_bans`
Temporary ban tracking with expiration times.

### Feature Tables

#### `self_assignable_roles`
Configuration for self-assignable roles per guild.

#### `guild_events`
Event management with participants and status tracking.

#### `blizzard_cache`
API response caching to reduce external requests.

---

## 🔨 Development

### Project Structure

```
evocore-bot/
├── commands/           # Slash command handlers
│   ├── admin/         # Admin-only commands
│   ├── moderation/    # Moderation commands
│   ├── utility/       # Utility commands
│   └── wow/           # WoW-related commands
├── database/          # Database connection and queries
├── events/            # Discord event handlers
├── interactions/      # Button/select menu handlers
├── misc/              # Trivia, roles, welcome systems
├── services/          # Background services (keystone tracking, heartbeat)
├── utils/             # Utility functions (logging, embeds, etc.)
├── index.js           # Main bot entry point
├── config.js          # Bot configuration
└── deploy-commands.js # Command deployment script
```

### Adding New Features

#### 1. Creating a New Command

```javascript
// commands/category/mycommand.js
const { SlashCommandBuilder } = require('discord.js');

module.exports = {
  data: new SlashCommandBuilder()
    .setName('mycommand')
    .setDescription('Description of my command'),
  
  async execute(interaction) {
    await interaction.reply('Hello from my command!');
  }
};
```

#### 2. Adding Database Functions

```javascript
// database/database.js
async function myNewFunction(param) {
  const [rows] = await pool.query('SELECT * FROM table WHERE id = ?', [param]);
  return rows;
}

// Add to module.exports
module.exports = {
  // ... existing exports
  myNewFunction,
};
```

#### 3. Creating Background Services

```javascript
// services/myservice.js
async function startMyService(client) {
  setInterval(async () => {
    // Service logic here
  }, 60000); // Run every minute
}

module.exports = { startMyService };
```

### Testing

```bash
# Run tests
npm test

# Test specific file
npm test -- database.test.js
```

### Logging

The bot uses Winston for comprehensive logging:

- **Console**: Color-coded output with timestamps
- **Files**: `logs/combined.log` and `logs/error.log`
- **Discord**: Optional error logging to dedicated channel

---

## 🤝 Contributing

We welcome contributions! Please follow these guidelines:

### 1. Fork & Clone

```bash
git clone https://github.com/yourusername/evocore-bot.git
cd evocore-bot
git checkout -b feature/my-feature
```

### 2. Make Changes

- Write clean, documented code
- Follow existing code style
- Add tests for new features
- Update documentation

### 3. Test Thoroughly

- Test all new commands
- Verify database changes
- Check error handling
- Test multi-guild scenarios

### 4. Submit Pull Request

- Clear description of changes
- Reference any related issues
- Include screenshots if UI changes
- Ensure all tests pass

### Code Style Guidelines

- Use **async/await** over promises
- **4-space indentation**
- Descriptive variable names
- Comment complex logic
- Handle all errors gracefully

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 🆘 Support

### Documentation

- [Full Documentation](DOCUMENTATION.md)
- [Setup Guide](SETUP.md)
- [Changelog](CHANGELOG.md)

### Community

- **Discord Server**: [Join our Discord](https://discord.gg/yourserver)
- **Issues**: [GitHub Issues](https://github.com/yourusername/evocore-bot/issues)
- **Discussions**: [GitHub Discussions](https://github.com/yourusername/evocore-bot/discussions)

### Frequently Asked Questions

**Q: Why isn't the bot tracking keystones?**
- Ensure characters are added with `/keystone-setup add-character`
- Verify the Blizzard API credentials are correct
- Check that the channel is set with `/keystone-setup channel`

**Q: How do I generate trivia questions?**
- Only bot owners can use `/generate-trivia`
- Requires a valid Gemini API key in `.env`

**Q: Can I host this bot myself?**
- Yes! Follow the installation guide above
- Requires a VPS or dedicated server for 24/7 uptime

**Q: How do I update the bot?**
```bash
git pull origin main
npm install
pm2 restart evocore
```

---

## 🙏 Acknowledgments

- **Discord.js** - The powerful Discord API wrapper
- **Blizzard Entertainment** - World of Warcraft API
- **Raider.IO** - Mythic+ scoring data
- **Google Gemini** - AI-powered trivia generation
- All contributors and community members

---

## 📊 Statistics

![GitHub stars](https://img.shields.io/github/stars/yourusername/evocore-bot?style=social)
![GitHub forks](https://img.shields.io/github/forks/yourusername/evocore-bot?style=social)
![GitHub issues](https://img.shields.io/github/issues/yourusername/evocore-bot)
![GitHub pull requests](https://img.shields.io/github/issues-pr/yourusername/evocore-bot)

---

<div align="center">

**[⬆ Back to Top](#evocore-discord-bot)**

Made with ❤️ by the EvoCore Team

</div>
