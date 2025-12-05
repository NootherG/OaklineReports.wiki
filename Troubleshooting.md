# Troubleshooting

Common issues and solutions for OaklineReports.

## Table of Contents

- [Installation Issues](#installation-issues)
- [Configuration Issues](#configuration-issues)
- [Database Issues](#database-issues)
- [GUI Issues](#gui-issues)
- [Permission Issues](#permission-issues)
- [BungeeCord Issues](#bungeecord-issues)
- [Performance Issues](#performance-issues)
- [Getting Help](#getting-help)

## Installation Issues

### Plugin Won't Load

**Symptoms:**
- Plugin doesn't appear in `/plugins` list
- Error in console on startup

**Solutions:**
1. Check server version compatibility (1.8 - 1.21+)
2. Verify Java version (Java 8+ required)
3. Check JAR file is not corrupted (re-download)
4. Ensure you're using Spigot/Paper (not CraftBukkit)
5. Check server logs for specific error messages

### Config Files Not Generating

**Symptoms:**
- No config files in `plugins/OaklineReports/`

**Solutions:**
1. Check folder permissions (server needs write access)
2. Verify plugin loaded successfully
3. Check server logs for errors
4. Manually create the folder if needed

## Configuration Issues

### Config File Has Errors

**Symptoms:**
- Plugin fails to load
- Error messages about YAML syntax

**Solutions:**
1. Check YAML syntax (indentation, colons, quotes)
2. Use a YAML validator online
3. Check for special characters that need escaping
4. Verify all lists use proper `-` format
5. Delete config and let plugin regenerate it

### Config Comments Missing (1.8.8)

**Symptoms:**
- Config file missing comments/annotations
- Only first few comments appear

**Solutions:**
1. Delete `config.yml` and let plugin regenerate
2. Plugin automatically detects and fixes this issue
3. Ensure you're using the latest version
4. Comments are preserved on plugin startup

### GUI Items Not Showing

**Symptoms:**
- Empty slots in GUI
- Items appear as "Air"

**Solutions:**
1. Check material names are correct (case-sensitive)
2. Verify slot numbers are valid (0-53)
3. Check reason keys match between `config.yml` and `guis/report_gui.yml`
4. Reload config: `/oaklinereports reload`
5. Check server logs for material errors

## Database Issues

### MySQL Connection Fails

**Symptoms:**
- Error: "Failed to connect to MySQL database"
- Plugin falls back to local storage

**Solutions:**
1. Verify MySQL server is running
2. Check database credentials in `config.yml`
3. Ensure database exists (create it if needed)
4. Check MySQL user has proper permissions
5. Verify host/port are correct
6. Check firewall allows connection
7. Test connection with MySQL client

**Auto-fallback:**
- Plugin automatically uses local storage if MySQL fails
- Config is updated to reflect the change
- Check logs for fallback message

### Local Storage Not Working

**Symptoms:**
- Reports not saving
- Error messages about file access

**Solutions:**
1. Check folder permissions (server needs write access)
2. Verify `plugins/OaklineReports/` folder exists
3. Check disk space
4. Check server logs for specific errors
5. Ensure files aren't locked by another process

### Database Connection Lost

**Symptoms:**
- Plugin works initially, then stops saving reports
- Error: "Database connection lost"

**Solutions:**
1. Plugin automatically attempts reconnection
2. Check MySQL server is still running
3. Verify network connectivity
4. Check MySQL connection timeout settings
5. Restart server if reconnection fails

## GUI Issues

### GUI Won't Open

**Symptoms:**
- Command doesn't open GUI
- No error message

**Solutions:**
1. Check permissions:
   - Players: `report.use`
   - Staff: `report.view`
2. Verify command syntax: `/report <player>` or `/reports`
3. Check if player is online (for `/report <player>`)
4. Check server logs for errors
5. Try reloading: `/oaklinereports reload`

### GUI Items Are Wrong Colors

**Symptoms:**
- Stained glass panes appear white
- Items show as paper instead of intended material

**Solutions:**
1. This is a known issue on some versions with `api-version: 1.8`
2. Plugin handles this automatically
3. Ensure you're using the latest version
4. Check material names are correct for your version
5. Reload config: `/oaklinereports reload`

### Can't Click Items in GUI

**Symptoms:**
- Items don't respond to clicks
- GUI closes immediately

**Solutions:**
1. Check you're clicking the correct items
2. Verify permissions for the action
3. Check server logs for errors
4. Try reloading: `/oaklinereports reload`
5. Ensure you're not in another GUI

### Can't Move Items in Inventory

**Symptoms:**
- Can't move items in your own inventory
- Items stuck in inventory

**Solutions:**
1. This was a bug in earlier versions - ensure you have the latest
2. Close all GUIs
3. Reload plugin: `/oaklinereports reload`
4. Restart server if issue persists

## Permission Issues

### Can't Use Commands

**Symptoms:**
- "You don't have permission" message
- Command doesn't work

**Solutions:**
1. Check permission node:
   - Players: `report.use`
   - Staff: `report.view`, `report.manage`
2. Verify permission plugin is working
3. Check permission setup:
   ```
   /lp user <player> permission set report.use true
   ```
4. Reload permissions plugin
5. Check if permission is negated somewhere

### Staff Can't See Reports

**Symptoms:**
- `/reports` command doesn't work
- "No permission" message

**Solutions:**
1. Verify `report.view` permission
2. Check permission plugin configuration
3. Ensure player has staff rank/group
4. Test with OP to verify plugin works
5. Check permission inheritance

## BungeeCord Issues

### Cross-Server Notifications Not Working

**Symptoms:**
- Notifications only on one server
- No messages on other servers

**Solutions:**
1. Verify BungeeCord plugin is installed on proxy
2. Check `bungeecord.enabled: true` in Spigot config
3. Verify server names are unique and correct
4. Check BungeeCord plugin config
5. Restart BungeeCord proxy
6. Check BungeeCord plugin logs
7. Verify channel is registered: `oakline:reports`

### Messages Not Forwarding

**Symptoms:**
- BungeeCord receives messages but doesn't forward

**Solutions:**
1. Check BungeeCord plugin config:
   - `forward_to_all: true` or correct `target_servers`
   - No servers in `excluded_servers`
2. Verify server names match BungeeCord config
3. Check BungeeCord plugin logs
4. Ensure servers are connected to proxy
5. Test with `debug: true` in BungeeCord config

### Duplicate Notifications

**Symptoms:**
- Receiving notifications twice
- Same message appears multiple times

**Solutions:**
1. This was fixed in version 1.0.0
2. Ensure you have the latest version
3. Check action bar and chat settings (disable one if needed)
4. Verify BungeeCord isn't sending duplicates

## Performance Issues

### Server Lag When Reporting

**Symptoms:**
- Server freezes when submitting report
- TPS drops

**Solutions:**
1. Plugin uses async operations - this shouldn't happen
2. Check database connection (MySQL might be slow)
3. Verify MySQL server performance
4. Check for other plugins causing lag
5. Use local storage if MySQL is slow
6. Check server resources (CPU, RAM)

### Reports Loading Slowly

**Symptoms:**
- GUI takes time to open
- Reports list loads slowly

**Solutions:**
1. Check database performance
2. Optimize MySQL queries (add indexes if needed)
3. Reduce number of reports per page
4. Use MySQL instead of local storage for large datasets
5. Check server resources

## Getting Help

### Before Asking for Help

1. **Check server logs** - Most errors are logged
2. **Verify version** - Ensure you have the latest version
3. **Test permissions** - Try with OP to rule out permission issues
4. **Check config** - Verify configuration is correct
5. **Search existing issues** - Your issue might already be solved

### Information to Provide

When asking for help, include:

1. **Server version** (e.g., 1.19.4)
2. **Plugin version** (e.g., 1.0.0)
3. **Server software** (Spigot, Paper, etc.)
4. **Error messages** from server logs
5. **What you were doing** when the issue occurred
6. **What you expected** to happen
7. **What actually happened**
8. **Configuration** (relevant parts, not full config)
9. **Other plugins** that might be related

### Server Logs

Enable debug logging if needed:
- Check `config.yml` for debug options
- Enable BungeeCord debug: `logging.debug: true` in BungeeCord config
- Check `latest.log` in server logs folder

### Common Error Messages

**"Material cannot be null"**
- Check material names in config
- Verify materials exist in your Minecraft version

**"Database connection lost"**
- Check MySQL server
- Verify credentials
- Check network connectivity

**"No permission"**
- Check permission nodes
- Verify permission plugin is working
- Test with OP

**"Config file corrupted"**
- Delete config and regenerate
- Check YAML syntax
- Verify file encoding (UTF-8)

## Still Need Help?

If you've tried everything above and still have issues:

1. Check the [SpigotMC resource page](https://www.spigotmc.org/resources/oaklinereports) for updates
2. Review the [Configuration Guide](Configuration)
3. Check server logs for detailed error messages
4. [Report a bug on GitHub](https://github.com/yourusername/OaklineReports/issues/new?template=bug_report.md) with the information listed above
5. [Ask a question on GitHub](https://github.com/yourusername/OaklineReports/issues/new?template=question.md) if you need help

## Remember

Most issues can be resolved by:
- Updating to the latest version
- Checking server logs
- Verifying configuration
- Testing with default settings