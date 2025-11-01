# API Documentation

## Overview

This document describes the internal APIs, database schema, and integration points for the EvoCore CrypticNet Discord bot.

## Table of Contents

1. [Database Schema](#database-schema)
2. [Blizzard API Integration](#blizzard-api-integration)
3. [Raider.IO API](#raiderio-api)
4. [Google Gemini AI](#google-gemini-ai)
5. [Top.gg API](#topgg-api)
6. [Internal Services](#internal-services)
7. [Event System](#event-system)
8. [Error Handling](#error-handling)

---

## Database Schema

### Core Tables

#### `guilds`
Guild configuration and settings.

```sql
CREATE TABLE guilds (
  id INT AUTO_INCREMENT PRIMARY KEY,
  guild_id VARCHAR(20) UNIQUE NOT NULL,
  prefix VARCHAR(10) DEFAULT '!',
  mod_role_id VARCHAR(20),
  admin_role_id VARCHAR(20),
  log_channel_id VARCHAR(20),
  welcome_channel_id VARCHAR(20),
  keystone_channel_id VARCHAR(20),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

#### `users`
User data and WoW character registrations.

```sql
CREATE TABLE users (
  id INT AUTO_INCREMENT PRIMARY KEY,
  discord_id VARCHAR(20) UNIQUE NOT NULL,
  wow_character_name VARCHAR(50),
  wow_realm VARCHAR(50),
  wow_region VARCHAR(5) DEFAULT 'us',
  blizzard_access_token TEXT,
  blizzard_refresh_token TEXT,
  blizzard_token_expires BIGINT,
  level INT DEFAULT 1,
  xp INT DEFAULT 0,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

#### `moderation_logs`
Tracks all moderation actions.

```sql
CREATE TABLE moderation_logs (
  id INT AUTO_INCREMENT PRIMARY KEY,
  guild_id VARCHAR(20) NOT NULL,
  user_id VARCHAR(20) NOT NULL,
  moderator_id VARCHAR(20) NOT NULL,
  action VARCHAR(20) NOT NULL,
  reason TEXT,
  duration INT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

#### `warnings`
User warnings system.

```sql
CREATE TABLE warnings (
  id INT AUTO_INCREMENT PRIMARY KEY,
  guild_id VARCHAR(20) NOT NULL,
  user_id VARCHAR(20) NOT NULL,
  moderator_id VARCHAR(20) NOT NULL,
  reason TEXT NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

#### `temp_bans`
Temporary bans that auto-expire.

```sql
CREATE TABLE temp_bans (
  id INT AUTO_INCREMENT PRIMARY KEY,
  guild_id VARCHAR(20) NOT NULL,
  user_id VARCHAR(20) NOT NULL,
  expires_at BIGINT NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

#### `keystone_scores`
Cached M+ scores from Raider.IO.

```sql
CREATE TABLE keystone_scores (
  id INT AUTO_INCREMENT PRIMARY KEY,
  character_name VARCHAR(50) NOT NULL,
  realm VARCHAR(50) NOT NULL,
  region VARCHAR(5) NOT NULL,
  score FLOAT DEFAULT 0,
  tank_score FLOAT DEFAULT 0,
  healer_score FLOAT DEFAULT 0,
  dps_score FLOAT DEFAULT 0,
  last_updated TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

---

## Blizzard API Integration

### Authentication

The bot uses OAuth 2.0 Client Credentials flow for Blizzard API access.

**Endpoint:** `https://oauth.battle.net/token`

```javascript
const response = await fetch('https://oauth.battle.net/token', {
  method: 'POST',
  headers: {
    'Authorization': 'Basic ' + Buffer.from(
      `${CLIENT_ID}:${CLIENT_SECRET}`
    ).toString('base64'),
    'Content-Type': 'application/x-www-form-urlencoded'
  },
  body: 'grant_type=client_credentials'
});
```

### Character Profile API

**Base URL:** `https://{region}.api.blizzard.com/profile/wow/character/{realm}/{character}`

#### Get Character Summary
```
GET /profile/wow/character/{realm}/{character}?namespace=profile-{region}&locale=en_US
```

Returns: Basic character information including level, race, class, faction.

#### Get Character Equipment
```
GET /profile/wow/character/{realm}/{character}/equipment?namespace=profile-{region}&locale=en_US
```

Returns: Currently equipped items with item level and stats.

#### Get Character Mythic+ Profile
```
GET /profile/wow/character/{realm}/{character}/mythic-keystone-profile?namespace=profile-{region}&locale=en_US
```

Returns: Current season M+ rating and best runs.

#### Get Character PvP Summary
```
GET /profile/wow/character/{realm}/{character}/pvp-summary?namespace=profile-{region}&locale=en_US
```

Returns: Arena and RBG ratings for current season.

### WoW Token API

**Endpoint:** `https://{region}.api.blizzard.com/data/wow/token/index`

Returns current WoW token price in gold for the specified region.

### Rate Limits

- 100 requests per second per API key
- 36,000 requests per hour per API key
- Implements exponential backoff on 429 responses

---

## Raider.IO API

### Character Profile

**Endpoint:** `https://raider.io/api/v1/characters/profile`

**Parameters:**
- `region` - us, eu, kr, tw
- `realm` - Character realm (URL encoded)
- `name` - Character name
- `fields` - Comma-separated fields to include

**Example Request:**
```javascript
const url = `https://raider.io/api/v1/characters/profile?region=us&realm=${encodeURIComponent(realm)}&name=${name}&fields=mythic_plus_scores_by_season:current,mythic_plus_recent_runs`;

const response = await fetch(url);
const data = await response.json();
```

**Response:**
```json
{
  "name": "Charactername",
  "race": "Human",
  "class": "Paladin",
  "active_spec_name": "Protection",
  "mythic_plus_scores_by_season": [
    {
      "season": "season-tww-1",
      "scores": {
        "all": 2834.5,
        "dps": 0,
        "healer": 0,
        "tank": 2834.5
      }
    }
  ],
  "mythic_plus_recent_runs": [
    {
      "dungeon": "The Dawnbreaker",
      "mythic_level": 12,
      "completed_at": "2024-10-28T10:30:00.000Z",
      "num_keystone_upgrades": 1
    }
  ]
}
```

### Rate Limits

- 300 requests per minute
- Bot implements caching to reduce API calls
- Scores cached for 5 minutes

---

## Google Gemini AI

### Configuration

```javascript
const { GoogleGenerativeAI } = require('@google/generative-ai');
const genAI = new GoogleGenerativeAI(process.env.GEMINI_API_KEY);
```

### Text Generation

```javascript
const model = genAI.getGenerativeModel({ model: 'gemini-pro' });

const result = await model.generateContent(prompt);
const response = result.response.text();
```

### Image Generation

```javascript
const model = genAI.getGenerativeModel({ model: 'gemini-pro-vision' });

const imageParts = [{
  inlineData: {
    data: Buffer.from(imageBuffer).toString('base64'),
    mimeType: 'image/jpeg'
  }
}];

const result = await model.generateContent([prompt, ...imageParts]);
```

### Rate Limits

- Free tier: 60 requests per minute
- Paid tier: Higher limits based on quota
- Implement request queuing for high-traffic scenarios

---

## Top.gg API

### Update Server Count

**Endpoint:** `POST https://top.gg/api/bots/{bot_id}/stats`

**Headers:**
```javascript
{
  'Authorization': process.env.TOPGG_TOKEN,
  'Content-Type': 'application/json'
}
```

**Body:**
```json
{
  "server_count": 150
}
```

**Implementation:**
```javascript
const { startTopggUpdater } = require('./services/topgg');

// In ready event
startTopggUpdater(client);
```

The service automatically:
- Updates every hour
- Logs successes and failures
- Handles network errors gracefully
- Skips if token not configured

---

## Internal Services

### Heartbeat System

Monitors bot health and uptime.

**File:** `services/heartbeat.js`

```javascript
const { startHeartbeatEmbeds } = require('./services/heartbeat');

// Updates heartbeat embed every 5 minutes
await startHeartbeatEmbeds(client);
```

**Tracks:**
- Bot uptime
- Memory usage
- Guild count
- WebSocket ping
- Last heartbeat timestamp

### Status Rotation

Rotates bot status messages.

**File:** `services/status.js`

```javascript
const { rotateStatus } = require('./services/status');

rotateStatus(client);
```

**Example Statuses:**
- `Playing with {guildCount} servers`
- `Watching {userCount} users`
- `Listening to /help`
- Custom WoW-themed messages

### Keystone Tracker

Monitors guild members' M+ runs.

**File:** `services/keystoneTracker.js`

```javascript
const { checkKeystones } = require('./services/keystoneTracker');

// Check every 5 minutes
setInterval(() => checkKeystones(client), 5 * 60 * 1000);
```

Sends notifications when:
- New keystones completed
- Score milestones reached
- Personal bests achieved

---

## Event System

### Guild Join/Leave

**File:** `events/guildCreate.js`, `events/guildDelete.js`

Handles:
- Database initialization for new guilds
- Welcome message to server owner
- Cleanup on bot removal
- Logging to bot owner

### Member Events

**File:** `misc/welcome.js`

Handles:
- Welcome messages for new members
- Role assignment on join
- Leave notifications
- Member count updates

### Message Events

**Files:** Various interaction handlers

Handles:
- Command cooldowns
- Permission checks
- XP gain from messages
- Auto-moderation filters

---

## Error Handling

### Global Error Handlers

```javascript
process.on('unhandledRejection', async (error) => {
  await sendErrorLog(client, error, 'Unhandled Promise Rejection');
});

process.on('uncaughtException', async (error) => {
  await sendErrorLog(client, error, 'Uncaught Exception');
  setTimeout(() => process.exit(1), 1000);
});
```

### Error Logging

**File:** `utils/errorlog.js`

```javascript
const { sendErrorLog } = require('./utils/errorlog');

try {
  // Risky operation
} catch (error) {
  await sendErrorLog(client, error, 'Operation Description');
}
```

Sends formatted error embeds to configured error log channel including:
- Error message and stack trace
- Timestamp
- Context description
- Bot environment info

### Command Error Handling

All commands should implement:

```javascript
async execute(interaction) {
  try {
    // Command logic
  } catch (error) {
    logger.error(`Error in ${interaction.commandName}:`, error);
    await interaction.reply({
      content: '❌ An error occurred while executing this command.',
      ephemeral: true
    });
  }
}
```

---

## Service Methods Reference

### Database (`database/database.js`)

```javascript
// Guild Management
await db.getGuildConfig(guildId);
await db.setGuildConfig(guildId, config);

// User Management
await db.getOrCreateUser(discordId);
await db.registerCharacter(discordId, charName, realm, region);
await db.unregisterCharacter(discordId);

// Moderation
await db.addWarning(guildId, userId, modId, reason);
await db.getWarnings(guildId, userId);
await db.clearWarnings(guildId, userId);
await db.addTempBan(guildId, userId, expiresAt);
await db.removeTempBan(guildId, userId);
await db.getExpiredTempBans();

// Logging
await db.logModerationAction(guildId, userId, modId, action, reason);
await db.getModerationLogs(guildId, limit);

// Keystones
await db.updateKeystoneScore(charName, realm, region, scores);
await db.getKeystoneScores(charName, realm, region);
```

### Blizzard (`services/blizzard.js`)

```javascript
const { getAccessToken } = require('./services/blizzard');

// Get OAuth token
const token = await getAccessToken();

// Token is cached and automatically refreshed
```

### Logging (`utils/logging.js`)

```javascript
const logger = require('./utils/logging');

logger.info('Information message');
logger.warn('Warning message');
logger.error('Error message', error);
logger.debug('Debug message');
```

---

## Configuration

### Environment Variables

See `.env.example` for all available configuration options.

**Required:**
- `DISCORD_TOKEN`
- `DISCORD_CLIENT_ID`
- `DB_HOST`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`
- `BLIZZARD_CLIENT_ID`, `BLIZZARD_CLIENT_SECRET`

**Optional:**
- `GEMINI_API_KEY` - For AI features
- `TOPGG_TOKEN` - For Top.gg integration
- `ERROR_LOG_CHANNEL_ID` - Error logging
- `HEARTBEAT_CHANNEL_ID` - Heartbeat monitoring
- `SERVER_LOG_CHANNEL_ID` - Server event logs
- `TRIVIA_CHANNEL_ID` - Trivia questions

### Bot Configuration (`config.js`)

```javascript
module.exports = {
  defaultPrefix: '!',
  colors: {
    primary: '#5865F2',
    success: '#57F287',
    warning: '#FEE75C',
    error: '#ED4245'
  },
  cooldowns: {
    default: 3,
    moderation: 0,
    wow: 5
  }
};
```

---

## Testing

### Running Tests

```bash
npm test
```

### Test Files

- `__tests__/database.test.js` - Database operations
- `__tests__/keystone.test.js` - M+ tracking

### Manual Testing Checklist

- [ ] Bot starts without errors
- [ ] Commands deploy successfully
- [ ] Database connection works
- [ ] Slash commands respond
- [ ] WoW API integration functional
- [ ] AI commands work (if configured)
- [ ] Moderation actions logged
- [ ] Heartbeat updates regularly
- [ ] Top.gg stats update (if configured)

---

## Deployment

### Production Checklist

1. Set `NODE_ENV=production` in `.env`
2. Configure all required environment variables
3. Set up MySQL database with proper permissions
4. Run `node deploy-commands.js` to register commands
5. Use PM2 for process management
6. Set up log rotation
7. Configure automated backups
8. Monitor error logs
9. Set up uptime monitoring
10. Test all critical features

### PM2 Process Management

```bash
# Start
pm2 start ecosystem.config.js

# Monitor
pm2 monit
pm2 logs bot

# Restart
pm2 restart bot
pm2 reload bot  # Zero downtime

# Stop
pm2 stop bot
pm2 delete bot

# Startup script
pm2 startup
pm2 save
```

---

## Security Best Practices

1. **Never commit .env files** - Use .env.example instead
2. **Rotate API keys regularly** - Especially Blizzard and Discord tokens
3. **Use environment variables** - Never hardcode credentials
4. **Validate user input** - Prevent injection attacks
5. **Rate limit commands** - Prevent abuse
6. **Sanitize database queries** - Use parameterized queries
7. **Keep dependencies updated** - Regular `npm audit` and updates
8. **Monitor error logs** - Watch for suspicious activity
9. **Limit bot permissions** - Only request necessary permissions
10. **Secure OAuth callback** - Use HTTPS in production

---

## Maintenance Tasks

### Daily
- Monitor error logs
- Check heartbeat status
- Verify database backups

### Weekly
- Review moderation logs
- Check API rate limits
- Update dependencies (if security issues)

### Monthly
- Full dependency update: `npm update`
- Database optimization
- Performance review
- Clear old moderation logs

### As Needed
- Deploy new commands
- Update configuration
- Add new features
- Fix reported bugs

---

For additional support or questions, please contact the development team.
