# Changelog

All notable changes to EvoCore CrypticNet will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2024-10-29

### Added - Merged Release
- 🎉 Initial merged release combining EvoCore and CrypticNet bots
- ✨ **Top.gg Integration**: Automatic hourly server count updates
- 📚 **Comprehensive Documentation**: README, API docs, and setup guides
- 🎮 **World of Warcraft Integration**:
  - Character profile lookups via Blizzard API
  - Mythic+ tracking and leaderboards
  - PvP stats and rankings  
  - WoW Token price checker
  - Character registration system
  - Guild progress tracking
- 🤖 **AI Features** (Google Gemini):
  - `/ask` - Question answering
  - `/chat` - Conversational AI with context
  - `/translate` - Multi-language translation
  - `/imagine` - AI image generation
  - `/edit-image` - AI image editing
- 🛡️ **Moderation Tools**:
  - Ban/unban with temporary bans
  - Kick, mute/unmute
  - Warning system with history
  - Bulk message deletion
  - Channel locking
  - Slowmode control
  - Comprehensive mod logs
- 🎲 **Fun Commands**:
  - Magic 8-ball
  - Coin flip
  - Dice roller (supports multiple formats)
- 📊 **Utility Commands**:
  - Server and user information
  - Avatar fetcher
  - Level/XP system
  - Leaderboards
  - Event management
  - Help system
- 💓 **System Features**:
  - Health monitoring with heartbeat system
  - Automatic error logging and reporting
  - MySQL database integration
  - Auto-moderation capabilities
  - Dynamic status rotation
  - Automated trivia system
  - OAuth integration for Blizzard accounts
  - PM2 process management support
  - Comprehensive logging system

### Removed
- ❌ **Overwatch Commands**: Removed due to deprecated Blizzard API
  - Deleted `commands/blizzard/overwatch.js`
- ❌ **Diablo 4 Commands**: Removed due to limited API support
  - Deleted `commands/blizzard/d4-character.js`

### Changed
- 🔧 **Environment Configuration**: Expanded `.env.example` with all available options
- 📝 **Documentation**: Complete rewrite with detailed guides
- 🎨 **Code Structure**: Cleaned up and organized file structure
- ⚡ **Performance**: Optimized database queries and API calls
- 🔒 **Security**: Improved error handling and input validation

### Fixed
- 🐛 Fixed potential memory leaks in event handlers
- 🐛 Fixed cooldown system edge cases
- 🐛 Fixed database connection timeout issues
- 🐛 Fixed embed color inconsistencies
- 🐛 Fixed command deployment errors
- 🐛 Fixed WoW API token refresh logic
- 🐛 Fixed heartbeat monitoring false positives

### Security
- 🔐 Enhanced OAuth flow security
- 🔐 Improved API token management
- 🔐 Added input sanitization for all user inputs
- 🔐 Secured database queries against injection
- 🔐 Rate limiting on commands to prevent abuse

---

## [Future Releases]

### Planned for 1.1.0
- [ ] Dashboard web interface
- [ ] Custom command creator
- [ ] Advanced analytics
- [ ] Music player integration
- [ ] Ticket system
- [ ] Reaction roles
- [ ] Giveaway system
- [ ] Suggestion system with voting
- [ ] Advanced auto-mod with AI detection
- [ ] Multi-language support

### Planned for 1.2.0
- [ ] Integration with Discord Activities
- [ ] Voice channel management
- [ ] Stream notifications
- [ ] Custom embeds builder
- [ ] Backup and restore system
- [ ] Plugin system for extensions
- [ ] API webhooks
- [ ] Advanced statistics dashboard

### Under Consideration
- Steam integration
- Twitch notifications
- YouTube notifications
- Reddit integration
- Twitter/X integration
- Poll system
- Reminder system
- Custom roles on level-up
- Economy system
- Mini-games

---

## Version History

| Version | Release Date | Major Changes |
|---------|-------------|---------------|
| 1.0.0   | 2024-10-29  | Initial merged release |

---

## Breaking Changes

### From Pre-Merge Versions

If upgrading from separate EvoCore or CrypticNet installations:

1. **Database Schema**: Backup your database before upgrading. New tables and columns have been added.
2. **Environment Variables**: Review `.env.example` - new required variables added.
3. **Command Names**: Some commands may have been renamed for consistency.
4. **Permissions**: Bot now requires additional intents (Message Content, Server Members).

### Migration Guide

**Database Migration:**
```bash
# Backup existing database
mysqldump -u bot_user -p old_database > backup.sql

# Create new database
mysql -u bot_user -p < backup.sql

# Bot will automatically add new tables on first run
```

**Configuration Migration:**
```bash
# Copy old config
cp old-bot/.env new-bot/.env

# Add new required variables (check .env.example)
nano .env
```

**Command Re-deployment:**
```bash
node deploy-commands.js
```

---

## Deprecation Notices

### Removed in 1.0.0
- `commands/blizzard/overwatch.js` - Blizzard deprecated the Overwatch API
- `commands/blizzard/d4-character.js` - Limited D4 API support

### To Be Removed in 2.0.0
- Legacy prefix commands (will be slash-command only)
- Old database migration scripts
- Deprecated configuration options

---

## Contributing

To contribute to this changelog:
1. Follow [Keep a Changelog](https://keepachangelog.com/) format
2. Group changes under: Added, Changed, Deprecated, Removed, Fixed, Security
3. Include issue/PR numbers when applicable
4. Use clear, descriptive language

---

## Release Notes Template

For future releases, use this template:

```markdown
## [X.X.X] - YYYY-MM-DD

### Added
- New features

### Changed
- Changes to existing functionality

### Deprecated
- Features that will be removed

### Removed
- Removed features

### Fixed
- Bug fixes

### Security
- Security improvements
```

---

## Links

- [GitHub Repository](#)
- [Documentation](DOCUMENTATION.md)
- [Setup Guide](SETUP.md)
- [License](LICENSE)

---

**Note**: This changelog is maintained manually. For detailed commit history, see the git log.
