When a configuration file for a [command](https://github.com/oklahomer/go-sarah/wiki/Command) or [scheduled task](https://github.com/oklahomer/go-sarah/wiki/ScheduledTask) is updated, `go-sarah` automatically detects the event and re-builds the command or scheduled task in a thread-safe manner so the next execution of that command/task appropriately reflects the new configuration values.

To activate this feature, `sarah.Config`'s `PluginConfigRoot` field must be set to acknowledge what directly to monitor. File located at {`sarah.Config.PluginConfigRoot`}/{`sarah.BotType`}/{command/task's Identifier}.(yaml|yml|json) is subject to supervise.

TODO: Add example