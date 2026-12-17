# LarroxUtilsAPI

Small helper classes for Spigot and Paper plugins, built against the Spigot API 1.21.6.

Maven coordinates: `dev.larrox:LarroxUtilsAPI:1.0.2`

| Class | What it does |
|:------|:-------------|
| `ChatUtil` | Color codes, messages, titles, subtitles and actionbar |
| `ConfigManager` | Loads, saves and reloads a named `.yml` file from the plugin folder |
| `ItemBuilder` | Builds an `ItemStack` with name, lore, enchantments, flags and skull owner |
| `TaskUtil` | Schedules tasks by days, hours, minutes, seconds and ticks. Returns the `BukkitTask` so it can be cancelled |
| `Logger` | `info`, `warn` and `error` to the console |
| `PlayerUtil`, `SkullUtil`, `HashMapUtil` | Small helpers for player checks, skull owners and maps |

## Example

```java
TaskUtil tasks = new TaskUtil(plugin);

// Run once after 3 seconds, and keep the handle to cancel it
BukkitTask task = tasks.runLater(() -> ChatUtil.send(player, "&aDone"), 0, 0, 0, 3, 0);
task.cancel();
```
