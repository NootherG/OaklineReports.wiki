# BungeeCord Setup

Complete guide for setting up cross-server notifications with OaklineReports on a BungeeCord network.

## Overview

OaklineReports-Bungee enables cross-server report notifications on BungeeCord networks. When a report is submitted on any server, staff members on all configured servers receive notifications.

## Requirements

- **BungeeCord** or **Waterfall** proxy server
- [**OaklineReports**](https://www.spigotmc.org/resources/oaklinereports-advanced-gui-based-reporting-system-1-8-1-21-x.130579/) plugin installed on all Spigot servers
- [**OaklineReports-Bungee**](https://www.spigotmc.org/resources/oaklinereports-advanced-gui-based-reporting-system-1-8-1-21-x.130579/] plugin installed on BungeeCord proxy

## Installation

### Step 1: Install BungeeCord Plugin

1. Download `OaklineReports-Bungee-1.0.0.jar` [HERE](https://www.spigotmc.org/resources/oaklinereports-bungeecord-integration.130578/)
2. Place it in your BungeeCord proxy's `plugins` folder
3. Start or restart your BungeeCord proxy
4. Configuration file will be generated at `plugins/OaklineReports-Bungee/config.yml`

### Step 2: Configure Spigot Servers

On **each** Spigot server, edit `plugins/OaklineReports/config.yml`:

```yaml
notifications:
  staff:
    bungeecord:
      enabled: true
      server_name: "lobby1"  # UNIQUE name for each server
```

**Important:** Each server must have a **unique** `server_name`!

**Server Name Examples:**
- `"lobby1"`, `"lobby2"` for lobby servers
- `"survival"`, `"creative"` for game servers
- `"pvp"`, `"minigames"` for specialized servers

### Step 3: Configure BungeeCord Plugin

Edit `plugins/OaklineReports-Bungee/config.yml` on your BungeeCord proxy:

```yaml
channel: "oakline:reports"

logging:
  debug: false
  log_received: true
  log_forwarded: true

forwarding:
  forward_to_all: true
  target_servers: []
  excluded_servers: []
```

### Step 4: Restart

1. Restart BungeeCord proxy
2. Restart each Spigot server (or reload: `/oaklinereports reload`)

## Configuration

### Channel Settings

```yaml
channel: "oakline:reports"
```

**⚠️ IMPORTANT:** Do NOT change this value unless instructed by plugin developers. It must match the channel in the Spigot plugin.

### Logging Settings

```yaml
logging:
  debug: false           # Enable detailed debug logging
  log_received: true     # Log when messages are received
  log_forwarded: true    # Log when messages are forwarded
```

**Debug Logging:**
- Shows detailed message flow
- Useful for troubleshooting
- Shows which servers receive messages

### Message Forwarding

#### Option 1: Forward to All Servers (Recommended)

Forward to all servers except excluded ones:

```yaml
forwarding:
  forward_to_all: true
  target_servers: []     # Ignored when forward_to_all is true
  excluded_servers: []   # Servers to exclude
```

**Example - Exclude test servers:**
```yaml
forwarding:
  forward_to_all: true
  excluded_servers:
    - "test-server"
    - "backup-server"
```

#### Option 2: Forward to Specific Servers Only

Only forward to listed servers:

```yaml
forwarding:
  forward_to_all: false
  target_servers:
    - "lobby1"
    - "lobby2"
    - "survival"
  excluded_servers: []   # Ignored when forward_to_all is false
```

## How It Works

### Message Flow

1. **Player submits report** on Server A (e.g., "survival")
2. **OaklineReports** on Server A sends notification to BungeeCord
3. **OaklineReports-Bungee** receives the message
4. **OaklineReports-Bungee** forwards to all configured servers
5. **Staff on all servers** receive the notification

### Notification Types

- **NEW_REPORT**: When a new report is submitted
- **REMINDER**: When staff are reminded about unresolved reports

### Server Identification

Each notification includes the source server name:
```
[survival] [REPORTS] New report: PlayerName by ReporterName for Cheating
```

## Verification

### Test Cross-Server Notifications

1. **Setup:**
   - Server A: "survival" (has OaklineReports with BungeeCord enabled)
   - Server B: "lobby" (has OaklineReports with BungeeCord enabled)
   - BungeeCord: Has OaklineReports-Bungee installed

2. **Test:**
   - Join Server A as a player
   - Submit a report: `/report TestPlayer`
   - Join Server B as staff (with `report.view` permission)
   - Should receive notification: `[survival] [REPORTS] New report: ...`

3. **Check Logs:**
   - BungeeCord console should show:
     ```
     [OaklineReports] Received NEW_REPORT message from survival
     [OaklineReports] Forwarded message to server: lobby
     ```

## Troubleshooting

### Messages Not Forwarding

**Check:**
1. Plugin is installed on BungeeCord proxy
2. Plugin is enabled (check BungeeCord console)
3. Channel name matches in both plugins (`oakline:reports`)
4. Spigot servers have BungeeCord enabled
5. Server names are unique
6. Forwarding rules are correct

**Enable Debug Logging:**
```yaml
logging:
  debug: true
```

This will show detailed information about message flow.

### No Messages Received

**Check:**
1. Spigot plugin has `bungeecord.enabled: true`
2. Server name is set correctly
3. Forwarding rules include your server
4. Server is not excluded
5. Check BungeeCord plugin logs

### Messages Not Showing

**Check:**
1. Staff have `report.view` permission
2. Notifications are enabled in Spigot config
3. Check Spigot server logs
4. Verify message format is correct

### Server Name Issues

**Common Problems:**
- Server names not unique → Messages may not route correctly
- Server name doesn't match BungeeCord config → Messages won't forward
- Server name contains spaces → Use underscores or quotes

**Solution:**
- Use simple names: `lobby1`, `survival`, `creative`
- Avoid special characters
- Match BungeeCord server names exactly

## Advanced Configuration

### Complex Network Setup

**Example Network:**
- Lobby servers: `lobby1`, `lobby2`
- Game servers: `survival`, `creative`, `pvp`
- Test servers: `test1`, `test2`

**Configuration:**
```yaml
forwarding:
  forward_to_all: true
  excluded_servers:
    - "test1"
    - "test2"
```

This forwards to all servers except test servers.

### Selective Forwarding

Only forward to lobby servers:

```yaml
forwarding:
  forward_to_all: false
  target_servers:
    - "lobby1"
    - "lobby2"
```

## Best Practices

1. **Unique Server Names:** Each server must have a unique name
2. **Start Simple:** Use `forward_to_all: true` initially
3. **Exclude Test Servers:** Add test servers to excluded list
4. **Monitor Logs:** Check logs if messages aren't forwarding
5. **Test Thoroughly:** Test on all servers after setup
6. **Use Debug Mode:** Enable debug logging when troubleshooting

## Performance

- **Lightweight:** Minimal resource usage
- **Efficient:** Optimized message forwarding
- **No Database:** No database operations
- **No File I/O:** No file operations during runtime

## Related Pages

- [Installation](Installation) - Basic installation guide
- [Configuration](Configuration) - Spigot server configuration
- [Troubleshooting](Troubleshooting) - Fix common issues

## Support

If you encounter issues:

1. Enable debug logging
2. Check BungeeCord console logs
3. Check Spigot server logs
4. Verify all configuration is correct
5. See [Troubleshooting](Troubleshooting) guide