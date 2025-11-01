# AutoMod Integration - Add this to your main README.md

## 🛡️ Discord AutoMod Integration

EvoCore now includes full Discord AutoMod support, allowing server administrators to leverage Discord's native content moderation system. The bot is designed to earn the **AutoMod Badge**, which appears on verified bots with 100+ AutoMod rules across all servers.

### Features

- **Quick Setup** - Deploy all recommended rules with a single command
- **9 Pre-configured Rules** - Spam, profanity, scams, mentions, and more
- **Detailed Logging** - Track every AutoMod action in your mod logs
- **Progress Tracking** - Monitor your progress toward the AutoMod badge
- **Database Integration** - Store statistics and analytics
- **Custom Rules** - Create keyword filters, regex patterns, and more

### Quick Start

#### For Server Admins

Set up AutoMod in your server with one command:

```
/automod setup-all log-channel:#mod-logs
```

This creates:
- 🛡️ Spam Protection
- 🔞 Profanity Filter
- ⚠️ Sexual Content Filter
- 🚫 Slur Filter
- 📢 Mention Spam Protection
- 🔗 Suspicious Link Blocker
- 💰 Scam Prevention
- 🎮 Toxic Language Filter
- 📱 Phone Number Protection

#### For Bot Owners

Check your progress toward the AutoMod badge:

```
/automod-badge
```

#### Quick Deploy Script

Rapidly deploy rules across all servers:

```bash
node automod-quick-deploy.js
```

### AutoMod Commands

| Command | Description | Permission |
|---------|-------------|------------|
| `/automod setup-all` | Create all recommended rules | Manage Guild |
| `/automod spam` | Create spam detection rule | Manage Guild |
| `/automod keyword` | Create custom keyword filter | Manage Guild |
| `/automod preset` | Create preset filter (profanity/slurs/sexual) | Manage Guild |
| `/automod mention-spam` | Create mention spam rule | Manage Guild |
| `/automod list` | View all AutoMod rules | Manage Guild |
| `/automod toggle` | Enable/disable a rule | Manage Guild |
| `/automod delete` | Delete a rule | Manage Guild |
| `/automod-badge` | Check badge progress | Administrator |

### Rule Types

EvoCore supports all Discord AutoMod rule types:

1. **Spam Detection** - AI-powered spam filtering
2. **Keyword Filters** - Block specific words/phrases
3. **Preset Filters** - Pre-configured lists (profanity, slurs, sexual content)
4. **Mention Spam** - Prevent mass mention attacks
5. **Regex Patterns** - Advanced pattern matching

### Actions

Each rule can perform multiple actions:

- **Block Message** - Prevent the message from being sent
- **Send Alert** - Log to your moderation channel
- **Timeout User** - Temporarily mute the offender (10s to 28 days)

### Database Tables

AutoMod data is stored in:

- `automod_stats` - Rule creation and trigger counts
- `automod_actions` - Detailed action history
- `guild_settings.automod_log_channel_id` - Log channel configuration

### Events

EvoCore listens for these AutoMod events:

- `autoModerationActionExecution` - When a rule is triggered
- `autoModerationRuleCreate` - When a rule is created
- `autoModerationRuleUpdate` - When a rule is modified
- `autoModerationRuleDelete` - When a rule is deleted

### Analytics

Query AutoMod statistics:

```javascript
const { getAutoModStats, getAutoModInsights } = require('./database/database');

// Get rule statistics
const stats = await getAutoModStats(guildId);

// Get insights for last 30 days
const insights = await getAutoModInsights(guildId, 30);
```

### Earning the AutoMod Badge

To earn the AutoMod badge for your bot:

1. Create AutoMod rules in at least 12 servers (108 rules)
2. Use `/automod-badge` to track progress
3. Wait 12-24 hours after reaching 100 rules
4. Badge appears on your bot's Discord profile

**Quick method:**
```bash
# Set AUTO_DEPLOY_RULES = true in automod-quick-deploy.js
node automod-quick-deploy.js
```

### Configuration

Required intents in your bot configuration:

```javascript
const client = new Client({
    intents: [
        GatewayIntentBits.Guilds,
        GatewayIntentBits.GuildModeration, // Required for AutoMod
        GatewayIntentBits.MessageContent,  // Optional, for viewing matched content
    ]
});
```

### Best Practices

1. **Start Conservative** - Begin with alerts only, then add blocking
2. **Regular Review** - Check which rules are triggered most
3. **Exempt Channels** - Exclude channels like #memes from strict rules
4. **Custom Messages** - Provide helpful feedback when blocking content
5. **Log Everything** - Keep detailed logs for appeals and analysis

### Limitations

- Maximum 9 rules per server (Discord limitation)
- Rules apply server-wide (use exempt channels for exceptions)
- Admins and Manage Server permission holders are always exempt
- Regex patterns have character limits

### Troubleshooting

**Rules not working?**
- Verify rule is enabled with `/automod list`
- Check you have `MANAGE_GUILD` permission
- Ensure you haven't hit the 9 rule limit

**Badge not appearing?**
- Confirm 100+ rules with `/automod-badge`
- Wait 24-48 hours after reaching threshold
- Rules must be created by your bot

**Events not firing?**
- Enable `GuildModeration` intent
- Check event handlers are registered
- Review error logs

### Documentation

For detailed setup instructions, see [AUTOMOD_GUIDE.md](./AUTOMOD_GUIDE.md)

### Dependencies

AutoMod requires:
- discord.js v14.0.0+
- MySQL 8.0+
- Node.js 18.0.0+

No additional packages needed - uses Discord.js built-in AutoMod support.
