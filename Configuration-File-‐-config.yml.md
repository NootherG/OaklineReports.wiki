`# ============================================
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
# ============================================
actions:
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
`