# Installation

Complete installation guide for OaklineReports.

## Requirements

### Required
- **Minecraft Server**: Spigot, Paper, or any Spigot-based server
- **Minecraft Version**: 1.8 - 1.21+ (tested on 1.8.8, 1.12.2, 1.16.5, 1.19.4, 1.21.10)
- **Java**: Java 8 or higher

### Optional
- **MySQL**: For production use (local YAML storage available as fallback)
- **BungeeCord**: For cross-server notifications (requires separate BungeeCord plugin)

## Basic Installation

### Step 1: Download

Download `OaklineReports-1.0.0.jar` from the [SpigotMC resource page](https://www.spigotmc.org/resources/oaklinereports).

### Step 2: Install Plugin

1. Stop your server
2. Place `OaklineReports-1.0.0.jar` in your server's `plugins` folder
3. Start your server

### Step 3: Initial Setup

1. The plugin will automatically generate configuration files in `plugins/OaklineReports/`
2. Configuration files will be created:
   - `config.yml` - Main configuration
   - `guis/` - GUI configuration files
   - `lang/en.yml` - Language file

### Step 4: Configure

1. Edit `plugins/OaklineReports/config.yml` to configure:
   - Database settings (MySQL or local)
   - Report reasons
   - Cooldown settings
   - Notification settings
   - Reminder settings

2. See [Configuration](Configuration) for detailed configuration options

### Step 5: Reload

Reload the plugin configuration:
```
/oaklinereports reload
```

Or restart your server.

## BungeeCord Setup (Optional)

If you want cross-server notifications on a BungeeCord network:

### Step 1: Install BungeeCord Plugin

1. Download `OaklineReports-Bungee-1.0.0.jar`
2. Place it in your BungeeCord proxy's `plugins` folder
3. Start or restart your BungeeCord proxy

### Step 2: Configure Spigot Servers

On each Spigot server, edit `plugins/OaklineReports/config.yml`:

```yaml
notifications:
  staff:
    bungeecord:
      enabled: true
      server_name: "lobby1"  # Unique name for each server
```

**Important:** Each server must have a unique `server_name`!

### Step 3: Configure BungeeCord Plugin

Edit `plugins/OaklineReports-Bungee/config.yml` on your BungeeCord proxy:

```yaml
forwarding:
  forward_to_all: true
  excluded_servers: []
```

See [BungeeCord Setup](BungeeCord-Setup) for complete BungeeCord configuration.

## Database Setup

### Option 1: MySQL (Recommended for Production)

1. Edit `plugins/OaklineReports/config.yml`:

```yaml
database:
  type: "mysql"
  mysql:
    host: "localhost"
    port: 3306
    database: "oakline_reports"
    username: "root"
    password: "password"
```

2. Create the database (if it doesn't exist):
```sql
CREATE DATABASE oakline_reports;
```

3. Restart your server
4. The plugin will automatically create tables

### Option 2: Local Storage (Development/Small Servers)

1. Edit `plugins/OaklineReports/config.yml`:

```yaml
database:
  type: "local"
```

2. Restart your server
3. Data will be stored in:
   - `plugins/OaklineReports/reports.yml`
   - `plugins/OaklineReports/cooldowns.yml`

**Note:** If MySQL connection fails, the plugin automatically falls back to local storage.

## Verification

After installation, verify everything works:

1. **Test Player Command:**
   - Join as a player
   - Type `/report <player>`
   - GUI should open

2. **Test Staff Command:**
   - Join as staff (with `report.view` permission)
   - Type `/reports`
   - Reports GUI should open

3. **Check Logs:**
   - Check server console for any errors
   - Should see: "Oakline Reports v1.0.0 enabled successfully!"

## Post-Installation

### Recommended Steps

1. **Configure Report Reasons:**
   - Edit `config.yml` to customize report reasons
   - See [Configuration](Configuration) for details

2. **Set Up Permissions:**
   - Configure permissions for players and staff
   - See [Permissions](Permissions) for details

3. **Customize Messages:**
   - Edit `lang/en.yml` to customize messages
   - Add color codes and placeholders

4. **Customize GUIs:**
   - Edit files in `guis/` folder
   - Customize materials, colors, and layouts

## Troubleshooting Installation

### Plugin Won't Load

- Check server version compatibility (1.8 - 1.21+)
- Verify Java version (Java 8+)
- Check JAR file is not corrupted
- Ensure you're using Spigot/Paper (not CraftBukkit)
- Check server logs for specific errors

### Config Files Not Generating

- Check folder permissions (server needs write access)
- Verify plugin loaded successfully
- Check server logs for errors
- Manually create the folder if needed

### Database Connection Fails

- Verify MySQL server is running
- Check database credentials
- Ensure database exists
- Check MySQL user permissions
- Plugin will automatically fall back to local storage

## Next Steps

- [Configuration Guide](Configuration) - Configure all plugin settings
- [Commands Reference](Commands) - Learn all available commands
- [Permissions Setup](Permissions) - Set up permissions
- [BungeeCord Setup](BungeeCord-Setup) - Configure cross-server notifications

## Support

If you encounter issues during installation:

1. Check [Troubleshooting](Troubleshooting) guide
2. Check server logs for error messages
3. Verify all requirements are met
4. [Report a bug on GitHub](https://github.com/yourusername/OaklineReports/issues/new?template=bug_report.md) if the issue persists
5. Check [SpigotMC resource page](https://www.spigotmc.org/resources/oaklinereports) for updates