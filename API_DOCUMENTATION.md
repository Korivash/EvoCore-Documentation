# EvoCore Bot - API Documentation

## Table of Contents

1. [Database API](#database-api)
2. [Blizzard API Integration](#blizzard-api-integration)
3. [Internal Services](#internal-services)
4. [Event System](#event-system)
5. [Utilities](#utilities)

---

## Database API

All database functions are exported from `database/database.js` and use MySQL connection pooling.

### Guild Configuration

#### `getGuildConfig(guildId)`
Retrieves guild configuration settings.

**Parameters:**
- `guildId` (string): Discord guild ID

**Returns:** Guild config object or null

**Example:**
```javascript
const config = await db.getGuildConfig('123456789012345678');
console.log(config.prefix); // "!"
```

#### `updateGuildConfig(guildId, config)`
Updates guild configuration with provided values.

**Parameters:**
- `guildId` (string): Discord guild ID
- `config` (object): Configuration fields to update

**Example:**
```javascript
await db.updateGuildConfig('123456789012345678', {
  prefix: '$',
  auto_mod_enabled: true,
  max_warnings: 5
});
```

---

### Keystone Tracking

#### `getAllGuildsWithKeystoneTracking()`
Returns all guilds that have keystone tracking configured.

**Returns:** Array of guild settings with keystone_channel_id

**Example:**
```javascript
const guilds = await db.getAllGuildsWithKeystoneTracking();
for (const guild of guilds) {
  console.log(`Guild ${guild.guild_id} -> Channel ${guild.keystone_channel_id}`);
}
```

#### `hasKeystoneBeenPosted(guildId, runId)`
Checks if a specific keystone run has been posted to a guild.

**Parameters:**
- `guildId` (string): Discord guild ID
- `runId` (string): Unique run identifier

**Returns:** Boolean

**Example:**
```javascript
const runId = '12345-678-15-1234567890';
const posted = await db.hasKeystoneBeenPosted('123456789012345678', runId);
if (!posted) {
  // Post the run
  await channel.send(embed);
  await db.markKeystoneAsPosted(guildId, runId, characterId);
}
```

#### `markKeystoneAsPosted(guildId, runId, characterId)`
Records that a keystone run has been posted to prevent duplicates.

**Parameters:**
- `guildId` (string): Discord guild ID
- `runId` (string): Unique run identifier
- `characterId` (number, optional): WoW character ID

**Returns:** void

#### `getGuildCharacters(guildId)`
Gets all WoW characters tracked by a specific guild.

**Parameters:**
- `guildId` (string): Discord guild ID

**Returns:** Array of character objects

**Example:**
```javascript
const characters = await db.getGuildCharacters('123456789012345678');
characters.forEach(char => {
  console.log(`${char.name} - ${char.realm} (${char.region})`);
});
```

#### `linkGuildCharacter(guildId, characterId)`
Links a WoW character to a guild for tracking.

**Parameters:**
- `guildId` (string): Discord guild ID
- `characterId` (number): Character ID from wow_characters table

**Example:**
```javascript
const charId = await db.ensureCharacter(discordId, {
  name: 'Souldrinker',
  realm: 'Area-52',
  region: 'us'
});
await db.linkGuildCharacter(interaction.guild.id, charId);
```

#### `unlinkGuildCharacter(guildId, characterId)`
Removes a character from guild tracking.

**Parameters:**
- `guildId` (string): Discord guild ID
- `characterId` (number): Character ID to unlink

---

### Character Management

#### `registerCharacter(discordId, name, realm, region)`
Registers a new WoW character for a user.

**Parameters:**
- `discordId` (string): Discord user ID
- `name` (string): Character name
- `realm` (string): Realm name (e.g., "Area-52")
- `region` (string): Region code ("us", "eu", "kr", "tw")

**Returns:** Character ID

**Example:**
```javascript
const charId = await db.registerCharacter(
  interaction.user.id,
  'Souldrinker',
  'Area-52',
  'us'
);
```

#### `listCharacters(discordId)`
Lists all characters registered by a user.

**Parameters:**
- `discordId` (string): Discord user ID

**Returns:** Array of character objects

#### `updateCharacterScore(characterId, score)`
Updates a character's Mythic+ score.

**Parameters:**
- `characterId` (number): Character ID
- `score` (number): New Mythic+ score

#### `getAllRegisteredCharacters()`
Gets all registered characters across all users.

**Returns:** Array of all character objects

---

### Trivia System

#### `getAllGuildsWithTrivia()`
Returns guilds with trivia enabled.

**Returns:** Array of guild trivia settings

**Example:**
```javascript
const guilds = await db.getAllGuildsWithTrivia();
for (const guild of guilds) {
  if (shouldPostTrivia(guild)) {
    await postQuestionToGuild(client, guild.guild_id, guild.trivia_channel_id);
  }
}
```

#### `getTriviaSettings(guildId)`
Gets trivia configuration for a specific guild.

**Parameters:**
- `guildId` (string): Discord guild ID

**Returns:** Trivia settings object or null

**Example:**
```javascript
const settings = await db.getTriviaSettings('123456789012345678');
console.log(`Interval: ${settings.trivia_interval} minutes`);
console.log(`Enabled: ${settings.trivia_enabled}`);
```

#### `setTriviaChannel(guildId, channelId)`
Sets the trivia channel for a guild.

**Parameters:**
- `guildId` (string): Discord guild ID
- `channelId` (string): Discord channel ID

#### `setTriviaEnabled(guildId, enabled)`
Enables or disables trivia for a guild.

**Parameters:**
- `guildId` (string): Discord guild ID
- `enabled` (boolean): Enable/disable state

#### `setTriviaInterval(guildId, minutes)`
Sets trivia posting interval.

**Parameters:**
- `guildId` (string): Discord guild ID
- `minutes` (number): Interval in minutes (15-1440)

#### `getRandomTriviaQuestion()`
Retrieves a random trivia question from the database.

**Returns:** Question object with options and answer

**Example:**
```javascript
const question = await db.getRandomTriviaQuestion();
const embed = new EmbedBuilder()
  .setTitle('🎲 WoW Trivia')
  .setDescription(question.question)
  .addFields(
    question.options.map((opt, i) => ({
      name: String.fromCharCode(65 + i),
      value: opt,
      inline: true
    }))
  );
```

#### `hasAnswered(discordId, questionId)`
Checks if a user has already answered a question.

**Parameters:**
- `discordId` (string): Discord user ID
- `questionId` (string): Question identifier

**Returns:** Boolean

#### `markAnswered(discordId, questionId)`
Records that a user has answered a question.

**Parameters:**
- `discordId` (string): Discord user ID
- `questionId` (string): Question identifier

#### `addTriviaXP(discordId, amount)`
Awards XP to a user for correct trivia answers.

**Parameters:**
- `discordId` (string): Discord user ID
- `amount` (number): XP amount to add

#### `getTriviaLeaderboard(limit)`
Gets top trivia players by correct answers.

**Parameters:**
- `limit` (number): Number of results to return

**Returns:** Array of user objects with scores

---

### Self-Assignable Roles

#### `addSelfAssignableRole(guildId, roleId, roleName, emoji, description)`
Adds a role to the self-assignable list.

**Parameters:**
- `guildId` (string): Discord guild ID
- `roleId` (string): Discord role ID
- `roleName` (string): Role display name
- `emoji` (string): Emoji to display
- `description` (string): Role description

**Example:**
```javascript
await db.addSelfAssignableRole(
  interaction.guild.id,
  role.id,
  'Gaming',
  '🎮',
  'For active gamers'
);
```

#### `getSelfAssignableRoles(guildId)`
Gets all self-assignable roles for a guild.

**Parameters:**
- `guildId` (string): Discord guild ID

**Returns:** Array of role objects

#### `removeSelfAssignableRole(guildId, roleId)`
Removes a role from self-assignable list.

**Parameters:**
- `guildId` (string): Discord guild ID
- `roleId` (string): Discord role ID

---

### Moderation

#### `addModLog(guildId, userId, moderatorId, action, reason, duration)`
Logs a moderation action.

**Parameters:**
- `guildId` (string): Discord guild ID
- `userId` (string): Target user ID
- `moderatorId` (string): Moderator user ID
- `action` (string): Action type ("warn", "mute", "kick", "ban")
- `reason` (string, optional): Reason for action
- `duration` (number, optional): Duration in minutes

**Returns:** Log entry ID

**Example:**
```javascript
await db.addModLog(
  interaction.guild.id,
  target.id,
  interaction.user.id,
  'warn',
  'Spam in chat',
  null
);
```

#### `getModLogs(guildId, userId, limit)`
Retrieves moderation logs for a user.

**Parameters:**
- `guildId` (string): Discord guild ID
- `userId` (string): Target user ID
- `limit` (number, optional): Max results (default: 10)

**Returns:** Array of log entries

#### `addWarning(guildId, userId, moderatorId, reason)`
Adds a warning to a user.

**Parameters:**
- `guildId` (string): Discord guild ID
- `userId` (string): Target user ID
- `moderatorId` (string): Moderator user ID
- `reason` (string): Warning reason

#### `getWarningCount(guildId, userId)`
Gets the number of warnings a user has.

**Parameters:**
- `guildId` (string): Discord guild ID
- `userId` (string): Target user ID

**Returns:** Warning count (number)

#### `clearWarnings(guildId, userId)`
Clears all warnings for a user.

**Parameters:**
- `guildId` (string): Discord guild ID
- `userId` (string): Target user ID

#### `addTempBan(guildId, userId, expiresAt, reason)`
Records a temporary ban.

**Parameters:**
- `guildId` (string): Discord guild ID
- `userId` (string): Target user ID
- `expiresAt` (Date): Ban expiration time
- `reason` (string): Ban reason

#### `getExpiredTempBans()`
Gets all temporary bans that have expired.

**Returns:** Array of expired ban records

---

## Blizzard API Integration

### Authentication

The bot uses OAuth 2.0 client credentials flow for Blizzard API access.

#### Token Management

Tokens are automatically managed by the `getBlizzardToken()` function in services:

```javascript
const token = await getBlizzardToken();
```

This function:
1. Sends credentials to Blizzard OAuth endpoint
2. Receives and returns access token
3. Tokens are short-lived and refreshed as needed

### API Endpoints Used

#### Character Profile
```
GET https://{region}.api.blizzard.com/profile/wow/character/{realm}/{character}
```

Returns basic character information including:
- Name, realm, level
- Class, race, faction
- Active spec
- Guild membership

#### Mythic+ Profile
```
GET https://{region}.api.blizzard.com/profile/wow/character/{realm}/{character}/mythic-keystone-profile
```

Returns:
- Current season score
- Best runs per dungeon
- Overall rating

#### Mythic+ Season Details
```
GET https://{region}.api.blizzard.com/profile/wow/character/{realm}/{character}/mythic-keystone-profile/season/{seasonId}
```

Returns detailed season statistics.

#### Period Data
```
GET https://{region}.api.blizzard.com/profile/wow/character/{realm}/{character}/mythic-keystone-profile/period/{periodId}
```

Returns runs completed in a specific weekly period.

### Rate Limiting

The bot implements several rate limiting strategies:

1. **Request Caching**: API responses cached for 5 minutes
2. **Batch Processing**: Multiple characters checked in batches
3. **Interval Spacing**: 5-minute intervals between full scans
4. **Error Backoff**: Exponential backoff on API errors

### Example Usage

```javascript
const fetch = require('node-fetch');

async function getCharacterProfile(name, realm, region = 'us') {
  const token = await getBlizzardToken();
  const url = `https://${region}.api.blizzard.com/profile/wow/character/${realm.toLowerCase()}/${name.toLowerCase()}?namespace=profile-${region}&locale=en_US&access_token=${token}`;
  
  const response = await fetch(url);
  if (!response.ok) {
    throw new Error(`API Error: ${response.status}`);
  }
  
  return await response.json();
}
```

---

## Internal Services

### Keystone Tracker (`services/keystoneTracker.js`)

#### `checkKeystones(client)`
Main function that checks for new keystone completions.

**Process:**
1. Get all guilds with keystone tracking enabled
2. For each guild, get tracked characters
3. Fetch period data from Blizzard API
4. Check for new runs not yet posted
5. Create and send embed to guild channel
6. Mark run as posted

**Called:** Every 5 minutes via setInterval

**Example Embed Output:**
```javascript
{
  title: "✅ Mythic+ Completed!",
  description: "+15 Tazavesh: Streets of Wonder",
  color: 0x00FF00,
  fields: [
    { name: "⏱️ Clear Time", value: "31:53", inline: true },
    { name: "📊 Rating", value: "368.3", inline: true },
    { name: "👤 Character", value: "Name - Realm", inline: true },
    { name: "🔮 Affixes", value: "👑 Tyrannical\n🛡️ Fortified..." },
    { name: "👥 Group Composition", value: "🛡️ Tank\n💚 Healer..." }
  ]
}
```

### Trivia System (`misc/trivia.js`)

#### `cycleTrivia(client)`
Manages multi-guild trivia posting.

**Process:**
1. Check all guilds with trivia enabled
2. For each guild, check if interval has passed
3. Post question to guild's channel
4. Set 30-minute timeout for answer collection
5. Update last_trivia_at timestamp

**Called:** Every minute to check intervals

#### `handleTriviaInteraction(interaction)`
Handles button clicks on trivia questions.

**Process:**
1. Verify question is still active
2. Check if user already answered
3. Check wrong-answer cooldown
4. Validate answer
5. Award XP or apply cooldown
6. Update embed to show result

**Returns:** Boolean (true if handled)

### Heartbeat System (`index.js`)

#### `startHeartbeat()`
Monitors bot health and sends status updates.

**Features:**
- 5-minute heartbeat interval
- Tracks uptime, memory, guild count
- Logs to console and Discord channel
- Detects and alerts on failures

**Logged Metrics:**
- Uptime (hours and minutes)
- Memory usage (MB)
- Guild count
- WebSocket ping

---

## Event System

### Event Creation

```javascript
const eventId = await db.createEvent(
  guildId,
  organizerId,
  'Raid Night',
  'Heroic Nerub-ar Palace progression',
  eventDate,
  'raid',
  20, // max participants
  channelId
);
```

### Participant Management

```javascript
// Add participant
await db.addEventParticipant(
  eventId,
  userId,
  'accepted',
  'Paladin',
  'Tank'
);

// Update participant role
await db.updateEventParticipantRole(eventId, userId, 'Healer');

// Get all participants
const participants = await db.getEventParticipants(eventId);
```

### Event Status

Events can have statuses:
- `accepted` - Confirmed attendance
- `declined` - Not attending
- `tentative` - Maybe attending
- `late` - Will be late

---

## Utilities

### Logging (`utils/logging.js`)

#### Winston Logger

```javascript
const logger = require('./utils/logging');

logger.info('Bot started successfully');
logger.error('Database connection failed', error);
logger.warn('Rate limit approaching');
logger.debug('Debug information', data);
```

#### Discord Logging

```javascript
const { logErrorToDiscord, logServerEvent } = require('./utils/logging');

// Log errors to Discord channel
await logErrorToDiscord(client, error, 'Command Execution');

// Log server join/leave
await logServerEvent(guild, 'join');
await logServerEvent(guild, 'leave');
```

### Embeds (`utils/embeds.js`)

Helper functions for consistent embed formatting:

```javascript
const { createSuccessEmbed, createErrorEmbed, createInfoEmbed } = require('./utils/embeds');

const embed = createSuccessEmbed('Success', 'Operation completed');
const errorEmbed = createErrorEmbed('Error', 'Something went wrong');
const infoEmbed = createInfoEmbed('Info', 'Here is some information');
```

### Custom IDs (`utils/customId.js`)

Generate and parse custom IDs for buttons/select menus:

```javascript
const { generateCustomId, parseCustomId } = require('./utils/customId');

// Generate
const customId = generateCustomId('event', eventId, 'accept');
// Returns: "event_12345_accept"

// Parse
const { type, id, action } = parseCustomId('event_12345_accept');
```

---

## Error Handling

All database functions and API calls should be wrapped in try-catch blocks:

```javascript
try {
  const characters = await db.getGuildCharacters(guildId);
  // Process characters
} catch (error) {
  logger.error('Error fetching guild characters:', error);
  await logErrorToDiscord(client, error, 'Guild Character Fetch');
}
```

### Common Error Codes

- `ER_DUP_ENTRY`: Duplicate database entry
- `ER_NO_REFERENCED_ROW`: Foreign key constraint violation
- `ECONNREFUSED`: Database connection refused
- `ETIMEDOUT`: Request timeout
- `404`: Blizzard API - Character not found
- `401`: Blizzard API - Invalid credentials
- `429`: Blizzard API - Rate limited

---

## Best Practices

1. **Always validate input** before database operations
2. **Use parameterized queries** to prevent SQL injection
3. **Handle API errors gracefully** with user-friendly messages
4. **Cache API responses** when appropriate
5. **Log all errors** for debugging
6. **Use transactions** for multi-step database operations
7. **Implement rate limiting** for user-facing commands
8. **Document new functions** with JSDoc comments

---

## Performance Considerations

### Database Optimization

- Use indexes on frequently queried columns
- Limit result sets with LIMIT clauses
- Use connection pooling (already configured)
- Clean up old data periodically

### API Optimization

- Cache responses with reasonable TTL
- Batch requests when possible
- Implement exponential backoff
- Monitor rate limits

### Memory Management

- Clear intervals on shutdown
- Remove event listeners properly
- Limit cache sizes
- Use streaming for large datasets

---

## Security Notes

- Never expose tokens or credentials
- Validate all user input
- Use parameterized queries
- Implement permission checks
- Rate limit sensitive operations
- Log security-related events

---

For more information, see the main [README](README.md) or join our [Discord server](https://discord.gg/yourserver).
