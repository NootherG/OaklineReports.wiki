# Configuration

Complete configuration reference for OaklineReports.

## Table of Contents

- [Main Configuration](#main-configuration)
- [Report Reasons](#report-reasons)
- [Cooldown Settings](#cooldown-settings)
- [Notification Settings](#notification-settings)
- [Reminder Settings](#reminder-settings)
- [LuckPerms Integration](#luckperms-integration)
- [Database Settings](#database-settings)
- [Action Commands](#action-commands)
  - [Execute As Player](#execute-as-player)
- [GUI Configuration](#gui-configuration)
- [Language Configuration](#language-configuration)

## Main Configuration

Location: `plugins/OaklineReports/config.yml`

The main configuration file contains all plugin settings except GUI layouts and language messages.

## Report Reasons

Configure the reasons players can select when reporting.

### Basic Structure

```yaml
reasons:
  CHEATING:
    display_name: "&3Cheating"
    material: "DIAMOND_SWORD"
    lore:
      - ""
      - "&7Report player for using"
      - "&7cheats, hacks, or exploits"
      - ""
      - "&2Click &7to start report"
```

### Adding a New Reason

1. Add the reason to `config.yml`:

```yaml
reasons:
  NEW_REASON:
    display_name: "&3New Reason"
    material: "ITEM_NAME"
    lore:
      - "Description line 1"
      - "Description line 2"
```

2. Add it to `guis/report_gui.yml` in the `reason_slots` section:

```yaml
reason_slots:
  - slot: 10
    reason: "NEW_REASON"
```

**Important Notes:**
- Reason keys (e.g., `CHEATING`, `GRIEFING`) are used internally - don't change them unless you want to break existing reports
- After adding a new reason, you MUST add it to `reason_slots` in `guis/report_gui.yml`
- Reason keys are case-sensitive and must match exactly in both files
- `display_name` and `material` can be changed freely
- `lore` is optional

### Available Materials

Use any valid Minecraft material name. Examples:
- `DIAMOND_SWORD`, `TNT`, `BOOK`, `PAPER`, `REDSTONE`, `BRICK`, `WRITABLE_BOOK`

## Cooldown Settings

Prevents players from reporting the same player multiple times within a cooldown period.

```yaml
cooldown:
  enabled: true              # Enable/disable cooldown system
  duration_seconds: 300      # Cooldown duration (300 = 5 minutes)
```

### How It Works

- Cooldown applies per player/reason combination
- A player can report different players without waiting
- A player can use different reasons without waiting
- Only the same player + same reason combination triggers cooldown

### Example

- Player reports "Steve" for "Cheating" → 5 minute cooldown
- Player can immediately report "Alex" for "Cheating" (different player)
- Player can immediately report "Steve" for "Griefing" (different reason)
- Player must wait 5 minutes to report "Steve" for "Cheating" again

## Notification Settings

Configure how staff members are notified of new reports.

```yaml
notifications:
  staff:
    enabled: true            # Enable/disable staff notifications
    action_bar: true         # Show notifications in action bar
    chat: true               # Show notifications in chat
    bungeecord:
      enabled: false         # Enable cross-server notifications
      server_name: ""        # Server name (leave empty to auto-detect)
```

### Notification Types

- **Action Bar**: Appears above the hotbar (modern, non-intrusive)
- **Chat**: Traditional chat message
- **Both**: Use both methods for maximum visibility

### BungeeCord Notifications

When enabled, notifications are sent to all servers in your BungeeCord network.

**Setup:**
1. Install `OaklineReports-Bungee` on your BungeeCord proxy
2. Set `bungeecord.enabled: true` on each Spigot server
3. Set unique `server_name` for each server (e.g., "lobby1", "survival", "creative")

See [BungeeCord Setup](BungeeCord-Setup) for complete setup instructions.

## Reminder Settings

Automatically remind staff about unresolved reports.

```yaml
reminder:
  enabled: true              # Enable/disable reminder system
  interval: 5                # Interval in minutes between reminders
```

### How It Works

- Checks for unresolved reports at the configured interval
- Sends a message to all online staff with `report.view` permission
- Only sends if there are unresolved reports
- Works with BungeeCord (reminders forwarded to all servers)

### Examples

- `interval: 5` = Reminders every 5 minutes
- `interval: 10` = Reminders every 10 minutes
- `interval: 60` = Reminders every hour

## LuckPerms Integration

Display player rank colors and prefixes from LuckPerms in all report messages and GUIs.

```yaml
luckperms:
  enabled: true                    # Enable/disable LuckPerms integration
  format: "%luckperms_prefix%%player_name%"  # Format string for player names
  default_color: "&7"              # Fallback color if no prefix/color found
```

### How It Works

When enabled, player names in reports automatically display their LuckPerms prefix and color, making it easier for staff to quickly identify player ranks.

**Where It Appears:**
- Staff notification messages (chat and action bar)
- All GUI lore and display names
- Report history displays
- Action messages

### Configuration Options

#### `enabled`
- **Type**: `boolean`
- **Default**: `true`
- **Description**: Enable or disable LuckPerms integration
- When disabled, player names use default formatting

#### `format`
- **Type**: `string`
- **Default**: `"%luckperms_prefix%%player_name%"`
- **Description**: Format string for displaying player names
- **Available Placeholders:**
  - `%luckperms_prefix%` - Player's LuckPerms prefix (includes color codes)
  - `%luckperms_suffix%` - Player's LuckPerms suffix
  - `%player_name%` - The player's name
  - `%color%` - Color from LuckPerms meta (if available)

#### `default_color`
- **Type**: `string`
- **Default**: `"&7"` (gray)
- **Description**: Fallback color code to use if no prefix or color is found
- Uses standard Minecraft color codes (`&7` = gray, `&f` = white, etc.)

### Examples

#### Default Format
```yaml
format: "%luckperms_prefix%%player_name%"
```
**Result**: `[Admin] PlayerName` (with Admin's color)

#### Custom Format with Suffix
```yaml
format: "%luckperms_prefix%%player_name%%luckperms_suffix%"
```
**Result**: `[Admin] PlayerName [VIP]` (with colors)

#### Color Only
```yaml
format: "%color%%player_name%"
```
**Result**: `PlayerName` (colored based on LuckPerms meta color)

### Requirements

- **LuckPerms plugin** must be installed on your server
- No additional setup required - works automatically when LuckPerms is detected
- Works with both online and offline players
- Compatible with all LuckPerms versions

### Behavior

- **If LuckPerms is installed**: Player names show with prefixes/colors
- **If LuckPerms is not installed**: Player names use default formatting (no error)
- **If player has no prefix**: Uses `default_color` or plain name
- **Performance**: Uses 5-minute caching to minimize API calls

### Troubleshooting

**Player names not showing colors:**
- Verify LuckPerms is installed and running
- Check `luckperms.enabled: true` in config
- Ensure players have prefixes configured in LuckPerms
- Try reloading: `/oaklinereports reload`

**Colors not matching:**
- Check your `format` string includes `%luckperms_prefix%` or `%color%`
- Verify prefix colors in LuckPerms configuration
- Check if `default_color` is overriding the prefix color

## Database Settings

Choose between MySQL (production) or Local YAML (development).

### MySQL (Recommended)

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

**Features:**
- Automatic table creation
- Automatic migrations
- Connection pooling
- Automatic reconnection on connection loss
- Best for production servers

### Local Storage

```yaml
database:
  type: "local"
```

**Features:**
- No database setup required
- Data stored in YAML files:
  - `plugins/OaklineReports/reports.yml`
  - `plugins/OaklineReports/cooldowns.yml`
- Automatically used if MySQL connection fails
- Good for development and small servers

**Automatic Fallback:**
If MySQL connection fails, the plugin automatically switches to local storage and updates the config.

## Action Commands

Configure commands executed when staff takes action on reports.

### Execute As Player

Control whether action commands are executed as the staff member or from the console.

```yaml
actions:
  # Execute commands as the staff member instead of console
  # Default: false (executes from console)
  execute_as_player: false
```

#### Configuration Option

**`execute_as_player`**
- **Type**: `boolean`
- **Default**: `false`
- **Description**: If `true`, commands are executed as the staff member taking action. If `false`, commands are executed from the console.

#### How It Works

- **When `false` (default)**: Commands are executed from the console, bypassing permission checks
- **When `true`**: Commands are executed as the staff member, requiring them to have the necessary permissions (e.g., `ban.use`, `mute.use`, `warn.use`)

#### Use Cases

**Execute as console (`false`) - Recommended:**
- Staff don't need individual command permissions
- Consistent behavior across all staff members
- Simpler permission management
- Commands always execute successfully (as long as the server has permissions)

**Execute as player (`true`):**
- Better audit trail (logs show which staff member executed the command)
- Can use per-player permission checks for commands
- Useful if your punishment plugin requires specific player permissions
- May fail if staff member lacks required permissions

#### Example

```yaml
actions:
  execute_as_player: true
  ban:
    command: "ban {player} {time} {reason}"
  mute:
    command: "mute {player} {time} {reason}"
  warn:
    command: "warn {player} {reason}"
```

With `execute_as_player: true`, when a staff member bans a player, the command runs as if that staff member typed `/ban PlayerName 1d Reason` in chat. The staff member must have permission to use the `/ban` command.

### Ban Actions

```yaml
actions:
  ban:
    times:
      "1h":
        label: "1 Hour"
        value: "1h"
        material: "CLOCK"
      "1d":
        label: "1 Day"
        value: "1d"
        material: "CLOCK"
      "perm":
        label: "Permanent"
        value: "perm"
        material: "BARRIER"
```

### Mute Actions

```yaml
actions:
  mute:
    times:
      "1h":
        label: "1 Hour"
        value: "1h"
        material: "CLOCK"
```

### Warn Actions

```yaml
actions:
  warn:
    default_description: "Report: {reason}"
```

### Placeholders

Available placeholders in action commands:
- `{player}` - Reported player name
- `{reason}` - Report reason
- `{time}` - Duration (for ban/mute)
- `{description}` - Custom description

## GUI Configuration

All GUI layouts are in `plugins/OaklineReports/guis/`

### Available GUI Files

- `report_gui.yml` - Player report GUI
- `reports_gui.yml` - Staff reports list
- `claim_report.yml` - Report claiming GUI
- `report_actions.yml` - Action buttons
- `ban_action.yml` - Ban duration selection
- `mute_action.yml` - Mute duration selection
- `warn_action.yml` - Warning configuration
- `report_history.yml` - Report history
- `report_history_selection.yml` - History selection

### Customizing GUIs

Each GUI file allows you to customize:
- **Title**: GUI window title
- **Items**: Materials, display names, lore
- **Slots**: Item positions (0-53 for 54-slot inventory)
- **Colors**: Use color codes (`&3` for dark aqua, `&a` for green, etc.)

### Example

```yaml
title: "&3Report Player"
items:
  background:
    material: "CYAN_STAINED_GLASS_PANE"
    display_name: " "
```

## Language Configuration

Messages are in `plugins/OaklineReports/lang/`

### Default Language

- `en.yml` - English (default)

### Adding a New Language

1. Copy `en.yml` to `es.yml` (or your language code)
2. Translate all messages
3. Set language in `config.yml`:

```yaml
language: "es"
```

### Customizing Messages

All messages support:
- Color codes (`&3`, `&a`, `&c`, etc.)
- Placeholders (`{player}`, `{reason}`, `{count}`, etc.)

### Example

```yaml
report:
  submitted: "{prefix} &aReport submitted successfully!"
  failed: "{prefix} &cFailed to submit report. Please try again."
```

## Configuration Reload

Reload configuration without restarting the server:

```
/oaklinereports reload
```

**What gets reloaded:**
- Main config (`config.yml`)
- All GUI configs (`guis/*.yml`)
- Language files (`lang/*.yml`)

**What doesn't get reloaded:**
- Database connection (requires restart)
- BungeeCord messenger (requires restart)

## Best Practices

1. **Backup configs** before making changes
2. **Test changes** on a development server first
3. **Use YAML validators** to check syntax
4. **Keep reason keys consistent** across config and GUI files
5. **Use MySQL** for production servers
6. **Set unique server names** for BungeeCord networks
7. **Customize messages** to match your server's style
8. **Test permissions** after configuration changes

## Troubleshooting Configuration

### Config File Errors

- Check YAML syntax (indentation, colons, quotes)
- Use a YAML validator
- Check for special characters that need escaping
- Verify all lists use proper `-` format
- Delete config and let plugin regenerate it

### GUI Not Showing Items

- Verify slot numbers are valid (0-53)
- Check material names are correct
- Ensure reason keys match between config and GUI files
- Reload config: `/oaklinereports reload`
- Check server logs for material errors

### Notifications Not Working

- Check `notifications.staff.enabled: true`
- Verify permissions (`report.view`)
- Check BungeeCord setup if using cross-server

### Database Issues

- Verify MySQL credentials
- Check database exists
- Ensure MySQL server is running
- Check firewall/network settings

For more help, see [Troubleshooting](Troubleshooting)