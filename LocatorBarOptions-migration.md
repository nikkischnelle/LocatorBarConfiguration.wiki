# Guide for migrating from LocatorBarOptions to this plugin.

_This guide and migration code was written for LBO 1.0. I don't expect there to be updates for LBO, but if they are, they might break it._

You can configure the automatic migration for player data in the plugins `config.yml` in the `lboMigration` section. 
You can disable migration entirely but setting `enabled: false`. This makes sense if LBO has never been installed. If you're unsure, leave it on enabled.

If both LBO and LBC (this plugin) are installed and enabled, the plugin will notify admins of the incompatibility in the server console and when they join the game. Running both at the same time is unsupported.

## Player Data Migration
To migrate player data automatically, simply **disable the LocatorBarOptions datapack**.
Once players join again, all their data will automatically be migrated. They will be notified about (see the `userNotification` config option).

## Scoreboards
The datapack uses scoreboards to keep track of certain things. Once LBO is disabled, these are no longer necessary.
You can delete them manually:
```
scoreboard objectives remove lbo.menu
scoreboard objectives remove lbo.leave_game
scoreboard objectives remove lbo.icon_color
scoreboard objectives remove lbo.icon_style
scoreboard objectives remove lbo.hide_mechanic
```

Keeping them around doesn't hurt. They are not necessary for user data migration.