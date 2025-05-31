## Parameters Overview

Here is a summary of common parameters used with `/prism lookup`, `/prism rollback`, `/prism restore`, and `/prism preview`. For a comprehensive list and their aliases, use `/prism params`.

* **Player (`p:<player_name>`)**: Filters by one or more player names.
    * Example: `p:Steve`, `p:Alex,Herobrine`
* **Action (`a:<action_name>`)**: Filters by the type of action.
    * Example: `a:block-break`, `a:container-access`, `a:player-death`
    * Common actions include: `block-break`, `block-place`, `item-insert`, `item-remove`, `chest-access`, `sign-text`, `player-chat`, `player-command`, `player-death`, `player-kill`, `entity-spawn`, `entity-kill`, `explosion`, `burn`, `lava-flow`, `water-flow`, `tree-grow`, `worldedit` (if WorldEdit bridge is enabled), and many more depending on configured handlers.
* **Radius (`r:<value>`)**: Defines the area of effect or search.
    * Numerical: `r:10` (10-block radius)
    * WorldEdit: `r:we` or `r:area` (uses current WorldEdit selection)
    * Global: `r:global` (entire world specified or current world)
* **Time (`t:<duration>`, `since:<duration>`)**: Specifies a time range relative to the present.
    * Format: `##y##mo##w##d##h##m##s` (e.g., `t:5m`, `t:2h30m`, `t:1d12h`)
* **Before (`before:<duration>`)**: Filters for events that occurred before a certain time ago.
    * Example: `before:7d` (events older than 7 days)
* **World (`w:<world_name>`)**: Filters by world name.
    * Example: `w:world_the_end`, `w:all` (for all worlds, if supported by the specific command)
* **Block (`bl:<block_type>`)**: Filters by block ID or material name.
    * Example: `bl:diamond_ore`, `bl:minecraft:chest`, `bl:56`
* **Entity (`e:<entity_type>`)**: Filters by entity type.
    * Example: `e:creeper`, `e:villager`
* **Keyword (`k:<text>`)**: Searches for specific text within logged data (e.g., chat, commands, sign text).
    * Example: `k:"secret base"`, `k:admin`
* **Coordinates (`coords:x,y,z`)**: Specifies a central point for radius-based searches.
    * Example: `coords:100,64,-250`
* **Data ID (`id:<record_id>`)**: Targets a specific Prism record ID, usually for very precise operations.
    * Example: `id:1234567`
* **Flags (`-f` or specific flags like `-extended`)**: Modifiers for command behavior.
    * `-extended`: Provides more detailed output for lookups.
    * `-noblock`: May exclude block-specific data from results.
    * (Other flags can exist based on registered `FlagParameter` handlers.)