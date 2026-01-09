# Configuration File Reference

Complete reference of all default configuration files for OaklineReports (Spigot) and OaklineReports-Bungee.

## Table of Contents

- [Spigot Plugin Configuration](#spigot-plugin-configuration)
  - [Main Config (config.yml)](#main-config-configyml)
  - [Language File (lang/en.yml)](#language-file-langenyaml)
  - [GUI Configurations](#gui-configurations)
- [BungeeCord Plugin Configuration](#bungeecord-plugin-configuration)
  - [BungeeCord Config (config.yml)](#bungeecord-config-configyml)

---

## Spigot Plugin Configuration

### Main Config (config.yml)

**Location:** `plugins/OaklineReports/config.yml`

```yaml
# ============================================
# Oakline Reports - Main Configuration File
# ============================================
# This file contains all plugin settings except GUI layouts and language messages.
# GUI configurations are in the guis/ folder.
# Language messages are in the lang/ folder.
# ============================================

# ============================================
# REPORT REASONS CONFIGURATION
# ============================================
# Define the reasons players can select when reporting.
# You can add, remove, or modify reasons here.
#
# ⚠️ IMPORTANT NOTES:
# - Reason keys (e.g., EXPLOITING, CHEATING) are used internally - don't change them
#   unless you want to break existing reports that use those reasons
# - After adding a new reason, you MUST add it to reason_slots in guis/report_gui.yml
# - After removing a reason, you should remove it from reason_slots in guis/report_gui.yml
# - Reason keys are case-sensitive and must match exactly in both files
# - display_name and material can be changed freely
# - lore is optional - you can remove it or leave it empty
#
# Each reason requires:
#   - display_name: The text shown in the GUI (supports color codes)
#   - material: The Minecraft item/material to display (e.g., "DIAMOND_SWORD", "TNT")
#   - lore: List of lore lines shown when hovering over the reason item (optional)
# ============================================
reasons:
  EXPLOITING:
    display_name: "&3Exploiting"
    material: "REDSTONE"
    lore:
      - ""
      - "&7Report player for"
      - "&7exploiting game mechanics"
      - ""
      - "&2Click &7to start report"
  
  CHEATING:
    display_name: "&3Cheating"
    material: "DIAMOND_SWORD"
    lore:
      - ""
      - "&7Report player for using"
      - "&7cheats, hacks, or exploits"
      - ""
      - "&2Click &7to start report"
  GRIEFING:
    display_name: "&3Griefing"
    material: "TNT"
    lore:
      - ""
      - "&7Report player for destroying"
      - "&7builds or griefing"
      - ""
      - "&2Click &7to start report"
  HARASSMENT:
    display_name: "&3Harassment"
    material: "BOOK"
    lore:
      - ""
      - "&7Report player for"
      - "&7harassing other players"
      - ""
      - "&2Click &7to start report"
  OFFENSIVE_LANGUAGE:
    display_name: "&3Offensive Language"
    material: "PAPER"
    lore:
      - ""
      - "&7Report player for using"
      - "&7offensive or inappropriate language"
      - ""
      - "&2Click &7to start report"
  INAPPROPRIATE_STRUCTURES:
    display_name: "&3Inappropriate Structures"
    material: "BRICK"
    lore:
      - ""
      - "&7Report player for building"
      - "&7inappropriate structures"
      - ""
      - "&2Click &7to start report"
  OTHER:
    display_name: "&3Other"
    material: "WRITABLE_BOOK"
    lore:
      - ""
      - "&7Report player for"
      - "&7other rule violations"
      - ""
      - "&2Click &7to start report"
# ============================================
# LANGUAGE SETTINGS
# ============================================
# Language file to use from the lang/ folder.
# Default: "en" (uses lang/en.yml)
# To add a new language, create a new file like lang/es.yml and set this to "es"
# ============================================
language: "en"

# ============================================
# COOLDOWN SETTINGS
# ============================================
# Prevents players from reporting the same player multiple times within a cooldown period.
# ============================================
cooldown:
  # Enable/disable the cooldown system
  enabled: true
  # Cooldown duration in seconds (300 = 5 minutes)
  duration_seconds: 300

# ============================================
# NOTIFICATION SETTINGS
# ============================================
# Configure how staff members are notified of new reports.
# ============================================
notifications:
  staff:
    # Enable/disable staff notifications
    enabled: true
    # Show notifications in action bar (above hotbar)
    action_bar: true
    # Show notifications in chat
    chat: true
    
    # BungeeCord cross-server notifications
    # Requires the OaklineReports-Bungee plugin on your BungeeCord proxy
    bungeecord:
      # Enable cross-server notifications
      enabled: false
      # Server name to display in cross-server messages
      # Leave empty to auto-detect (may not work on all server types)
      server_name: ""

# ============================================
# REMINDER SETTINGS
# ============================================
# Automatically remind staff members about unresolved reports.
# ============================================
reminder:
  # Enable/disable the reminder system
  # When enabled, staff with 'report.view' permission will receive a message
  # at the specified interval if there are unresolved reports
  enabled: true
  # Interval in minutes between reminder notifications
  # Default: 5 minutes
  interval: 5

# ============================================
# ACTION COMMANDS CONFIGURATION
# ============================================
# Configure the commands executed when staff takes action on reports.
# Available placeholders:
#   {player} - The reported player's name
#   {time} - The duration (for ban/mute)
#   {reason} - The reason text
#
# execute_as_player: If true, commands are executed as the staff member taking action.
#                    If false, commands are executed from the console (default).
#                    When executed as player, the staff member must have permissions
#                    for the command they're executing (e.g., permission to use /ban).
# ============================================
actions:
  # Execute commands as the staff member instead of console
  # Default: false (executes from console)
  execute_as_player: false
  # Ban action configuration
  ban:
    # Command template executed when banning a player
    # Example: "ban {player} {time} {reason}" becomes "ban PlayerName 7d Report: CHEATING"
    command: "ban {player} {time} {reason}"
    
    # Available ban duration options shown in the ban GUI
    # Format: "key" (used internally)
    #   label: Display name shown in GUI
    #   value: The actual time value passed to the command
    #   material: Minecraft item/material to display
    times:
      "1h":
        label: "1 Hour"
        value: "1h"
        material: "CLOCK"
      "6h":
        label: "6 Hours"
        value: "6h"
        material: "CLOCK"
      "1d":
        label: "1 Day"
        value: "1d"
        material: "CLOCK"
      "3d":
        label: "3 Days"
        value: "3d"
        material: "CLOCK"
      "1w":
        label: "1 Week"
        value: "1w"
        material: "CLOCK"
      "1mo":
        label: "1 Month"
        value: "1mo"
        material: "CLOCK"
      "permanent":
        label: "Permanent"
        value: "permanent"
        material: "BARRIER"
  
  # Mute action configuration
  mute:
    # Command template executed when muting a player
    command: "mute {player} {time} {reason}"
    
    # Available mute duration options shown in the mute GUI
    times:
      "5m":
        label: "5 Minutes"
        value: "5m"
        material: "CLOCK"
      "15m":
        label: "15 Minutes"
        value: "15m"
        material: "CLOCK"
      "30m":
        label: "30 Minutes"
        value: "30m"
        material: "CLOCK"
      "1h":
        label: "1 Hour"
        value: "1h"
        material: "CLOCK"
      "6h":
        label: "6 Hours"
        value: "6h"
        material: "CLOCK"
      "1d":
        label: "1 Day"
        value: "1d"
        material: "CLOCK"
      "1w":
        label: "1 Week"
        value: "1w"
        material: "CLOCK"
  
  # Warn action configuration
  warn:
    # Command template executed when warning a player
    command: "warn {player} {reason}"
    # Default description used when warning (can be customized in warn GUI)
    default_description: "Report: {reason}"

# ============================================
# PER-REASON COMMAND OVERRIDES
# ============================================
# Override the global action commands for specific report reasons.
# This allows you to use different punishment plugins/commands for different reasons.
#
# ⚠️ IMPORTANT NOTES:
# - Reason keys MUST match exactly with the keys in config.yml (case-sensitive)
# - If a reason is not listed here, it uses the global commands from actions.ban/mute/warn
# - You can override ban, mute, and/or warn commands independently
# - Placeholders: {player}, {time}, {reason} (same as global commands)
# - Commands are executed as console commands
#
# Example: Use AdvancedBan for CHEATING reports, but default commands for others.
# Uncomment and modify the examples below to use this feature.
# ============================================
reason_commands:
  # CHEATING:
  #   ban: "advancedban ban {player} {time} Cheating: {reason}"
  #   mute: "advancedban mute {player} {time} {reason}"
  #   warn: "warn {player} Cheating: {reason}"
  # EXPLOITING:
  #   ban: "litebans ban {player} {time} {reason}"
  #   mute: "litebans mute {player} {time} {reason}"

# ============================================
# DATABASE SETTINGS
# ============================================
# Configure how reports are stored.
# MySQL is recommended for production servers with multiple servers or large player counts.
# Local storage uses YAML files and is simpler but less scalable.
# ============================================
database:
  # Storage type: "mysql" or "local"
  # - mysql: Uses MySQL database (recommended for production)
  # - local: Uses YAML files (reports.yml and cooldowns.yml in plugin folder)
  # Note: If MySQL connection fails on startup, the plugin will automatically
  # fall back to local storage and update this setting.
  type: "mysql"
  
  # MySQL database settings (only used if type is "mysql")
  mysql:
    host: "localhost"
    port: 3306
    database: "oakline_reports"
    username: "root"
    password: "password"
  
  # Local storage (only used if type is "local")
  # Reports are saved to reports.yml and cooldowns.yml in the plugin's data folder

# ============================================
# ANONYMOUS REPORTING
# ============================================
# Allow players to submit reports anonymously.
# When enabled, the reporter's name will be replaced with the display_name below.
# ============================================
anonymous:
  # Enable/disable anonymous reporting
  enabled: false
  # Display name shown for anonymous reports (supports color codes)
  display_name: "&7Anonymous"

# ============================================
# REPORT SETTINGS
# ============================================
# General settings for the reporting system.
# ============================================
reports:
  # Automatically mark reports as resolved when staff takes action (ban/mute/warn)
  auto_resolve_on_action: true
  
  # Maximum length for report descriptions (in characters)
  max_description_length: 500
  
  # Allow players to report themselves (useful for testing)
  allow_self_report: false

# ============================================
# LUCKPERMS INTEGRATION
# ============================================
# Integrate with LuckPerms to show player rank colors/prefixes in report messages.
# When enabled, player names in reports will use their LuckPerms prefix/color.
# This helps staff quickly identify player ranks in report notifications and GUIs.
# ============================================
luckperms:
  # Enable/disable LuckPerms integration
  # When disabled, player names will use default formatting
  enabled: true
  # Format string for player names
  # Available placeholders: %luckperms_prefix%, %luckperms_suffix%, %player_name%, %color%
  format: "%luckperms_prefix%%player_name%"
  # Default color to use if no prefix/color is found (fallback)
  default_color: "&7"
```

---

### Language File (lang/en.yml)

**Location:** `plugins/OaklineReports/lang/en.yml`

```yaml
# ============================================
# Oakline Reports - English Language File
# ============================================
# This file contains all text messages displayed by the plugin.
# You can customize all messages here, including color codes.
#
# ⚠️ IMPORTANT NOTES:
# - You can change message text and color codes freely
# - Placeholders (e.g., {player}, {prefix}) are REQUIRED if you want that information displayed
# - If you remove a placeholder, that information won't be shown
# - {prefix} is defined below and can be customized
# - Color codes use & (ampersand) - e.g., &3 for dark aqua, &a for green, &c for red
# - Some messages are used in GUI lore - check guis/ folder for those
#
# Available placeholders:
#   {prefix} - The message prefix (defined below) - REQUIRED in most messages
#   {player} - Player name
#   {version} - Plugin version
#   {time} - Time/duration
#   {reason} - Report reason
#   {action} - Action taken
#   {count} - Number (e.g., report count)
#   {id} - Report ID
#   {reported} - Reported player name
#   {reporter} - Reporter player name
#   {max_length} - Maximum length
# ============================================

# Message prefix shown before most plugin messages
# Use {prefix} placeholder in messages below to include this prefix
prefix: "&2[REPORTS]"

# ============================================
# COMMAND MESSAGES
# ============================================
commands:
  player_only: "&cThis command can only be used by players!"
  no_permission: "&cYou don't have permission to use this command!"
  no_permission_view: "&cYou don't have permission to view reports!"
  no_permission_manage: "&cYou don't have permission to manage reports!"
  no_permission_ban: "&cYou don't have permission to ban players!"
  no_permission_mute: "&cYou don't have permission to mute players!"
  no_permission_warn: "&cYou don't have permission to warn players!"
  no_permission_claim: "&cYou don't have permission to claim reports!"
  unknown_subcommand: "&cUnknown subcommand. Use &2/oaklinereports help"
  reload_success: "{prefix} &aConfiguration reloaded!"

# ============================================
# REPORT COMMAND MESSAGES
# ============================================
# Messages shown when players use /report command
# ============================================
report:
  usage: "&3Usage: &2/report <player> [reason]"
  player_not_online: "&cPlayer &2{player} &cis not online!"
  cannot_report_self: "&cYou cannot report yourself!"
  invalid_reason: "&cInvalid reason: &2{reason}"
  valid_reasons: "&3Valid reasons: &2{reasons}"
  already_in_progress: "{prefix} &cYou are already in the process of making a report!"
  cancel_first: "{prefix} &3Cancel the current report first or complete it."
  reason_selected: "{prefix} &3Selected reason: &2{reason}"
  description_prompt: "{prefix} &3Type a description (or '&2skip&3' to continue):"
  description_prompt_alt: "{prefix} &3Please type a description in chat, or type '&2skip&3' to skip."
  description_cancel: "{prefix} &3Type '&2cancel&3' to cancel the report."
  description_invalid_chars: "&cDescription can only contain letters, numbers, and spaces!"
  description_too_long: "&cDescription is too long! Maximum length: &2{max_length}&c!"
  confirm_prompt: "{prefix} &3Click the &2Confirm Report &3to confirm your report!"
  cancelled: "{prefix} &cReport cancelled."
  submitted: "{prefix} &3Your report has been submitted successfully! Thank you!"
  failed: "{prefix} &cFailed to submit report. Please try again."
  select_reason_first: "&cPlease select a reason first!"

# ============================================
# COOLDOWN MESSAGES
# ============================================
cooldown:
  message: "&cYou must wait &2{time} &cseconds before reporting this player again!"

# ============================================
# STAFF NOTIFICATION MESSAGES
# ============================================
notifications:
  staff:
    new_report: "{prefix} &3New report: &2{reported} &3by &2{reporter} &3for &2{reason}&3."

# ============================================
# ADMIN GUI MESSAGES
# ============================================
# Messages shown to staff in the reports management GUI
# ============================================
admin:
  loading: "{prefix} &7Loading reports..."
  refreshed: "{prefix} &3Reports refreshed!"
  # Click action messages for report items in the reports GUI
  # Available placeholders: {player} - Name of the staff member who claimed the report
  # This is used in reports_gui.yml as the placeholder {click_action}
  click_action_view: "&2Click &7to view actions"
  click_action_claimed_by: "&cClaimed by &2{player}"
  click_action_claim: "&2Click &7to claim & view actions"
  #End placeholders
  report_not_found: "&cReport not found or already resolved. &7Refreshing..."
  report_unclaimed: "{prefix} &3Report unclaimed."
  report_resolved: "{prefix} &3Report marked as resolved."
  report_resolved_with_action: "{prefix} &3Report marked as resolved with action: &2{action}&3."
  already_claimed: "&cThis report is already claimed by &2{player} &c!"
  just_claimed: "&cThis report was just claimed by &2{player} &c!"
  report_claimed: "{prefix} &3You have claimed &2Report #{id}&3."
  close_menu: "{prefix} &3Reports menu closed."
  resolution_action_prompt: "{prefix} &3Type the action taken to resolve this report."
  resolution_action_cancel: "{prefix} &3Type '&2cancel&3' to cancel."
  resolution_action_cancelled: "{prefix} &cResolution action cancelled."
  resolution_action_invalid_chars: "&cAction can only contain letters, numbers, and spaces!"

# ============================================
# ACTION MESSAGES
# ============================================
# Messages shown when staff takes action (ban/mute/warn)
# ============================================
actions:
  ban:
    success: "{prefix} &cBanned &2{player} &cfor &2{time}&c."
  mute:
    success: "{prefix} &cMuted &2{player} &cfor &2{time}&c."
  warn:
    success: "{prefix} &cWarned &2{player}&c."

# ============================================
# REASON CHANGE MESSAGES
# ============================================
# Messages shown when staff changes the reason for a report
# ============================================
reason_change:
  prompt: "{prefix} &3Type the new reason in chat."
  cancel_prompt: "{prefix} &3Type '&2cancel&3' to cancel."
  cancelled: "{prefix} &cReason change cancelled."
  invalid_chars: "&cReason can only contain letters, numbers, and spaces!"
  updated: "{prefix} &3Reason updated to: &2{reason}&3."

# ============================================
# MAIN COMMAND INFO
# ============================================
# Message shown when running /oaklinereports without arguments
# ============================================
main:
  info: "&3This server is running &2OaklineReports &7v.{version}"

# ============================================
# REPORT HISTORY MESSAGES
# ============================================
# Messages shown in the report history feature
# ============================================
history:
  usage: "&3Usage: &2/oaklinereports history <player>"
  player_not_found: "&cPlayer &2{player} &cnot found!"
  loading: "{prefix} &7Loading report history..."
  
  # IMPORTANT: The following are placeholders used in guis/report_history.yml
  # Do NOT use color codes with them! They are used in GUI configuration files.
  # These values are inserted into GUI lore and will be colored by the GUI config.
  against: "Reports Against"
  for: "Reports By"
  resolved_without_action: "Resolved without action"
  resolved_with_warn: "Resolved with Warn"
  resolved_with_mute: "Resolved with Mute"
  resolved_with_ban: "Resolved with Ban"
  # End of placeholders
  
  resolved_with_custom_action: "Resolution: {action}"
  no_command: "{prefix} &cNo command was executed for this report."

# ============================================
# REMINDER MESSAGES
# ============================================
# Messages shown in the automatic reminder system
# ============================================
reminder:
  unresolved_reports: "{prefix} &3There are &2{count} &3unresolved report(s). Use &2/reports &3to view them."

# ============================================
# HELP COMMAND MESSAGES
# ============================================
# Messages shown when running /oaklinereports help
# Each line is displayed as a separate message
# ============================================
help:
  messages:
    - "&3&m                                                                           "
    - "                 &3Help &7- &2Oakline Reports"
    - "&3&m                                                                           "
    - "&3/oaklinereports help &7- &2Show this help menu"
    - "&3/oaklinereports reload &7- &2Reload plugin configuration (requires &2report.reload&7)"
    - "&3/oaklinereports history <player> &7- &2View report history for a player (requires &2report.view&7)"
    - "&3/report <player> [reason] &7- &2Report a player for rule-breaking behavior"
    - "&3/reports &7- &2Open reports management GUI (requires &2report.view&7)"
    - "&3&m                                                                           "
```

---

### GUI Configurations

All GUI configuration files are located in `plugins/OaklineReports/guis/`

#### report_gui.yml

**Player Report GUI** - Shown when players use `/report <player>`

```yaml
# ============================================
# Report GUI Configuration
# ============================================
# This GUI is shown to players when they use /report <player>
# Players select a reason and optionally provide a description.
# ============================================

# GUI title (supports color codes)
title: "&3Report Player"

# GUI size (must be a multiple of 9: 9, 18, 27, 36, 45, 54)
# 27 = 3 rows (recommended for this GUI)
size: 27

# ============================================
# BUTTON CONFIGURATIONS
# ============================================
buttons:
  # Confirm button - shown when a reason is selected
  confirm:
    slot: 22  # Slot position in the GUI (0-26 for size 27)
    material: "EMERALD_BLOCK"  # Minecraft item/material
    display_name: "&3Confirm Report"  # Button text (supports color codes)
    lore:  # Lore shown when hovering (list format)
      - ""
      - "&7Report for &2{player}"
    
    # Dynamic lore - added to the confirm button when a reason is selected
    lore_dynamic:
      - ""
      - "&7Reason: &2{reason}"
      - "&7Description:"
      - " &7- &2{description_line}"
      - ""
      - "&2Click &7to submit your report"
  
  # Confirm button (no reason) - shown when no reason is selected
  confirm_no_reason:
    display_name: "&3Select a Reason First"
    lore:
      - ""
      - "&7Please select a reason"
      - "&7before confirming"
  
  # Cancel button
  cancel:
    slot: 18
    material: "REDSTONE_BLOCK"
    display_name: "&cCancel"
    lore:
      - ""
      - "&2Click &7to cancel"

# ============================================
# BACKGROUND FILL
# ============================================
background:
  enabled: true
  materials:
    - "CYAN_STAINED_GLASS_PANE"
    - "GREEN_STAINED_GLASS_PANE"
  pattern: "alternating"

# ============================================
# REASON ITEM SLOTS
# ============================================
reason_slots:
  EXPLOITING: 10
  CHEATING: 11
  GRIEFING: 12
  HARASSMENT: 13
  OFFENSIVE_LANGUAGE: 14
  INAPPROPRIATE_STRUCTURES: 15
  OTHER: 16
```

#### reports_gui.yml

**Staff Reports List GUI** - Shown when staff use `/reports`

```yaml
# ============================================
# Reports GUI Configuration (Staff)
# ============================================
# This GUI is shown to staff when they use /reports
# Displays a paginated list of all reports for staff to manage.
# ============================================

title: "&3Oakline Reports"
size: 54
items_per_page: 45

buttons:
  refresh:
    slot: 49
    material: "EMERALD"
    display_name: "&3Refresh"
    lore:
      - ""
      - "&2Click &7to refresh the reports list"
  
  close:
    slot: 45
    material: "REDSTONE_BLOCK"
    display_name: "&cClose Menu"
    lore:
      - ""
      - "&2Click &7to close this menu"
  
  previous_page:
    slot: 45
    material: "ARROW"
    display_name: "&3Previous Page"
    lore:
      - ""
      - "&2Click &7to go to the previous page"
  
  next_page:
    slot: 53
    material: "ARROW"
    display_name: "&3Next Page"
    lore:
      - ""
      - "&2Click &7to go to the next page"

background:
  enabled: true
  material: "RED_STAINED_GLASS_PANE"

report_item:
  material: "PAPER"
  display_name_prefix: "&3Report &2#{report_id}"
  lore:
    - ""
    - "&7Reported: &2{reported}"
    - "&7Reporter: &2{reporter}"
    - "&7Reason: &2{reason}"
    - "&7Time: &2{time}"
    - ""
    - "&7Status: &2{status}"
    - "&7Claimed by: &2{claimed_by}"
    - "&7Claimed: &2{claimed_at}"
    - ""
    - "&7Description:"
    - " &7- &2{description_line}"
    - ""
    - "{click_action}"
```

#### report_actions.yml

**Report Actions GUI** - Shown when staff click on a claimed report

```yaml
# ============================================
# Report Actions GUI Configuration
# ============================================
# This GUI is shown when staff clicks on a claimed report in the reports list.
# Allows staff to take action (ban, mute, warn) or resolve the report.
# ============================================

title: "&3Report &2#{report_id} &3Actions"
size: 27

buttons:
  ban:
    slot: 15
    material: "DIAMOND_SWORD"
    display_name: "&3Ban Player"
    lore:
      - ""
      - "&7Reason: &2{reason}"
      - ""
      - "&2Click &7to show ban options"
      - "&7for &2{player}"
  
  warn:
    slot: 11
    material: "NAME_TAG"
    display_name: "&3Warn Player"
    lore:
      - ""
      - "&7Reason: &2{reason}"
      - ""
      - "&2Click &7to show warn options"
      - "&7for &2{player}"
  
  mute:
    slot: 13
    material: "LEATHER_HELMET"
    display_name: "&3Mute Player"
    lore:
      - ""
      - "&7Reason: &2{reason}"
      - ""
      - "&2Click &7to show mute options"
      - "&7for &2{player}"
  
  resolve:
    slot: 22
    material: "EMERALD"
    display_name: "&3Mark as Resolved"
    lore:
      - ""
      - "&2Left-click &7to mark this report"
      - "&7as resolved without action"
      - ""
      - "&2Right-click &7to specify action taken"
  
  back:
    slot: 18
    material: "ARROW"
    display_name: "&3Back to Reports"
    lore:
      - ""
      - "&2Click &7to go back to the reports list"
  
  unclaim:
    slot: 26
    material: "BARRIER"
    display_name: "&3Unclaim Report"
    lore:
      - ""
      - "&2Click &7to unclaim this report"
      - "&7and make it available to other staff"

background:
  enabled: true
  material: "RED_STAINED_GLASS_PANE"

details:
  slot: 4
  material: "BOOK"
  display_name: "&3Report Details"
  lore:
    - ""
    - "&7Reported: &2{reported}"
    - "&7Reporter: &2{reporter}"
    - "&7Reason: &2{reason}"
    - "&7Time: &2{time}"
    - ""
    - "&7Status: &2{status}"
    - "&7Claimed by: &2{claimed_by}"
    - "&7Claimed: &2{claimed_at}"
    - ""
    - "&7Description:"
    - " &7- &2{description_line}"
```

#### claim_report.yml

**Claim Report GUI** - Shown when staff click on an unclaimed report

```yaml
# ============================================
# Claim Report GUI Configuration
# ============================================
# This GUI is shown when staff clicks on an unclaimed report.
# Allows staff to claim the report for investigation.
# ============================================

title: "&3Claim Report &2#{report_id}"
size: 27

buttons:
  claim:
    slot: 11
    material: "EMERALD_BLOCK"
    display_name: "&3Claim Report"
    lore:
      - ""
      - "&2Click &7to claim this report"
  
  cancel:
    slot: 15
    material: "REDSTONE_BLOCK"
    display_name: "&cCancel"
    lore:
      - ""
      - "&2Click &7to go back without claiming"

background:
  enabled: true
  material: "RED_STAINED_GLASS_PANE"

details:
  slot: 4
  material: "BOOK"
  display_name: "&3Report Details"
  lore:
    - ""
    - "&7Reported: &2{reported}"
    - "&7Reporter: &2{reporter}"
    - "&7Reason: &2{reason}"
    - "&7Time: &2{time}"
    - ""
    - "&7Description:"
    - " &7- &2{description_line}"
```

#### ban_action.yml

**Ban Duration Selection GUI**

```yaml
# ============================================
# Ban Action GUI Configuration
# ============================================
# This GUI is shown when staff clicks "Ban Player" in the report actions GUI.
# Allows staff to select a ban duration and optionally change the reason.
# ============================================

title: "&3Ban &2{player}"
size: 54

buttons:
  cancel:
    slot: 49
    material: "REDSTONE_BLOCK"
    display_name: "&cCancel"
    lore:
      - ""
      - "&2Click &7to go back"

background:
  enabled: true
  material: "RED_STAINED_GLASS_PANE"

time_options:
  start_slot: 10
  max_slots: 45
  per_row: 9
  lore:
    - ""
    - "&7Reason: &2{reason}"
    - ""
    - "&2Click &7to ban for &2{time}"

change_reason:
  slot: 31
  material: "NAME_TAG"
  display_name: "&3Change Reason"
  lore:
    - ""
    - "&7Current reason: &2{reason}"
    - ""
    - "&2Click &7to change the reason"
```

#### mute_action.yml

**Mute Duration Selection GUI**

```yaml
# ============================================
# Mute Action GUI Configuration
# ============================================
# This GUI is shown when staff clicks "Mute Player" in the report actions GUI.
# Allows staff to select a mute duration and optionally change the reason.
# ============================================

title: "&3Mute &2{player}"
size: 54

buttons:
  cancel:
    slot: 49
    material: "REDSTONE_BLOCK"
    display_name: "&cCancel"
    lore:
      - ""
      - "&2Click &7to go back"

background:
  enabled: true
  material: "RED_STAINED_GLASS_PANE"

time_options:
  start_slot: 10
  max_slots: 45
  per_row: 9
  lore:
    - ""
    - "&7Reason: &2{reason}"
    - ""
    - "&2Click &7to mute for &2{time}"

change_reason:
  slot: 31
  material: "NAME_TAG"
  display_name: "&3Change Reason"
  lore:
    - ""
    - "&7Current reason: &2{reason}"
    - ""
    - "&2Click &7to change the reason"
```

#### warn_action.yml

**Warning Confirmation GUI**

```yaml
# ============================================
# Warn Action GUI Configuration
# ============================================
# This GUI is shown when staff clicks "Warn Player" in the report actions GUI.
# Allows staff to confirm the warning and optionally change the reason.
# ============================================

title: "&3Warn &2{player}"
size: 27

buttons:
  confirm:
    slot: 11
    material: "EMERALD_BLOCK"
    display_name: "&3Confirm Warning"
    lore:
      - ""
      - "&7Reason: &2{reason}"
      - ""
      - "&2Click &7to warn &2{player}"
  
  cancel:
    slot: 15
    material: "REDSTONE_BLOCK"
    display_name: "&cCancel"
    lore:
      - ""
      - "&7Click to go back"

background:
  enabled: true
  material: "RED_STAINED_GLASS_PANE"

change_reason:
  slot: 13
  material: "NAME_TAG"
  display_name: "&3Change Reason"
  lore:
    - ""
    - "&7Current reason: &2{reason}"
    - ""
    - "&2Click &7to change the reason"
```

#### report_history.yml

**Report History List GUI**

```yaml
# ============================================
# Report History List GUI Configuration
# ============================================
# This GUI displays a paginated list of reports (either "against" or "by" a player).
# Shown after selecting an option in the report history selection GUI.
# ============================================

title: "&3{type} &7- &2{player}"
size: 54
items_per_page: 45

buttons:
  previous_page:
    slot: 45
    material: "ARROW"
    display_name: "&3Previous Page"
    lore:
      - ""
      - "&2Click &7to go to the previous page"
  
  next_page:
    slot: 53
    material: "ARROW"
    display_name: "&3Next Page"
    lore:
      - ""
      - "&2Click &7to go to the next page"
  
  close:
    slot: 49
    material: "REDSTONE_BLOCK"
    display_name: "&cClose Menu"
    lore:
      - ""
      - "&2Click &7to close this menu"

background:
  enabled: true
  material: "RED_STAINED_GLASS_PANE"

report_item:
  material: "PAPER"
  display_name_prefix: "&3Report &2#{report_id}"
  lore:
    - ""
    - "&7Reported: &2{reported}"
    - "&7Reporter: &2{reporter}"
    - "&7Reason: &2{reason}"
    - "&7Time: &2{time}"
    - ""
    - "&7Status: &2{status}"
    - "&7Resolved by: &2{resolved_by}"
    - "&7Resolved: &2{resolved_at}"
    - ""
    - "&7Description:"
    - " &7- &2{description_line}"
    - ""
    - "&7Resolution: &2{resolution}"
  
  lore_dynamic:
    - ""
    - "&7Shift-click to view action command"
```

#### report_history_selection.yml

**Report History Selection GUI**

```yaml
# ============================================
# Report History Selection GUI Configuration
# ============================================
# This GUI is shown when staff uses /oaklinereports history <player>
# Allows staff to choose between viewing reports "against" or "by" the player.
# ============================================

title: "&3Report History: &2{player}"
size: 27

buttons:
  reports_against:
    slot: 11
    material: "DIAMOND_SWORD"
    display_name: "&3Reports Against &2{player}"
    lore:
      - ""
      - "&2Click &7to view all reports"
      - "&7made against this player"
  
  reports_for:
    slot: 15
    material: "PAPER"
    display_name: "&3Reports By &2{player}"
    lore:
      - ""
      - "&2Click &7to view all reports"
      - "&7made by this player"
  
  cancel:
    slot: 18
    material: "REDSTONE_BLOCK"
    display_name: "&cClose Menu"
    lore:
      - ""
      - "&2Click &7to close this menu"

background:
  enabled: true
  materials:
    - "RED_STAINED_GLASS_PANE"
  pattern: "single"
```

---

## BungeeCord Plugin Configuration

### BungeeCord Config (config.yml)

**Location:** `plugins/OaklineReports-Bungee/config.yml`

```yaml
# ============================================
# OaklineReports BungeeCord Configuration
# ============================================
# This plugin forwards report notifications between Spigot servers
# ============================================

# ============================================
# CHANNEL SETTINGS
# ============================================
# The plugin messaging channel used for communication
# This must match the channel name in the Spigot plugin
# SERIOUSLY DO NOT CHANGE THIS VALUE BASICALLY UNLESS WE (PLUGIN DEVELOPERS) TELL YOU TO
# ============================================
channel: "oakline:reports"

# ============================================
# LOGGING SETTINGS
# ============================================
# Control what information is logged to the console
# ============================================
logging:
  # Enable/disable debug logging (shows detailed message forwarding info)
  debug: false
  # Log when messages are received from servers
  log_received: true
  # Log when messages are forwarded to servers
  log_forwarded: true

# ============================================
# MESSAGE FORWARDING
# ============================================
# Control how messages are forwarded between servers
# ============================================
forwarding:
  # Forward messages to all servers (true) or only specific servers (false)
  forward_to_all: true
  # List of server names to forward messages to (only used if forward_to_all is false)
  # Leave empty if forward_to_all is true
  target_servers: []
  # List of server names to exclude from forwarding (even if forward_to_all is true)
  # Useful if you want to forward to all servers except certain ones
  excluded_servers: []
```

---

## Notes

- All configuration files are automatically generated when the plugin first loads
- Configuration files preserve comments and annotations (even on 1.8.8)
- YAML syntax is strict - ensure proper indentation and formatting
- After modifying config files, use `/oaklinereports reload` to apply changes
- Some changes (like database type) require a server restart

## Related Pages

- [Configuration Guide](Configuration) - Detailed configuration instructions
- [Installation](Installation) - Initial setup guide
- [Troubleshooting](Troubleshooting) - Fix configuration issues