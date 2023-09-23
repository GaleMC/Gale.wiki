Below is a list of all configuration settings. The configuration for Gale can be found in:
* Global settings: `config/gale-global.yml`
* World settings:
  * defaults in `config/gale-world-defaults.yml`
  * overriding settings for a specific world can be defined in `<world name>/gale-world.yml`

Many settings have a *recommended* value, which is chosen so that it doesn't affect players, but provides good optimization or a valuable benefit.

# Global settings

Global settings can be changed in `config/gale-global.yml`.

* ## `small-optimizations`
  * ### `reduced-intervals`
    * #### `increase-time-statistics`
      The interval, given in ticks, at which to increase the time-related statistics such as total playtime, time since the last death, etc.
\
      Changing this value does not change the speed with which statistics increase from vanilla.

      For example:
      * If this value is set to <code>20</code>, the total playtime in ticks will be increased by 20 every second.
      * If this value is set to <code>100</code>, the total playtime in ticks will be increased by 100 every 5 seconds.<br><br>

      If a value &leq; <code>0</code> is given, it will default to the same as Paper.

      <table>
      <tr><td></td><td><b>Default</b></td><td></td><td></td></tr>
      <tr><td><b>Recommended&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</b></td><td><i>Gale</i></td><td><i>Paper</i></td><td><i>Vanilla</i></td></tr>
      <tr><td><code>100</code></td><td><code>20</code></td><td><code>1</code></td><td><code>1</code></td></tr>
      </table>
      <table>
      <tr><td><b>Values for goals</b></td><td></td></tr>
      <tr><td><i>Optimization</i></td><td><code>100</code></td></tr>
      <tr><td><i>Vanilla behavior</i></td><td>Lower is more like vanilla<br>(<code>20</code> is fine though, <code>1</code> is normally unnecessary)</td></tr>
      </table>

    * #### `update-entity-line-of-sight`
      The interval, given in ticks, at which to update whether one entity is within another entity's line of sight.
