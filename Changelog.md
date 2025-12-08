# Changelog

All notable changes to OaklineReports will be documented in this file.

## [1.0.1] - 2024-12-XX

### Added
- **bStats Metrics Integration**: Added bStats metrics collection for both Spigot and BungeeCord plugins
  - Plugin ID 28221 for Spigot plugin
  - Plugin ID 28222 for BungeeCord plugin
  - Custom charts for database type, BungeeCord status, reminder status, forwarding mode, and debug logging
  - Metrics are automatically collected and sent to bStats.org
- **LuckPerms Integration**: Full integration with LuckPerms for displaying player rank colors/prefixes
  - Player names in all report messages and GUIs now show their LuckPerms prefix/color
  - Works in staff notifications (chat and action bar), all GUI lore, and action messages
  - Automatic prefix/color retrieval with 5-minute caching for performance
  - Graceful fallback if LuckPerms is not installed
  - Configurable via `luckperms.enabled` in config.yml
  - Uses reflection for compatibility (no compile-time dependency required)
  - Supports both online and offline players

### Technical
- bStats dependency properly relocated to prevent conflicts
- LuckPerms integration uses reflection to avoid compile-time dependencies
- All player name displays updated to use LuckPerms formatting when available

## [1.0.0] - 2024-12-03

### Added
- Initial release of OaklineReports
- GUI-based reporting system for players
- Comprehensive staff report management interface
- Multiple report reasons (Cheating, Griefing, Harassment, Offensive Language, Exploiting, Inappropriate Structures, Other)
- Report claiming system to prevent duplicate handling
- Quick actions: Ban, Mute, Warn, Resolve
- Report history viewing for staff and players
- Staff notifications via chat and action bar
- BungeeCord cross-server notification support
- Automatic reminders for unresolved reports
- Configurable cooldown system
- Anonymous reporting option
- MySQL database support with automatic table creation
- Local YAML storage fallback
- Asynchronous database operations
- Automatic database reconnection
- Fully customizable GUI layouts
- Customizable messages and language support
- Granular permission system
- Multi-version support (Minecraft 1.8 - 1.21+)
- Material compatibility layer for cross-version support
- Comment preservation in config files (works on 1.8.8)
- Report cooldown system with per-player/reason tracking
- Shift-click to view executed commands in report history
- Configurable ban, mute, and warn durations
- Auto-resolve reports on action option
- Report description support
- Paginated report lists
- Server name identification for BungeeCord networks

### Technical
- Built with Java 8+ compatibility
- Supports Spigot, Paper, and all Spigot-based servers
- Tested on Minecraft versions: 1.8.8, 1.12.2, 1.16.5, 1.19.4, 1.21.10
- Paper Commodore remapping support for legacy versions
- Cross-version inventory title handling
- Cross-version action bar support
- Robust error handling and logging
- Professional debugging and info logging

### Fixed
- Material compatibility issues across versions
- Stained glass pane color display on legacy versions
- Inventory click event handling to prevent interference with player inventories
- Config file comment preservation on 1.8.8
- BungeeCord message forwarding for server connections
- Report cooldown calculation for local storage
- Duplicate notification messages
- Lore formatting in report history GUI

---

## Version History

### [1.0.1] - bStats & LuckPerms Integration
- Added bStats metrics collection
- Added LuckPerms integration for colored player names

### [1.0.0] - Initial Release
- Complete reporting system
- Full multi-version support
- BungeeCord integration
- Comprehensive customization options

---

## Upcoming Features (Planned)

- [ ] Web dashboard for report management
- [ ] Discord integration for notifications
- [ ] Advanced report filtering and search
- [ ] Report statistics and analytics
- [ ] Export reports to CSV/JSON
- [ ] Custom report statuses
- [ ] Report templates
- [ ] Staff performance metrics

---

## Notes

- This plugin is actively maintained
- Bug reports and feature requests are welcome
- Check the SpigotMC resource page for the latest updates