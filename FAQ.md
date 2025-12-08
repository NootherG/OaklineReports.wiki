# FAQ

Frequently asked questions about OaklineReports.

## General Questions

### What versions of Minecraft does this support?

OaklineReports supports Minecraft 1.8 through 1.21+. It has been tested on:
- 1.8.8
- 1.12.2
- 1.16.5
- 1.19.4
- 1.21.10

### Do I need MySQL?

No, MySQL is optional. The plugin can use local YAML file storage. However, MySQL is recommended for production servers as it's more reliable and performant.

### Can I use this on a single server?

Yes! The plugin works perfectly on a single server. BungeeCord integration is optional and only needed for multi-server networks.

### Is this plugin free?

Check the [SpigotMC resource page](https://www.spigotmc.org/resources/oaklinereports-advanced-gui-based-reporting-system-1-8-1-21-x.130579/) for current pricing information.

## Installation Questions

### How do I install the plugin?

1. Download the JAR file
2. Place it in your `plugins` folder
3. Start your server
4. Configure in `plugins/OaklineReports/config.yml`

See [Installation](Installation) for detailed instructions.

### Do I need to install anything else?

No, the plugin is standalone. However, if you want cross-server notifications on a BungeeCord network, you'll need the separate BungeeCord plugin.

### Can I use this with other report plugins?

It's not recommended to use multiple report plugins at the same time as they may conflict.

## Configuration Questions

### How do I add custom report reasons?

1. Add the reason to `config.yml` in the `reasons` section
2. Add it to `guis/report_gui.yml` in the `reason_slots` section
3. Reload: `/oaklinereports reload`

See [Configuration](Configuration) for details.

### Can I customize the GUI colors?

Yes! All GUI files in the `guis/` folder can be customized. You can change materials, colors, display names, and lore.

### How do I change messages?

Edit `lang/en.yml` to customize all messages. You can also create new language files.

### Can I disable the cooldown?

Yes, set `cooldown.enabled: false` in `config.yml`.

## Permission Questions

### What permissions do players need?

Players only need `report.use` (which is granted by default to all players).

### What permissions do staff need?

Staff need:
- `report.view` - To view reports
- `report.manage` - To manage reports
- `report.ban` - To ban players (optional)
- `report.mute` - To mute players (optional)
- `report.warn` - To warn players (optional)

See [Permissions](Permissions) for complete details.

### Can I give moderators limited permissions?

Yes! You can give moderators `report.view` and `report.manage` but not `report.ban`, so they can view and resolve reports but not ban players.

## Database Questions

### What's the difference between MySQL and local storage?

**MySQL:**
- Better for production
- Faster for large datasets
- Supports multiple servers
- Automatic backups possible

**Local Storage:**
- Simpler setup
- No database required
- Good for development
- Files stored in plugin folder

### Can I switch between MySQL and local storage?

Yes, just change `database.type` in `config.yml` and restart. However, data won't automatically transfer - you'll need to export/import manually.

### What happens if MySQL connection fails?

The plugin automatically falls back to local storage and updates the config file.

## BungeeCord Questions

### Do I need the BungeeCord plugin?

Only if you want cross-server notifications on a BungeeCord network. For single servers, you don't need it.

### How do I set up BungeeCord notifications?

1. Install `OaklineReports-Bungee` on your BungeeCord proxy
2. Enable BungeeCord in each Spigot server's config
3. Set unique server names for each server
4. Configure forwarding rules in BungeeCord plugin

See [BungeeCord Setup](BungeeCord-Setup) for complete instructions.

### Can I exclude certain servers from notifications?

Yes! In the BungeeCord plugin config, add servers to the `excluded_servers` list.

## Feature Questions

### Can players see their report history?

Yes, players can view their own report history through the GUI.

### Can staff see all reports?

Yes, staff with `report.view` permission can see all reports (pending, claimed, and resolved).

### How do report reminders work?

Staff with `report.view` permission receive automatic reminders about unresolved reports at the configured interval (default: 5 minutes).

### Can reports be anonymous?

Yes, if enabled in config. Players can choose to submit reports anonymously, and staff will see "Anonymous" instead of the reporter's name.

### What happens when a report is claimed?

When staff claim a report, it's marked as claimed and other staff can see who claimed it. This prevents duplicate handling.

### Can I customize ban/mute durations?

Yes! Edit the `actions.ban.times` and `actions.mute.times` sections in `config.yml` to add or modify durations.

## Troubleshooting Questions

### Reports aren't saving

- Check database connection (if using MySQL)
- Check file permissions (if using local storage)
- Check server logs for errors
- Verify plugin is enabled

### GUI won't open

- Check permissions
- Verify command syntax
- Check server logs
- Try reloading: `/oaklinereports reload`

### Notifications not working

- Check `notifications.staff.enabled: true`
- Verify permissions (`report.view`)
- Check BungeeCord setup if using cross-server

### Config file missing comments

- Delete config and let plugin regenerate
- Ensure you're using the latest version
- Plugin automatically fixes this on startup

## Performance Questions

### Will this lag my server?

No, the plugin is optimized for performance:
- All database operations are asynchronous
- Efficient caching
- Minimal server impact

### How many reports can it handle?

The plugin can handle thousands of reports efficiently, especially with MySQL. Performance depends on your server resources and database setup.

## Support Questions

### Where can I get help?

- Check [Troubleshooting](Troubleshooting) guide
- Check [SpigotMC resource page](https://www.spigotmc.org/resources/oaklinereports)
- [Ask a question on GitHub](https://github.com/NootherG/OaklineReports/issues/new?template=question.md)
- Check server logs for errors
- Review [Configuration](Configuration) guide

### How do I report a bug?

1. Check existing [GitHub Issues](https://github.com/NootherG/OaklineReports/issues) to see if it's already reported
2. [Create a new bug report](https://github.com/NootherG/OaklineReports/issues/new?template=bug_report.md) using the bug report template
3. Provide all the information requested in the template (server version, plugin version, error messages, etc.)

### Can I request a feature?

Yes! Feature requests are welcome:

1. Check existing [GitHub Issues](https://github.com/NootherG/OaklineReports/issues) to see if it's already been requested
2. [Create a new feature request](https://github.com/NootherG/OaklineReports/issues/new?template=feature-request.md) using the feature request template
3. Describe the feature, use case, and benefits clearly

## Still Have Questions?

If your question isn't answered here:

1. Check the relevant documentation page
2. Review [Troubleshooting](Troubleshooting) guide
3. Check server logs
4. [Ask a question on GitHub](https://github.com/NootherG/OaklineReports/issues/new?template=question.md)
5. Visit the [SpigotMC resource page](https://www.spigotmc.org/resources/oaklinereports-advanced-gui-based-reporting-system-1-8-1-21-x.130579/)