\
      If a value &leq; <code>0</code> is given, it will default to the same as Paper.

      <table>
      <tr><td></td><td><b>Default</b></td><td></td><td></td></tr>
      <tr><td><b>Recommended&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</b></td><td><i>Gale</i></td><td><i>Paper</i></td><td><i>Vanilla</i></td></tr>
      <tr><td><code>4</code></td><td><code>4</code></td><td><code>1</code></td><td><code>1</code></td></tr>
      </table>
      <table>
      <tr><td><b>Values for goals</b></td><td></td></tr>
      <tr><td><i>Optimization</i></td><td><code>10</code></td></tr>
      <tr><td><i>Vanilla behavior</i></td><td><code>1</code></td></tr>
      </table>

  * ### `use-xor-shift-random`
    Whether to use a [xor-shift random number generator](http://www.codeproject.com/Articles/9187/A-fast-equivalent-for-System-Random) instead of the Java default.
    * #### `auto-replenish-lootable-refill`
      Whether to use a xor-shift random generator for refilling lootables for the Paper `auto-replenish` feature.
      This does not affect normal Minecraft lootable chests.

      <table>
      <tr><td></td><td><b>Default</b></td><td></td><td></td></tr>
      <tr><td><b>Recommended&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</b></td><td><i>Gale</i></td><td><i>Paper</i></td><td><i>Vanilla</i></td></tr>
      <tr><td><code>true</code></td><td><code>true</code></td><td><code>false</code></td><td>-</td></tr>
      </table>
      <table>
      <tr><td><b>Values for goals</b></td><td></td></tr>
      <tr><td><i>Optimization</i></td><td><code>true</code></td></tr>
      <tr><td><i>Paper behavior</i></td><td>- (players can't notice the difference anyway)</td></tr>
      </table>

    * #### `elytra-firework-speed`
      Whether to use a xor-shift random generator for the speed boost of using a rocket while gliding.

      <table>
      <tr><td></td><td><b>Default</b></td><td></td><td></td></tr>
      <tr><td><b>Recommended&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</b></td><td><i>Gale</i></td><td><i>Paper</i></td><td><i>Vanilla</i></td></tr>
      <tr><td><code>true</code></td><td><code>true</code></td><td><code>false</code></td><td><code>false</code></td></tr>
      </table>
      <table>
      <tr><td><b>Values for goals</b></td><td></td></tr>
      <tr><td><i>Optimization</i></td><td><code>true</code></td></tr>
      <tr><td><i>Vanilla behavior</i></td><td><code>false</code></td></tr>
      </table>

    * #### `entity-wake-up-duration`
      Whether to use a xor-shift random generator for variation in entity activation durations.

      <table>
      <tr><td></td><td><b>Default</b></td><td></td><td></td></tr>
      <tr><td><b>Recommended&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</b></td><td><i>Gale</i></td><td><i>Paper</i></td><td><i>Vanilla</i></td></tr>
      <tr><td><code>true</code></td><td><code>true</code></td><td>-</td><td>-</td></tr>
      </table>
      <table>
      <tr><td><b>Values for goals</b></td><td></td></tr>
      <tr><td><i>Optimization</i></td><td><code>true</code></td></tr>
      </table>

    * #### `generate-tree-with-bukkit-api`
      Whether to use a xor-shift random generator to generate trees with the Bukkit API (`World#generateTree`).

      <table>
      <tr><td></td><td><b>Default</b></td><td></td><td></td></tr>
      <tr><td><b>Recommended&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</b></td><td><i>Gale</i></td><td><i>Paper</i></td><td><i>Vanilla</i></td></tr>
      <tr><td><code>true</code></td><td><code>true</code></td><td><code>false</code></td><td>-</td></tr>
      </table>
      <table>
      <tr><td><b>Values for goals</b></td><td></td></tr>
      <tr><td><i>Optimization</i></td><td><code>true</code></td></tr>
      <tr><td><i>Paper behavior</i></td><td><code>false</code></td></tr>
      </table>

* ## `gameplay-mechanics`
  * ### `enable-book-writing`
    Whether books should be writeable.
\
    If set to false, players with the permission `gale.writebooks` (default: `op`) can still use books.

    <table>
    <tr><td></td><td><b>Default</b></td><td></td><td></td></tr>
    <tr><td><b>Recommended&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</b></td><td><i>Gale</i></td><td><i>Paper</i></td><td><i>Vanilla</i></td></tr>
    <tr><td>-</td><td><code>true</code></td><td><code>true</code></td><td><code>true</code></td></tr>
    </table>
    <table>
    <tr><td><b>Values for goals</b></td><td></td></tr>
    <tr><td><i>Optimization</i></td><td>-</td></tr>
    <tr><td><i>Vanilla behavior</i></td><td><code>true</code></td></tr>
    </table>

* ## `log-to-console`
  Whether to log specific text and events to the console and the log files.
  <table>
  <tr><td></td><td></td><td></td><td><b>Default</b></td><td></td></tr>
  <tr><td><b>Setting</b></td><td><b>Description</b></td><td><b>Recommended&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</b></td><td><i>Gale</i></td><td><i>Paper</i></td></tr>
  <tr><td><code>ignored-advancements</code></td><td>When a player's data is loaded and they have advancements that don't exist anymore</td><td><code>false</code></td><td><code>true</code></td><td><code>true</code></td></tr>
  <tr><td><code>invalid-statistics</code></td><td>When a player's data is loaded and they have statistics that don't exist anymore</td><td><code>false</code></td><td><code>true</code></td><td><code>true</code></td></tr>
  <tr><td><code>legacy-material-initialization</code></td><td>When a very old Bukkit plugins is loaded</td><td><code>false</code></td><td><code>false</code></td><td><code>true</code></td></tr>
  <tr><td><code>null-id-disconnections</code></td><td>When a player did not send a valid profile during login<br>(this usually indicates a hacker is trying to flood your server's joining capacity)</td><td>-</td><td><code>true</code></td><td><code>true</code></td></tr>
  <tr><td><code>player-login-locations</code></td><td>Whether to include a player's coordinates in the join message logged to the console</td><td>-</td><td><code>true</code></td><td><code>true</code></td></tr>
  <tr><td><code>set-block-in-far-chunk</code></td><td>When a player attempts to set a block that is <i>very</i> far away<br>(this usually indicates a hacker is trying to get information about other players' locations)</td><td><code>false</code></td><td><code>true</code></td><td><code>true</code></td></tr>
  <tr><td><code>unrecognized-recipes</code></td><td>When a player's data is loaded and they have recipe book recipes that don't exist anymore</td><td><code>false</code></td><td><code>false</code></td><td><code>true</code></td></tr>
  </table>

  * ### `chat`
    <table>
    <tr><td></td><td></td><td></td><td><b>Default</b></td><td></td></tr>
    <tr><td><b>Setting</b></td><td><b>Description</b></td><td><b>Recommended&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</b></td><td><i>Gale</i></td><td><i>Paper</i></td></tr>
    <tr><td><code>empty-message-warning</code></td><td>When a player sends a message packet that is empty<br>(this is harmless, it usually happens when the player's client is outdated)</td><td><code>false</code></td><td><code>false</code></td><td><code>true</code></td></tr>
    <tr><td><code>expired-message-warning</code></td><td>When a player's message packet has expired<br>(this is harmless, it usually happens when the player's client's chat is a bit out-of-sync)</td><td><code>false</code></td><td><code>false</code></td><td><code>true</code></td></tr>
    <tr><td><code>out-of-order-message-warning</code></td><td>When a player's message packets are out of order<br>(this is harmless, it usually happens when the player's client's chat is a bit out-of-sync)</td><td><code>false</code></td><td><code>false</code></td><td><code>true</code></td></tr>
    <tr><td><code>not-secure-marker</code></td><td>Whether to add a [NOT SECURE] marker in front unsigned chat packets</td><td>-</td><td><code>true</code></td><td><code>true</code></td></tr>
    </table>

  * ### `plugin-library-loader`
    <table>
    <tr><td></td><td></td><td></td><td><b>Default</b></td><td></td></tr>
    <tr><td><b>Setting</b></td><td><b>Description</b></td><td><b>Recommended&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</b></td><td><i>Gale</i></td><td><i>Paper</i></td></tr>
    <tr><td><code>downloads</code></td><td>When the plugin library loader starts downloading libraries</td><td><code>true</code></td><td><code>true</code></td><td><code>true</code></td></tr>
    <tr><td><code>start-load-libraries-for-plugin</code></td><td>When the plugin library loader starts loading libraries for a plugin</td><td><code>true</code></td><td><code>true</code></td><td><code>true</code></td></tr>
    <tr><td><code>library-loaded</code></td><td>When the plugin library loader finished loading a library</td><td><code>true</code></td><td><code>true</code></td><td><code>true</code></td></tr>
    </table>

  * ### `invalid-pool-element-error-log-level`
    The logging level for errors when the server encounters invalid pool elements in world data.
    Invalid pool elements are parts of generated structures (such as mineshafts) that are corrupted or not updated from old versions properly.
    The errors generated by this are huge, and happen often on old servers that have updated across many Minecraft versions.
    The error logs are usually pointless: there is nothing you can do about it.

    The valid values for this setting are `"none"`, `"info"`, `"warn"` and `"error"`.

    <table>
    <tr><td></td><td><b>Default</b></td><td></td><td></td></tr>
    <tr><td><b>Recommended&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</b></td><td><i>Gale</i></td><td><i>Paper</i></td><td><i>Vanilla</i></td></tr>
    <tr><td><code>"none"</code> 🛈</td><td><code>"info"</code></td><td><code>"error"</code></td><td><code>"error"</code></td></tr>
    </table>

    > 🛈 = The default value is `"info"` to prevent any errors going unnoticed by default, but the recommended value is `"none"` because these errors are usually meaningless and unsolvable anyway.

* ## `misc`
  * ### `ignore-null-legacy-structure-data`
    Whether to ignore any legacy structure data, for which the NBT tag parser returns null for some reason.

      * If true, no warning will be given when this happens.
      * If false, an exception will be thrown in the console when this happens.

    <table>
    <tr><td></td><td><b>Default</b></td><td></td><td></td></tr>
    <tr><td><b>Recommended&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</b></td><td><i>Gale</i></td><td><i>Paper</i></td><td><i>Vanilla</i></td></tr>
    <tr><td><code>true</code> 🛈</td><td><code>false</code></td><td><code>false</code></td><td><code>false</code></td></tr>
    </table>
    <table>
    <tr><td><b>Values for goals</b></td><td></td></tr>
    <tr><td><i>Optimization</i></td><td>-</td></tr>
    <tr><td><i>Vanilla behavior</i></td><td><code>false</code></td></tr>
    </table>

    > 🛈 = The default value is `false` to prevent any errors going unnoticed by default, but the recommended value is `true` because these errors are usually meaningless and unsolvable anyway.

  * ### `keepalive`
    * #### `send-multiple`
      Whether to send more frequent keepalive packets than vanilla.

        * If true, a keepalive packet is sent to every client every second, and they are not kicked if they respond to at least one of them within 30 seconds.
        * If false, a keepalive packet is sent to every client every 15 seconds, and they are kicked if they do not respond to it within 30 seconds.

      <table>
      <tr><td></td><td><b>Default</b></td><td></td><td></td></tr>
      <tr><td><b>Recommended&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</b></td><td><i>Gale</i></td><td><i>Paper</i></td><td><i>Vanilla</i></td></tr>
      <tr><td><code>true</code></td><td><code>true</code></td><td><code>false</code></td><td><code>false</code></td></tr>
      </table>
      <table>
      <tr><td><b>Values for goals</b></td><td></td></tr>
      <tr><td><i>Optimization</i></td><td>-</td></tr>
      <tr><td><i>Vanilla behavior</i></td><td>- (this doesn't affect gameplay)</td></tr>
      </table>

  * ### `last-tick-time-in-tps-command`
    * #### `enabled`
      Whether to include the time that the last tick took in the `/tps` command.
      The time that the last tick took only represents that one tick, so it is normally not very useful.

      <table>
      <tr><td></td><td><b>Default</b></td><td></td><td></td></tr>
      <tr><td><b>Recommended&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</b></td><td><i>Gale</i></td><td><i>Paper</i></td><td><i>Vanilla</i></td></tr>
      <tr><td><code>false</code></td><td><code>false</code></td><td><code>false</code></td><td><code>false</code></td></tr>
      </table>
      <table>
      <tr><td><b>Values for goals</b></td><td></td></tr>
      <tr><td><i>Optimization</i></td><td>-</td></tr>
      <tr><td><i>Paper behavior</i></td><td><code>false</code></td></tr>
      </table>

    * #### `add-oversleep`
      Whether to add the oversleep portion of the last tick's time to the `/tps` command.
      This only has any effect if `enabled` above is `true`.

      <table>
      <tr><td></td><td><b>Default</b></td><td></td><td></td></tr>
      <tr><td><b>Recommended&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</b></td><td><i>Gale</i></td><td><i>Paper</i></td><td><i>Vanilla</i></td></tr>
      <tr><td>-</td><td><code>false</code></td><td><code>false</code></td><td><code>false</code></td></tr>
      </table>
      <table>
      <tr><td><b>Values for goals</b></td><td></td></tr>
      <tr><td><i>Optimization</i></td><td>-</td></tr>
      <tr><td><i>Paper behavior</i></td><td>-</td></tr>
      </table>

  * ### `premium-account-slow-login-timeout`
    The maximum time, given in ticks, that a premium account login can take.
\
    If this time is exceeded, the connection is closed.
\
    If a value &leq; <code>0</code> is given, it will default to the same as vanilla, which is currently <code>600</code> ticks (30 seconds).
\
<br>
    <table>
    <tr><td></td><td><b>Default</b></td><td></td><td></td></tr>
    <tr><td><b>Recommended&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</b></td><td><i>Gale</i></td><td><i>Paper</i></td><td><i>Vanilla</i></td></tr>
    <tr><td>-</td><td><code>-1</code></td><td><code>-1</code></td><td><code>-1</code></td></tr>
    </table>
    <table>
    <tr><td><b>Values for goals</b></td><td></td></tr>
    <tr><td><i>Optimization</i></td><td>-</td></tr>
    <tr><td><i>Vanilla behavior</i></td><td><code>-1</code></td></tr>
    </table>

  * ### `verify-chat-order`
    Whether to verify the order of chat messages.

      * If this option is set to <code>true</code>, and a player sends an out-of-order chat packet, they will be kicked.
      * If this option is set to <code>false</code>, no verification will occur, and players will not be kicked.
\
<br>
    <table>
    <tr><td></td><td><b>Default</b></td><td></td><td></td></tr>
    <tr><td><b>Recommended&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</b></td><td><i>Gale</i></td><td><i>Paper</i></td><td><i>Vanilla</i></td></tr>
    <tr><td>-</td><td><code>true</code></td><td><code>true</code></td><td><code>true</code></td></tr>
    </table>
    <table>
    <tr><td><b>Values for goals</b></td><td></td></tr>
    <tr><td><i>Optimization</i></td><td>-</td></tr>
    <tr><td><i>Vanilla behavior</i></td><td><code>true</code></td></tr>
    </table>

  * ### `include-in-timings-report`
    Whether to include certain information in timings (`/timings`) reports.
    * #### `hardware-specs`
      Whether to include hardware specs.
      <table>
      <tr><td></td><td></td><td></td><td><b>Default</b></td><td></td></tr>
      <tr><td><b>Property</b></td><td><b>Description</b></td><td><b>Recommended&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</b></td><td><i>Gale</i></td><td><i>Paper</i></td></tr>
      <tr><td><code>cpu</code></td><td>CPU</td><td><code>true</code></td><td><code>true</code></td><td><code>false</code></td></tr>
      <tr><td><code>disks</code></td><td>Storage</td><td><code>true</code></td><td><code>true</code></td><td><code>false</code></td></tr>
      <tr><td><code>gpus</code></td><td>Graphics cards</td><td><code>true</code></td><td><code>true</code></td><td><code>false</code></td></tr>
      <tr><td><code>memory</code></td><td>RAM</td><td><code>true</code></td><td><code>true</code></td><td><code>false</code></td></tr>
      </table>
    * #### `server-properties`
      Whether to include certain settings from the vanilla `server.properties` configuration file.
      <table>
      <tr><td></td><td></td><td><b>Default</b></td><td></td></tr>
      <tr><td><b>Property</b></td><td><b>Recommended&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</b></td><td><i>Gale</i></td><td><i>Paper</i></td></tr>
      <tr><td><code>data-packs</code></td><td><code>true</code></td><td><code>true</code></td><td><code>false</code></td></tr>
      <tr><td><code>enable-rcon</code></td><td><code>false</code></td><td><code>false</code></td><td><code>false</code></td></tr>
      <tr><td><code>generator-settings</code></td><td><code>true</code></td><td><code>true</code></td><td><code>false</code></td></tr>
      <tr><td><code>level-name</code></td><td>-</td><td><code>false</code></td><td><code>false</code></td></tr>
      <tr><td><code>motd</code></td><td>-</td><td><code>false</code></td><td><code>false</code></td></tr>
      <tr><td><code>query-port</code></td><td><code>false</code></td><td><code>false</code></td><td><code>false</code></td></tr>
      <tr><td><code>rcon-port</code></td><td><code>false</code></td><td><code>false</code></td><td><code>false</code></td></tr>
      <tr><td><code>resource-pack-and-resource-pack-sha1</code></td><td>-</td><td><code>false</code></td><td><code>false</code></td></tr>
      <tr><td><code>resource-pack-prompt</code></td><td>-</td><td><code>false</code></td><td><code>false</code></td></tr>
      <tr><td><code>server-ip</code></td><td>-</td><td><code>false</code></td><td><code>false</code></td></tr>
      <tr><td><code>server-port</code></td><td>-</td><td><code>false</code></td><td><code>false</code></td></tr>
      <tr><td><code>text-filtering-config</code></td><td>-</td><td><code>false</code></td><td><code>false</code></td></tr>
      </table>

# World settings

The default settings for each world can be set in `config/gale-world-defaults.yml`, and overriding these settings for a specific world can be done in `<world name>/gale-world.yml`.

* ## `small-optimizations`
  * ### `save-fireworks`
    Whether fireworks are saved when saving a chunk.
\
    Fireworks can bug out and not detonate, and an automated launcher can very easily fill a chunk.
    If this value is set to `true`, chunk unloads will remove any fireworks, preventing this scenario.

    <table>
    <tr><td></td><td><b>Default</b></td><td></td><td></td></tr>
    <tr><td><b>Recommended&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</b></td><td><i>Gale</i></td><td><i>Paper</i></td><td><i>Vanilla</i></td></tr>
    <tr><td>-<br>(See <i>Optimization</i> below)</td><td><code>true</code></td><td><code>true</code></td><td><code>true</code></td></tr>
    </table>
    <table>
    <tr><td><b>Values for goals</b></td><td></td></tr>
    <tr><td><i>Optimization</i></td><td><ul><li>Normally: - (doesn't matter much)<li>If you expect players to try to break your server: <code>false</code></li></ul></td></tr>
    <tr><td><i>Vanilla behavior</i></td><td><code>true</code></td></tr>
    </table>

  * ### `use-optimized-sheep-offspring-color`
    Whether to use a (much) faster way to choose a color when a new baby sheep is born.
\
    The color chosen is exactly the same as vanilla.
    However, in vanilla, it is possible to change the new color by changing the crafting recipe for combining dyes using a data pack. If this value is set to `true`, any such crafting recipe changes will be ignored.

    <table>
    <tr><td></td><td><b>Default</b></td><td></td><td></td></tr>
    <tr><td><b>Recommended&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</b></td><td><i>Gale</i></td><td><i>Paper</i></td><td><i>Vanilla</i></td></tr>
    <tr><td><code>true</code></td><td><code>true</code></td><td><code>false</code></td><td><code>false</code></td></tr>
    </table>
    <table>
    <tr><td><b>Values for goals</b></td><td></td></tr>
    <tr><td><i>Optimization</i></td><td><code>true</code></td></tr>
    <tr><td><i>Vanilla behavior</i></td><td><code>false</code></td></tr>
    </table>

  * ### `load-chunks`
    Whether to load chunks at certain times.
    * #### `to-spawn-phantoms`
      Whether to load chunks to spawn phantoms.
\
      If this value is set to `false`, when the server attempts to spawn a phantom in an unloaded chunk, nothing happens.

      <table>
      <tr><td></td><td><b>Default</b></td><td></td><td></td></tr>
      <tr><td><b>Recommended&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</b></td><td><i>Gale</i></td><td><i>Paper</i></td><td><i>Vanilla</i></td></tr>
      <tr><td><code>false</code></td><td><code>false</code></td><td><code>true</code></td><td><code>true</code></td></tr>
      </table>
      <table>
      <tr><td><b>Values for goals</b></td><td></td></tr>
      <tr><td><i>Optimization</i></td><td><code>false</code></td></tr>
      <tr><td><i>Vanilla behavior</i></td><td><code>true</code></td></tr>
      </table>

    * #### `to-activate-climbing-entities`
      Whether to load chunks to activate climbing entities.
\
      In Paper, entities, like zombies, that are "climbing" (e.g. going down a ladder) get priority to be activated.
      To check whether an entity is climbing, the block it is in must be checked.
      This can lead to the entire server having to wait for a chunk to load when an entity moves just over the edge.

      If this value is set to `false`, this is prevented: the server will not check the "climbing" priority for entities that are in unloaded chunks.
      This prevents unnecessary server hangs.

      <table>
      <tr><td></td><td><b>Default</b></td><td></td><td></td></tr>
      <tr><td><b>Recommended&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</b></td><td><i>Gale</i></td><td><i>Paper</i></td><td><i>Vanilla</i></td></tr>
      <tr><td><code>false</code></td><td><code>false</code></td><td><code>true</code></td><td>-</td></tr>
      </table>
      <table>
      <tr><td><b>Values for goals</b></td><td></td></tr>
      <tr><td><i>Optimization</i></td><td><code>false</code></td></tr>
      <tr><td><i>Paper behavior</i></td><td><code>true</code></td></tr>
      </table>

  * ### `max-projectile-chunk-loads`
    Settings for loading chunks for projectiles (e.g. when an arrow, trident or ender pearl enters an unloaded chunk).

    * #### `per-tick`
      The maximum number of chunks that can be synchronously loaded by all projectiles in one world in a tick.
\
      If a value &lt; <code>0</code> is given, this setting is disabled: i.e. the number of chunks loaded by projectiles per tick will be unlimited.

      <table>
      <tr><td></td><td><b>Default</b></td><td></td><td></td></tr>
      <tr><td><b>Recommended&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</b></td><td><i>Gale</i></td><td><i>Paper</i></td><td><i>Vanilla</i></td></tr>
      <tr><td><code>10</code></td><td><code>10</code></td><td><code>-1</code></td><td><code>-1</code></td></tr>
      </table>
      <table>
      <tr><td><b>Values for goals</b></td><td></td></tr>
      <tr><td><i>Optimization</i></td><td><code>2</code></td></tr>
      <tr><td><i>Vanilla behavior</i></td><td><code>-1</code></td></tr>
      </table>

    * #### `per-projectile`
      * ##### `max`
        The maximum number of chunks that can be synchronously loaded by a projectile throughout its lifetime.
\
        If a value &lt; <code>0</code> is given, this setting is disabled: i.e. the number of chunks loaded by a projectile will be unlimited.

        <table>
        <tr><td></td><td><b>Default</b></td><td></td><td></td></tr>
        <tr><td><b>Recommended&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</b></td><td><i>Gale</i></td><td><i>Paper</i></td><td><i>Vanilla</i></td></tr>
        <tr><td><code>10</code></td><td><code>10</code></td><td><code>-1</code></td><td><code>-1</code></td></tr>
        </table>
        <table>
        <tr><td><b>Values for goals</b></td><td></td></tr>
        <tr><td><i>Optimization</i></td><td><code>10</code></td></tr>
        <tr><td><i>Vanilla behavior</i></td><td><code>-1</code></td></tr>
        </table>

      * ##### `reset-movement-after-reach-limit`
        Whether to set the planar velocity of projectiles that cross the `max` threshold (described above) to zero, so that they stop attempting to cross chunk boundaries.
\
        This has no effect if `remove-from-world-after-reach-limit` (described below) is true.

        <table>
        <tr><td></td><td><b>Default</b></td><td></td><td></td></tr>
        <tr><td><b>Recommended&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</b></td><td><i>Gale</i></td><td><i>Paper</i></td><td><i>Vanilla</i></td></tr>
        <tr><td>-</td><td><code>false</code></td><td><code>false</code></td><td><code>false</code></td></tr>
        </table>
        <table>
        <tr><td><b>Values for goals</b></td><td></td></tr>
        <tr><td><i>Optimization</i></td><td><code>true</code></td></tr>
        <tr><td><i>Vanilla behavior</i></td><td><code>false</code></td></tr>
        </table>

      * ##### `remove-from-world-after-reach-limit`
        Whether to remove projectiles that cross the `max` threshold (described above) from the world entirely.
\
        Removing projectiles from the world is risky, because this will also affect projectiles such as tridents that are valuable to players, so it is not recommended to set this value to `true` unless you accept that risk.

        <table>
        <tr><td></td><td><b>Default</b></td><td></td><td></td></tr>
        <tr><td><b>Recommended&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</b></td><td><i>Gale</i></td><td><i>Paper</i></td><td><i>Vanilla</i></td></tr>
        <tr><td><code>false</code></td><td><code>false</code></td><td><code>false</code></td><td><code>false</code></td></tr>
        </table>
        <table>
        <tr><td><b>Values for goals</b></td><td></td></tr>
        <tr><td><i>Optimization</i></td><td><code>true</code> in extreme circumstances, but this is risky (see above)</td></tr>
        <tr><td><i>Vanilla behavior</i></td><td><code>false</code></td></tr>
        </table>

  * ### `reduced-intervals`
    * #### `acquire-poi-for-stuck-entity`
      The extra interval (on top of the regular interval), given in ticks, for entities that are stuck (e.g. in a vehicle) to attempt to acquire a POI (such as a villager job block).
\
      If they become unstuck during this time, they will immediately be free to acquire a POI again.
\
      For example, if this value is set to <code>100</code>, stuck entities will try to find a POI every 5 seconds.

      If a value &lt; <code>0</code> is given, it will default to the same as Paper.

      <table>
      <tr><td></td><td><b>Default</b></td><td></td><td></td></tr>
      <tr><td><b>Recommended&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</b></td><td><i>Gale</i></td><td><i>Paper</i></td><td><i>Vanilla</i></td></tr>
      <tr><td><code>60</code></td><td><code>60</code></td><td><code>200</code></td><td><code>0</code></td></tr>
      </table>
      <table>
      <tr><td><b>Values for goals</b></td><td></td></tr>
      <tr><td><i>Optimization</i></td><td><code>200</code></td></tr>
      <tr><td><i>Vanilla behavior</i></td><td><code>0</code></td></tr>
      </table>

    * #### `check-stuck-in-wall`
      The interval, given in ticks, at which to check whether an entity is stuck in a wall, to deal suffocation damage.
\
      Since after dealing damage, there is an interval (this may change in the future, but approximately 1 second) at which entities cannot take repeated damage, delaying the suffocation check by less than 1 second is almost unnoticeable.
\
      For example, if this value is set to <code>10</code>, entities will check whether they are being suffocated every ½ second.

      If a value &leq; <code>0</code> is given, it will default to the same as Paper.

      <table>
      <tr><td></td><td><b>Default</b></td><td></td><td></td></tr>
      <tr><td><b>Recommended&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</b></td><td><i>Gale</i></td><td><i>Paper</i></td><td><i>Vanilla</i></td></tr>
      <tr><td><code>10</code></td><td><code>10</code></td><td><code>1</code></td><td><code>1</code></td></tr>
      </table>
      <table>
      <tr><td><b>Values for goals</b></td><td></td></tr>
      <tr><td><i>Optimization</i></td><td><code>10</code></td></tr>
      <tr><td><i>Vanilla behavior</i></td><td><code>1</code></td></tr>
      </table>

    * #### `villager-item-repickup`
      The minimum delay, given in ticks, for items dropped by villagers to be picked up by (other) entities.<br><br>

      * Prevents villagers picking up farmed items before hoppers do in certain farm designs, that would otherwise be broken by the `check-nearby-item.hopper` setting described below.
      * Reduces lag from villagers continuously throwing many items at each other when their inventories are full.<br><br>

      For example, if this value is set to <code>100</code>, items dropped by villagers can be picked up by entities after 5 seconds.

      If a value &lt; <code>0</code> is given, it will default to the same as vanilla, which is currently <code>10</code> ticks (½ second).

      <table>
      <tr><td></td><td><b>Default</b></td><td></td><td></td></tr>
      <tr><td><b>Recommended&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</b></td><td><i>Gale</i></td><td><i>Paper</i></td><td><i>Vanilla</i></td></tr>
      <tr><td><code>100</code></td><td><code>100</code></td><td><code>-1</code></td><td><code>-1</code></td></tr>
      </table>
      <table>
      <tr><td><b>Values for goals</b></td><td></td></tr>
      <tr><td><i>Optimization</i></td><td><code>100</code></td></tr>
      <tr><td><i>Vanilla behavior</i></td><td><code>-1</code></td></tr>
      </table>

    * #### `check-nearby-item`&nbsp;**.**&nbsp;`hopper`
      Frequency with which hoppers check for items to pick up.
\
      This only affects picking up in-world (e.g. dropped) items, not pulling items from chests or other storage blocks.

      * ##### `interval`
        Frequency, given in ticks, with which hopper blocks check for items to pick up.
\
        For example, if this value is set to <code>20</code>, hoppers will check for items above them every second.

        If a value &leq; <code>0</code> is given, it will default to the same as Paper.

        <table>
        <tr><td></td><td><b>Default</b></td><td></td><td></td></tr>
        <tr><td><b>Recommended&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</b></td><td><i>Gale</i></td><td><i>Paper</i></td><td><i>Vanilla</i></td></tr>
        <tr><td><code>20</code></td><td><code>20</code></td><td><code>1</code></td><td><code>1</code></td></tr>
        </table>
        <table>
        <tr><td><b>Values for goals</b></td><td></td></tr>
        <tr><td><i>Optimization</i></td><td><code>50</code></td></tr>
        <tr><td><i>Vanilla behavior</i></td><td><code>1</code></td></tr>
        </table>

      * ##### `minecart`
        * ###### `interval`
          The same as the `interval` setting above, but for hopper minecarts.

          <table>
          <tr><td></td><td><b>Default</b></td><td></td><td></td></tr>
          <tr><td><b>Recommended&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</b></td><td><i>Gale</i></td><td><i>Paper</i></td><td><i>Vanilla</i></td></tr>
          <tr><td><code>20</code></td><td><code>20</code></td><td><code>1</code></td><td><code>1</code></td></tr>
          </table>
          <table>
          <tr><td><b>Values for goals</b></td><td></td></tr>
          <tr><td><i>Optimization</i></td><td><code>20</code></td></tr>
          <tr><td><i>Vanilla behavior</i></td><td><code>1</code></td></tr>
          </table>

        * ###### `temporary-immunity`
          Hopper minecarts can have temporary immunity from the `interval` setting above.
          While a minecart is immune, it can check for items every tick.
          * ###### `duration`
            The duration, given in ticks, of temporary immunity from the `interval` setting for hopper minecarts.
\
            If a value &leq; <code>0</code> is given, hopper minecarts will never have temporary immunity from the `interval` setting.

            <table>
            <tr><td></td><td><b>Default</b></td><td></td><td></td></tr>
            <tr><td><b>Recommended&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</b></td><td><i>Gale</i></td><td><i>Paper</i></td><td><i>Vanilla</i></td></tr>
            <tr><td><code>100</code></td><td><code>100</code></td><td>-</td><td>-</td></tr>
            </table>
            <table>
            <tr><td><b>Values for goals</b></td><td></td></tr>
            <tr><td><i>Optimization</i></td><td><code>75</code></td></tr>
            <tr><td><i>Vanilla behavior</i></td><td>- (for vanilla behavior, <code>interval</code> must be set to 1)</td></tr>
            </table>

          * ###### `nearby-item-max-age`
            Items with an age (given in ticks) higher than this value will not cause nearby hopper minecarts to become immune from the `interval` setting.
\
            If a value &leq; <code>0</code> is given, it means no minimum age: in other words, all items can give nearby hopper minecarts temporary immunity from the `interval` setting.

            <table>
            <tr><td></td><td><b>Default</b></td><td></td><td></td></tr>
            <tr><td><b>Recommended&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</b></td><td><i>Gale</i></td><td><i>Paper</i></td><td><i>Vanilla</i></td></tr>
            <tr><td><code>1200</code></td><td><code>1200</code></td><td>-</td><td>-</td></tr>
            </table>
            <table>
            <tr><td><b>Values for goals</b></td><td></td></tr>
            <tr><td><i>Optimization</i></td><td><code>600</code></td></tr>
            <tr><td><i>Vanilla behavior</i></td><td>- (for vanilla behavior, <code>interval</code> must be set to 1)</td></tr>
            </table>

          * ###### `check-for-item-near-minecart-interval`
            How often, given in ticks, to check for hopper minecarts near items, to give the minecarts temporary immunity from the `interval` setting.
\
            If a value &leq; <code>0</code> is given, it behaves like `1`.

            <table>
            <tr><td></td><td><b>Default</b></td><td></td><td></td></tr>
            <tr><td><b>Recommended&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</b></td><td><i>Gale</i></td><td><i>Paper</i></td><td><i>Vanilla</i></td></tr>
            <tr><td><code>20</code></td><td><code>20</code></td><td>-</td><td>-</td></tr>
            </table>
            <table>
            <tr><td><b>Values for goals</b></td><td></td></tr>
            <tr><td><i>Optimization</i></td><td><code>20</code></td></tr>
            <tr><td><i>Vanilla behavior</i></td><td>- (for vanilla behavior, <code>interval</code> must be set to 1)</td></tr>
            </table>

          * ###### `check-for-minecart-near-item-while-inactive`
            Whether to check for hopper minecarts near items that are inactive, to give the minecarts temporary immunity from the `interval` setting.

            <table>
            <tr><td></td><td><b>Default</b></td><td></td><td></td></tr>
            <tr><td><b>Recommended&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</b></td><td><i>Gale</i></td><td><i>Paper</i></td><td><i>Vanilla</i></td></tr>
            <tr><td><code>true</code><br>(setting this value to <code>false</code> is strongly not recommended)</td><td><code>true</code></td><td>-</td><td>-</td></tr>
            </table>
            <table>
            <tr><td><b>Values for goals</b></td><td></td></tr>
            <tr><td><i>Optimization</i></td><td><code>true</code></td></tr>
            <tr><td><i>Vanilla behavior</i></td><td>- (for vanilla behavior, <code>interval</code> must be set to 1)</td></tr>
            </table>

          * ###### `max-item-horizontal-distance`
            The maximum horizontal distance a dropped item can be away from a hopper minecart be to give it temporary immunity from the `interval` setting.
\
            If a value &lt; <code>0</code> is given, hopper minecarts will never have temporary immunity from the `interval` setting.

            <table>
            <tr><td></td><td><b>Default</b></td><td></td><td></td></tr>
            <tr><td><b>Recommended&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</b></td><td><i>Gale</i></td><td><i>Paper</i></td><td><i>Vanilla</i></td></tr>
            <tr><td><code>24.0</code><br></td><td><code>24.0</code></td><td>-</td><td>-</td></tr>
            </table>
            <table>
            <tr><td><b>Values for goals</b></td><td></td></tr>
            <tr><td><i>Optimization</i></td><td><code>24.0</code></td></tr>
            <tr><td><i>Vanilla behavior</i></td><td>- (for vanilla behavior, <code>interval</code> must be set to 1)</td></tr>
            </table>

          * ###### `max-item-vertical-distance`
            Same as `max-item-horizontal-distance`, but this is the maximum distance vertically.

            <table>
            <tr><td></td><td><b>Default</b></td><td></td><td></td></tr>
            <tr><td><b>Recommended&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</b></td><td><i>Gale</i></td><td><i>Paper</i></td><td><i>Vanilla</i></td></tr>
            <tr><td><code>4.0</code><br></td><td><code>4.0</code></td><td>-</td><td>-</td></tr>
            </table>
            <table>
            <tr><td><b>Values for goals</b></td><td></td></tr>
            <tr><td><i>Optimization</i></td><td><code>4.0</code></td></tr>
            <tr><td><i>Vanilla behavior</i></td><td>- (for vanilla behavior, <code>interval</code> must be set to 1)</td></tr>
            </table>

* ## `gameplay-mechanics`
  * ### `arrow-movement-resets-despawn-counter`
    Whether the despawn counter of arrows will restart when the arrow starts falling (e.g. when the block it is stuck in gets broken).

    <table>
    <tr><td></td><td><b>Default</b></td><td></td><td></td></tr>
    <tr><td><b>Recommended&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</b></td><td><i>Gale</i></td><td><i>Paper</i></td><td><i>Vanilla</i></td></tr>
    <tr><td>-<br></td><td><code>true</code></td><td><code>true</code></td><td><code>true</code></td></tr>
    </table>
    <table>
    <tr><td><b>Values for goals</b></td><td></td></tr>
    <tr><td><i>Optimization</i></td><td><code>false</code></td></tr>
    <tr><td><i>Vanilla behavior</i></td><td><code>true</code></td></tr>
    </table>

  * ### `entities-can-random-stroll-into-non-ticking-chunks`
    Whether entities that are wandering around randomly can also pathfind into non-ticking chunks.

    <table>
    <tr><td></td><td><b>Default</b></td><td></td><td></td></tr>
    <tr><td><b>Recommended&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</b></td><td><i>Gale</i></td><td><i>Paper</i></td><td><i>Vanilla</i></td></tr>
    <tr><td>-<br></td><td><code>true</code></td><td><code>true</code></td><td><code>true</code></td></tr>
    </table>
    <table>
    <tr><td><b>Values for goals</b></td><td></td></tr>
    <tr><td><i>Optimization</i></td><td>-</td></tr>
    <tr><td><i>Vanilla behavior</i></td><td><code>true</code></td></tr>
    </table>

  * ### `entity-wake-up-duration-ratio-standard-deviation`
    If this value is set to any value > `0`, waking up inactive entities happens spread over time, instead of many entities at once.
    This makes entities feel and behave more natural.
\
    This setting is the [coefficient of variation](https://en.wikipedia.org/wiki/Coefficient_of_variation), or `σ / μ` (the ratio of the standard deviation to the mean) of the inactivity duration.

    In other words, this setting is the value `σ`, so that the regular inactivity duration will be multiplied by a factor <code>normal_distribution(μ = 1, σ)</code>.
\
    If a value &leq; <code>0</code> is given, variable entity wake-up is disabled.

    <table>
    <tr><td></td><td><b>Default</b></td><td></td><td></td></tr>
    <tr><td><b>Recommended&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</b></td><td><i>Gale</i></td><td><i>Paper</i></td><td><i>Vanilla</i></td></tr>
    <tr><td><code>0.2</code><br></td><td><code>0.2</code></td><td><code>0.0</code></td><td>-</td></tr>
    </table>
    <table>
    <tr><td><b>Values for goals</b></td><td></td></tr>
    <tr><td><i>Optimization</i></td><td>-</td></tr>
    <tr><td><i>Paper behavior</i></td><td><code>0.0</code></td></tr>
    </table>

  * ### `hide-flames-on-entities-with-fire-resistance`
    Whether to hide visual flames for entities that are on fire, but also have the Fire Resistance potion effect.

    <table>
    <tr><td></td><td><b>Default</b></td><td></td><td></td></tr>
    <tr><td><b>Recommended&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</b></td><td><i>Gale</i></td><td><i>Paper</i></td><td><i>Vanilla</i></td></tr>
    <tr><td>-<br></td><td><code>false</code></td><td><code>false</code></td><td><code>false</code></td></tr>
    </table>
    <table>
    <tr><td><b>Values for goals</b></td><td></td></tr>
    <tr><td><i>Optimization</i></td><td>-</td></tr>
    <tr><td><i>Vanilla behavior</i></td><td><code>false</code></td></tr>
    </table>

  * ### `player-max-interaction-distance`
    The maximum distance for blocks with which a player can interact with left- or right-clicking.
\
    Increasing this value makes the game more playable for players with bad connections, as sometimes a bad connection can lead to the server rejecting block breaks or placements due to desynchronization of the player's position.

    However, increasing this value also makes it possible for players with a hacked client to reach further than normal.
\
    If a value &leq; <code>0</code> is given, it will default to the same as vanilla, which is currently <code>6.0</code>.
    <table>
    <tr><td></td><td><b>Default</b></td><td></td><td></td></tr>
    <tr><td><b>Recommended&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</b></td><td><i>Gale</i></td><td><i>Paper</i></td><td><i>Vanilla</i></td></tr>
    <tr><td>-<br></td><td><code>-1.0</code></td><td><code>-1.0</code></td><td><code>-1.0</code></td></tr>
    </table>
    <table>
    <tr><td><b>Values for goals</b></td><td></td></tr>
    <tr><td><i>Optimization</i></td><td>-</td></tr>
    <tr><td><i>Vanilla behavior</i></td><td><code>-1.0</code></td></tr>
    </table>

  * ### `try-respawn-ender-dragon-after-end-crystal-place`
    Whether to attempt to respawn the ender dragon after an end crystal has been placed in one of the right positions on the fountain.

    <table>
    <tr><td></td><td><b>Default</b></td><td></td><td></td></tr>
    <tr><td><b>Recommended&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</b></td><td><i>Gale</i></td><td><i>Paper</i></td><td><i>Vanilla</i></td></tr>
    <tr><td>-<br></td><td><code>true</code></td><td><code>true</code></td><td><code>true</code></td></tr>
    </table>
    <table>
    <tr><td><b>Values for goals</b></td><td></td></tr>
    <tr><td><i>Optimization</i></td><td>-</td></tr>
    <tr><td><i>Vanilla behavior</i></td><td><code>true</code></td></tr>
    </table>

  * ### `fixes`
    * #### `sand-duping`
      Whether to fix sand duping.

      <table>
      <tr><td></td><td><b>Default</b></td><td></td><td></td></tr>
      <tr><td><b>Recommended&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</b></td><td><i>Gale</i></td><td><i>Paper</i></td><td><i>Vanilla</i></td></tr>
      <tr><td>-<br></td><td><code>true</code></td><td><code>true</code></td><td><code>false</code></td></tr>
      </table>
      <table>
      <tr><td><b>Values for goals</b></td><td></td></tr>
      <tr><td><i>Optimization</i></td><td>-</td></tr>
      <tr><td><i>Vanilla behavior</i></td><td><code>false</code></td></tr>
      </table>

    * #### `tripwire-duping`
      Whether to fix tripwire duping.

      <table>
      <tr><td></td><td><b>Default</b></td><td></td><td></td></tr>
      <tr><td><b>Recommended&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</b></td><td><i>Gale</i></td><td><i>Paper</i></td><td><i>Vanilla</i></td></tr>
      <tr><td>-<br></td><td><code>true</code></td><td><code>true</code></td><td><code>false</code></td></tr>
      </table>
      <table>
      <tr><td><b>Values for goals</b></td><td></td></tr>
      <tr><td><i>Optimization</i></td><td>-</td></tr>
      <tr><td><i>Vanilla behavior</i></td><td><code>false</code></td></tr>
      </table>

    * #### `broadcast-crit-animations-as-the-entity-being-critted`
      Whether to broadcast crit animations as the entity being critted.
\
      This does not affect where the crit animation is shown: it is always shown on the entity being critted.
      However, normally (if this setting is set to `false`), the crit animation is broadcast as the player doing the crit, meaning anyone who cannot see the player cannot see the crit.

      If this setting is set to `true`, the crit animation is broadcast as the entity being hit, meaning anyone that can see the entity can see the crit.

      <table>
      <tr><td></td><td><b>Default</b></td><td></td><td></td></tr>
      <tr><td><b>Recommended&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</b></td><td><i>Gale</i></td><td><i>Paper</i></td><td><i>Vanilla</i></td></tr>
      <tr><td>-<br></td><td><code>false</code></td><td><code>false</code></td><td><code>false</code></td></tr>
      </table>
      <table>
      <tr><td><b>Values for goals</b></td><td></td></tr>
      <tr><td><i>Optimization</i></td><td>-</td></tr>
      <tr><td><i>Vanilla behavior</i></td><td><code>false</code></td></tr>
      </table>

    * #### `check-can-change-dimensions-before-use-end-gateway`
      Whether to check if entities can change dimensions when they use an end gateway.
\
      Note that setting this to `true` means that vehicles (like boats or horses) and passengers of vehicles can no longer use end gateways.

      <table>
      <tr><td></td><td><b>Default</b></td><td></td><td></td></tr>
      <tr><td><b>Recommended&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</b></td><td><i>Gale</i></td><td><i>Paper</i></td><td><i>Vanilla</i></td></tr>
      <tr><td>-<br></td><td><code>false</code></td><td><code>false</code></td><td><code>false</code></td></tr>
      </table>
      <table>
      <tr><td><b>Values for goals</b></td><td></td></tr>
      <tr><td><i>Optimization</i></td><td>-</td></tr>
      <tr><td><i>Vanilla behavior</i></td><td><code>false</code></td></tr>
      </table>

    * #### `keep-mooshroom-rotation-after-shearing`
      Whether to make mooshrooms keep their rotation after being sheared (fixes part of [MC-88967](https://bugs.mojang.com/browse/MC-88967)).

      <table>
      <tr><td></td><td><b>Default</b></td><td></td><td></td></tr>
      <tr><td><b>Recommended&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</b></td><td><i>Gale</i></td><td><i>Paper</i></td><td><i>Vanilla</i></td></tr>
      <tr><td>-<br></td><td><code>true</code></td><td><code>false</code></td><td><code>false</code></td></tr>
      </table>
      <table>
      <tr><td><b>Values for goals</b></td><td></td></tr>
      <tr><td><i>Optimization</i></td><td>-</td></tr>
      <tr><td><i>Vanilla behavior</i></td><td><code>false</code></td></tr>
      </table>

    * #### `mc-`...
      Whether to fix some Minecraft bugs/inconsistencies.

      <table>
      <tr><td></td><td></td><td><b>Default</b></td><td></td></tr>
      <tr><td><b>Property</b></td><td><b>Recommended&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</b></td><td><i>Gale</i></td><td><i>Paper</i></td><td><i>Vanilla</i></td></tr>
      <tr><td><a href="https://bugs.mojang.com/browse/MC-31819"><code>mc-31819</code></a></td><td><code>true</code></td><td><code>true</code></td><td><code>false</code></td><td><code>false</code></td></tr>
      <tr><td><a href="https://bugs.mojang.com/browse/MC-110386"><code>mc-110386</code></a></td><td><code>true</code></td><td><code>true</code></td><td><code>false</code></td><td><code>false</code></td></tr>
      <tr><td><a href="https://bugs.mojang.com/browse/MC-121706"><code>mc-121706</code></a></td><td><code>true</code></td><td><code>false</code></td><td><code>false</code></td><td><code>false</code></td></tr>
      <tr><td><a href="https://bugs.mojang.com/browse/MC-238526"><code>mc-238526</code></a></td><td>-</td><td><code>false</code></td><td><code>false</code></td><td><code>false</code></td></tr>
      </table>

  * ### `technical`
    * #### `load-portal-destination-chunk-before-entity-teleport`
      Whether to fully load chunks before teleporting an entity, when an entity enters a portal.

      This forces the entire server to wait for the chunk to be loaded.

      <table>
      <tr><td></td><td><b>Default</b></td><td></td><td></td></tr>
      <tr><td><b>Recommended&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</b></td><td><i>Gale</i></td><td><i>Paper</i></td><td><i>Vanilla</i></td></tr>
      <tr><td><code>false</code><br></td><td><code>false</code></td><td><code>false</code></td><td><code>false</code></td></tr>
      </table>
      <table>
      <tr><td><b>Values for goals</b></td><td></td></tr>
      <tr><td><i>Optimization</i></td><td><code>false</code></td></tr>
      <tr><td><i>Vanilla behavior</i></td><td><code>false</code></td></tr>
      </table>

<sub>© Gale 2023</sub>