# 🚀 EvoCore AutoMod Quick Reference

## 📋 Quick Start (3 Steps)

### 1️⃣ Install Files
```bash
# Copy files to correct locations (see INSTALLATION_CHECKLIST.md)
cp automod.js commands/admin/
cp automod-badge.js commands/admin/
cp autoModerationActionExecution.js events/
```

### 2️⃣ Update Database
```bash
mysql -u user -p evocore_bot < automod_migration.sql
```

### 3️⃣ Deploy Commands
```bash
node deploy-commands.js
```

## 🎯 Essential Commands

| What You Want | Command |
|---------------|---------|
| **Setup everything** | `/automod setup-all log-channel:#mod-logs` |
| **Check progress** | `/automod-badge` |
| **List rules** | `/automod list` |
| **Delete rule** | `/automod delete rule-id:123456789` |
| **Toggle rule** | `/automod toggle rule-id:123456789 enabled:true` |

## 🏆 Earn Badge Fast

```bash
# 1. Configure script
nano automod-quick-deploy.js
# Set AUTO_DEPLOY_RULES = true

# 2. Run deployment
node automod-quick-deploy.js

# 3. Verify
# Use /automod-badge in Discord

# 4. Wait 12-24 hours
# Badge appears automatically
```

## 📊 Rule Templates (setup-all creates these)

```
1. 🛡️ Spam Protection
2. 🔞 Profanity Filter
3. ⚠️ Sexual Content Filter
4. 🚫 Slur Filter
5. 📢 Mention Spam Protection
6. 🔗 Suspicious Link Blocker
7. 💰 Scam Prevention
8. 🎮 Toxic Language Filter
9. 📱 Phone Number Protection
```

## 🔧 Individual Rule Creation

### Spam Filter
```
/automod spam log-channel:#mod-logs
```

### Keyword Filter
```
/automod keyword name:"Bad Words" keywords:"word1,word2,word3" log-channel:#mod-logs
```

### Preset Filter
```
/automod preset type:profanity log-channel:#mod-logs
/automod preset type:sexual_content log-channel:#mod-logs
/automod preset type:slurs log-channel:#mod-logs
```

### Mention Spam
```
/automod mention-spam max-mentions:5 log-channel:#mod-logs
```

## 🗄️ Database Queries

### Check total rules
```javascript
const { getTotalAutoModRules } = require('./database/database');
const total = await getTotalAutoModRules();
console.log(`Total rules: ${total}/100`);
```

### Get server stats
```javascript
const { getAutoModStats } = require('./database/database');
const stats = await getAutoModStats('GUILD_ID');
```

### Get insights
```javascript
const { getAutoModInsights } = require('./database/database');
const insights = await getAutoModInsights('GUILD_ID', 30); // Last 30 days
```

## 📁 File Locations

```
commands/admin/automod.js                 → Main command
commands/admin/automod-badge.js           → Badge tracker
events/autoModerationActionExecution.js   → Action logger
events/autoModerationRuleCreate.js        → Rule creation logger
events/autoModerationRuleUpdate.js        → Rule update logger
events/autoModerationRuleDelete.js        → Rule deletion logger
database/database.js                       → Add functions here
automod-quick-deploy.js                   → Bulk deployment
```

## ⚙️ Required Intents

```javascript
const client = new Client({
    intents: [
        GatewayIntentBits.Guilds,
        GatewayIntentBits.GuildModeration,  // REQUIRED
        GatewayIntentBits.MessageContent,   // OPTIONAL
    ]
});
```

## 🎛️ Action Types

| Type | Effect | Example Use |
|------|--------|-------------|
| **Block Message** | Prevents message from being sent | Profanity, spam |
| **Send Alert** | Logs to channel | All violations |
| **Timeout** | Mutes user temporarily | Serious violations |

## 🚨 Troubleshooting

| Problem | Solution |
|---------|----------|
| "Missing Permissions" | Add `MANAGE_GUILD` permission |
| Rules not working | Check if rule is enabled with `/automod list` |
| Badge not appearing | Wait 24-48 hours after reaching 100 rules |
| Events not firing | Enable `GuildModeration` intent |
| Can't create more rules | Max 9 per server (Discord limit) |

## 📈 Badge Progress Math

```
Rules Needed: 100
Max Rules Per Server: 9
Servers Needed: 12 (108 total rules)

Current: [Use /automod-badge to check]
```

## 🎯 Best Practices

✅ **DO:**
- Start with `setup-all` for comprehensive coverage
- Use alert actions for all rules (logging)
- Review statistics weekly
- Exempt channels like #memes
- Test rules in private channel first

❌ **DON'T:**
- Create duplicate rules (check with `/automod list`)
- Forget to set log channel (you'll miss alerts)
- Timeout for minor violations
- Block without alerts (you won't know what's happening)

## 📊 Statistics Tracking

Rules automatically track:
- Total triggers
- Last triggered time
- Action types used
- Per-user violations
- Per-rule performance

Access via:
```javascript
const stats = await getAutoModStats(guildId);
const insights = await getAutoModInsights(guildId, 30);
```

## 🔄 Common Workflows

### Setup New Server
```
1. /automod setup-all log-channel:#mod-logs
2. Test by posting blocked content
3. Check logs to verify
4. Adjust rules as needed
```

### Check Badge Progress
```
1. /automod-badge
2. Note current count
3. Deploy to more servers if needed
4. Wait 24 hours after reaching 100
```

### Review Performance
```
1. /automod list
2. Check database stats
3. Identify most-triggered rules
4. Adjust thresholds
5. Add/remove rules as needed
```

## 🆘 Support Resources

| Resource | Location |
|----------|----------|
| **Detailed Guide** | `AUTOMOD_GUIDE.md` |
| **Installation Steps** | `INSTALLATION_CHECKLIST.md` |
| **System Design** | `ARCHITECTURE.md` |
| **Discord Docs** | https://discord.com/developers/docs/resources/auto-moderation |
| **Discord.js Docs** | https://discord.js.org/docs/packages/discord.js/main/AutoModerationRule:Class |

## 💡 Pro Tips

1. **Bulk Deploy:** Use `automod-quick-deploy.js` for rapid deployment
2. **Test First:** Try rules in test server before production
3. **Monitor Stats:** Check which rules trigger most often
4. **Adjust Timeouts:** Start low (60s), increase if needed
5. **Exempt Roles:** Exempt trusted roles to reduce false positives
6. **Regular Review:** Monthly review of AutoMod effectiveness
7. **User Feedback:** Listen to complaints about false positives

## 📝 Quick Checklist

- [ ] Files copied to correct locations
- [ ] Database migration run
- [ ] Commands deployed
- [ ] Intents enabled
- [ ] Rules created in servers
- [ ] Badge progress checked
- [ ] Events logging correctly
- [ ] Documentation read

## 🎉 Success Indicators

✅ `/automod` command works in Discord
✅ Rules create without errors
✅ Events log to channels
✅ Database records actions
✅ Badge progress shows 100+
✅ Badge appears on profile (after wait)

---

**Need more detail?** See the full guides:
- Setup: `INSTALLATION_CHECKLIST.md`
- Usage: `AUTOMOD_GUIDE.md`
- Tech: `ARCHITECTURE.md`

**Questions?** Open a GitHub issue with details!
