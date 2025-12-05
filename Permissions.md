# Permissions

Complete permission reference for OaklineReports.

## Permission Overview

OaklineReports uses a granular permission system that allows you to control exactly what players and staff can do.

## Player Permissions

### report.use

**Default:** `true` (all players)

**Description:** Allows players to report others.

**What it allows:**
- Use `/report` command
- Open report GUI
- Submit reports

**Example:**
```bash
/lp user PlayerName permission set report.use true
```

---

### report.bypasscooldown

**Default:** `op`

**Description:** Bypass report cooldown restrictions.

**What it allows:**
- Report players without waiting for cooldown
- Useful for staff testing

**Example:**
```bash
/lp group moderator permission set report.bypasscooldown true
```

---

## Staff Permissions

### report.view

**Default:** `op`

**Description:** View all reports and report history.

**What it allows:**
- Use `/reports` command
- View all pending reports
- View report history
- Use `/oaklinereports history` command
- Receive staff notifications
- Receive reminder notifications

**Example:**
```bash
/lp group moderator permission set report.view true
```

---

### report.manage

**Default:** `op`

**Description:** Take action on reports (resolve, claim, unclaim).

**What it allows:**
- Claim reports
- Unclaim reports
- Resolve reports (without taking action)
- View claimed reports

**Note:** This does NOT allow banning, muting, or warning. Those require separate permissions.

**Example:**
```bash
/lp group moderator permission set report.manage true
```

---

### report.ban

**Default:** `op`

**Description:** Ban reported players.

**What it allows:**
- Ban players from report GUI
- Access ban duration selection GUI
- Execute ban commands

**Example:**
```bash
/lp group admin permission set report.ban true
```

---

### report.mute

**Default:** `op`

**Description:** Mute reported players.

**What it allows:**
- Mute players from report GUI
- Access mute duration selection GUI
- Execute mute commands

**Example:**
```bash
/lp group moderator permission set report.mute true
```

---

### report.warn

**Default:** `op`

**Description:** Warn reported players.

**What it allows:**
- Warn players from report GUI
- Access warning configuration GUI
- Execute warn commands

**Example:**
```bash
/lp group moderator permission set report.warn true
```

---

### report.reload

**Default:** `op`

**Description:** Reload plugin configuration.

**What it allows:**
- Use `/oaklinereports reload` command
- Reload all config files without restart

**Example:**
```bash
/lp group admin permission set report.reload true
```

---

## Permission Setup Examples

### LuckPerms

#### Basic Player Setup

```bash
# All players can report (default, but explicit)
/lp group default permission set report.use true
```

#### Moderator Setup

```bash
# View and manage reports
/lp group moderator permission set report.view true
/lp group moderator permission set report.manage true

# Can mute and warn, but not ban
/lp group moderator permission set report.mute true
/lp group moderator permission set report.warn true

# Bypass cooldown for testing
/lp group moderator permission set report.bypasscooldown true
```

#### Admin Setup

```bash
# Full access to all features
/lp group admin permission set report.* true
```

#### Individual Player

```bash
# Give specific player permission
/lp user PlayerName permission set report.view true
```

---

### PermissionsEx

#### Basic Player Setup

```bash
# All players can report (default)
/pex group default add report.use
```

#### Moderator Setup

```bash
# View and manage reports
/pex group moderator add report.view
/pex group moderator add report.manage

# Can mute and warn
/pex group moderator add report.mute
/pex group moderator add report.warn

# Bypass cooldown
/pex group moderator add report.bypasscooldown
```

#### Admin Setup

```bash
# Full access
/pex group admin add report.*
```

---

## Recommended Permission Groups

### Players (Default Group)

**Permissions:**
- `report.use` - Can report players

**Commands:**
- `/report <player>`

---

### Moderators

**Permissions:**
- `report.view` - View reports
- `report.manage` - Manage reports
- `report.mute` - Mute players
- `report.warn` - Warn players
- `report.bypasscooldown` - Bypass cooldown

**Commands:**
- `/reports`
- `/oaklinereports history <player>`

**Can do:**
- View all reports
- Claim/unclaim reports
- Resolve reports
- Mute reported players
- Warn reported players
- Cannot ban players

---

### Admins

**Permissions:**
- `report.*` - All permissions

**Commands:**
- All commands

**Can do:**
- Everything moderators can do
- Ban players
- Reload plugin configuration

---

## Permission Hierarchy

```
report.* (all permissions)
├── report.use (report players)
├── report.view (view reports)
├── report.manage (manage reports)
├── report.ban (ban players)
├── report.mute (mute players)
├── report.warn (warn players)
├── report.reload (reload config)
└── report.bypasscooldown (bypass cooldown)
```

## Permission Testing

### Test Player Permissions

1. Join as a player
2. Try `/report <player>`
3. Should open GUI if `report.use` is set

### Test Staff Permissions

1. Join as staff
2. Try `/reports`
3. Should open GUI if `report.view` is set
4. Try actions (ban, mute, warn)
5. Should work if respective permissions are set

### Check Permissions

**LuckPerms:**
```bash
/lp user PlayerName permission info
/lp group GroupName permission info
```

**PermissionsEx:**
```bash
/pex user PlayerName check report.view
/pex group GroupName check report.view
```

## Common Permission Issues

### "You don't have permission"

**Solutions:**
1. Check permission is set correctly
2. Verify permission plugin is working
3. Check for negated permissions (`-report.view`)
4. Reload permission plugin
5. Test with OP to verify plugin works

### Permission Not Working

**Solutions:**
1. Check spelling (case-sensitive)
2. Verify permission plugin is loaded
3. Check server logs for errors
4. Reload permission plugin
5. Check permission inheritance

### Too Many Permissions

**Solutions:**
1. Use `report.*` for admins
2. Set specific permissions for moderators
3. Use permission groups effectively
4. Check for conflicting permissions

## Permission Best Practices

1. **Use Groups:** Set permissions on groups, not individual players
2. **Least Privilege:** Give minimum permissions needed
3. **Test Permissions:** Test after setting up
4. **Document Permissions:** Keep track of what each group can do
5. **Regular Audits:** Review permissions periodically

## Related Pages

- [Commands](Commands) - Commands that require permissions
- [Configuration](Configuration) - Configure permission defaults
- [Troubleshooting](Troubleshooting) - Fix permission issues