# Commands

Complete command reference for OaklineReports.

## Player Commands

### /report

Report a player for rule-breaking behavior.

**Usage:**
```
/report <player>
/report <player> <reason>
```

**Aliases:** `r`

**Permission:** `report.use` (default: true)

**Description:**
Opens the report GUI for a specific player. You can optionally include a reason to skip directly to that reason in the GUI.

**Examples:**
```
/report Steve
/report Alex Cheating
/r PlayerName
```

**What happens:**
1. GUI opens showing available report reasons
2. Select a reason
3. Optionally add a description
4. Confirm and submit

---

## Staff Commands

### /reports

Open the admin report management GUI.

**Usage:**
```
/reports
/reports [page]
```

**Aliases:** `rgui`

**Permission:** `report.view` (default: op)

**Description:**
Opens the staff reports management GUI. Shows all pending reports in a paginated interface.

**Examples:**
```
/reports
/reports 2
/rgui
```

**What you can do:**
- View all pending reports
- Click on reports to see details
- Claim reports
- Take actions (ban, mute, warn, resolve)
- Navigate between pages

---

### /oaklinereports

Main plugin command.

**Usage:**
```
/oaklinereports
/oaklinereports help
/oaklinereports reload
/oaklinereports history <player>
```

**Aliases:** `oreports`, `or`

**Permission:** None (for info/help), `report.reload` (for reload), `report.view` (for history)

**Subcommands:**

#### /oaklinereports (no arguments)

Shows plugin information and version.

**Permission:** None

**Example:**
```
/oaklinereports
```

**Output:**
```
[REPORTS] This server is running OaklineReports v1.0.0
```

#### /oaklinereports help

Shows help menu with all available commands.

**Permission:** None

**Example:**
```
/oaklinereports help
/or help
```

#### /oaklinereports reload

Reloads plugin configuration.

**Usage:**
```
/oaklinereports reload
```

**Aliases:** `oreports reload`, `or reload`

**Permission:** `report.reload` (default: op)

**Description:**
Reloads all configuration files without restarting the server.

**What gets reloaded:**
- Main config (`config.yml`)
- All GUI configs (`guis/*.yml`)
- Language files (`lang/*.yml`)

**What doesn't get reloaded:**
- Database connection (requires restart)
- BungeeCord messenger (requires restart)

**Example:**
```
/oaklinereports reload
```

**Output:**
```
[REPORTS] Configuration reloaded!
```

#### /oaklinereports history

View report history for a specific player.

**Usage:**
```
/oaklinereports history <player>
```

**Aliases:** `oreports history`, `or history`

**Permission:** `report.view` (default: op)

**Description:**
Opens a GUI showing all reports involving a specific player (as reporter or reported player).

**Examples:**
```
/oaklinereports history Steve
/or history PlayerName
```

**What you can see:**
- All reports where player was reported
- All reports player submitted
- Report status (pending, claimed, resolved)
- Resolution actions taken

---

## Command Permissions Summary

| Command | Permission | Default |
|---------|------------|---------|
| `/report` | `report.use` | true (all players) |
| `/reports` | `report.view` | op |
| `/oaklinereports` | None | Everyone |
| `/oaklinereports help` | None | Everyone |
| `/oaklinereports reload` | `report.reload` | op |
| `/oaklinereports history` | `report.view` | op |

## Command Examples

### Player Examples

**Report a player:**
```
/report Steve
```

**Quick report with reason:**
```
/report Alex Cheating
```

**Using alias:**
```
/r PlayerName
```

### Staff Examples

**View reports:**
```
/reports
```

**View specific page:**
```
/reports 2
```

**Reload configuration:**
```
/oaklinereports reload
```

**View player history:**
```
/oaklinereports history Steve
```

**Get help:**
```
/oaklinereports help
```

## Tab Completion

All commands support tab completion:

- `/report <tab>` - Shows online players
- `/reports <tab>` - Shows page numbers (if applicable)
- `/oaklinereports <tab>` - Shows subcommands (help, reload, history)
- `/oaklinereports history <tab>` - Shows player names

## Error Messages

### "You don't have permission to use this command"
- Check you have the required permission
- Verify permission plugin is working
- Try with OP to test

### "This command can only be used by players!"
- Command requires a player (not console)
- Use a different command if available

### "Player not found"
- Player is not online
- Check spelling
- Player may have logged out

### "Unknown subcommand"
- Check command syntax
- Use `/oaklinereports help` to see available commands

## Related Pages

- [Permissions](Permissions) - Complete permission reference
- [Configuration](Configuration) - Configure command behavior
- [Troubleshooting](Troubleshooting) - Fix command issues