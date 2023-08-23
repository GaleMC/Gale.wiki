Below is a list of all configuration settings. The configuration for Gale can be found in:
* Global settings: `config/gale-global.yml`
* World settings:
  * defaults in `config/gale-world-defaults.yml`
  * overriding settings for a specific world can be defined in `<world name>/gale-world.yml`

# Global settings

Global settings can be changed in `config/gale-global.yml`.

* ## `small-optimizations`
  * ### `reduced-intervals`
    * #### `increase-time-statistics`
      The interval, given in ticks, at which to increase the time-related statistics such as total playtime, time since the last death, etc.
\
      Changing this value does not change the speed with which statistics increase from vanilla.
\
      For example:
      * If this value is set to 20, the total playtime in ticks will be increased by 20 every second.
      * If this value is set to 100, the total playtime in ticks will be increased by 100 every 5 seconds.

      If a value <= 0 is given, it will be set the same as Paper.
\
      *Default*: 100 (every 5 seconds)
      *Recommended*: 100
      *Paper*: 1
      *Vanilla*: 1
  * ### `use-xor-shift-random`
    Whether to use a [xor-shift random number generator](http://www.codeproject.com/Articles/9187/A-fast-equivalent-for-System-Random) instead of the Java default.
    * #### `lootable-refill`
      Whether to use a xor-shift random generator for refilling lootables for the Paper `auto-replenish` feature.
      This does not affect normal Minecraft lootable chests.
\
      *Default*: false
      *Optimized*: 100
      *Paper*: false
      *Vanilla*: false
    

# World settings

The default settings for each world can be set in `config/gale-world-defaults.yml`, and overriding these settings for a specific world can be done in `<world name>/gale-world.yml`.

