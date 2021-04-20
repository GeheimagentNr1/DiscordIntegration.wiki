- IMPORTANT: Changed COMMON config to SERVER config, the name changed from "discordintegration.toml" to "discordintegration-server.toml". The config can now can be found in the "serverconfig" directory in the "world" directory
- Updated mod metadata
- Added a Minecraft command "/discord" for listing Discord commands, gamerules and mods.
- Start and stop messages, printed to Discord, can now be configured in the config.
- A max message length for Discord messages can now be in the config.
- A command prefix for the Discord commands can now be configured in the config.
- In the config can now be configured, if messages of bots shall be sent to Minecraft chat.  
It can be configured prefixes of other bots, so command messages for other bots are not sent to the Minecraft chat.
- Commands can now be configured in the config, the default commands are added to the config too.  
The command in the config can be en/disabled.
- Bugfix: Fix Exception, if an entity with ?, + or * in it custom name.