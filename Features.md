All included features are listed below.\
Features originating from other projects are carefully verified and updated as part of Gale.

<ul>
  <!--<li>
    <i>Branding</i><br>
    Server identifies as Gale, with appropriate branding in console, watchdog, and version output.
  </li>-->
  <!--<li>
    <i>Configuration</i><br>
    Gale configuration files.
  </li>-->
  <li>
    <i>Allocate zero or one block destruction packets</i> (original by <a href="https://github.com/vytskalt">vytskalt</a>)<br>
    <sub><sup>Leaf: <code>Reduce-block-destruction-packet-allocations.patch</code></sup></sub>
  </li>
  <li>
    <i>Cache Identifier toString and hashCode</i> (original by <a href="https://github.com/OverwriteMC">OverwriteMC</a>)<br>
    Lazily cache <code>Identifier</code> <code>toString()</code> and <code>hashCode()</code>.<br>
    <sub><sup>Leaf: <code>Cache-identifier-toString-and-hash.patch</code></sup></sub>
  </li>
  <li>
    <i>Cache world generator sea level</i> (original by <a href="https://github.com/jaskarth">jaskarth</a>)<br>
    This method is potentially called for every block in the chunk,
    so this will save a lot of registry lookups.<br>
    <sub><sup>Leaf: <code>Cache-world-generator-sea-level.patch</code></sup></sub>
  </li>
  <li>
    <i>Check targeting range before getting visibility</i> (original by <a href="https://github.com/PaulBGD">PaulBGD</a>)<br>
    Check targeting range before computing visibility distance,
    because the latter is more expensive.<br>
    <sub><sup>Leaf: <code>Check-targeting-range-before-getting-visibility.patch</code></sup></sub>
  </li>
  <li>
    <i>Check type before distance when testing targets</i> (original by <a href="https://github.com/Taiyou06">Taiyou</a>)<br>
    Check type before computing distance, because the latter is more expensive.<br>
    <sub><sup>Leaf: part of <code>Optimize-SetLookAndInteract-and-NearestVisibleLiving.patch</code></sup></sub>
  </li>
  <li>
    <i>Delay canSee check in entity collisions</i><br>
    Perform other checks before <code>canSee</code>,
    because the latter is more expensive.<br>
    <sub><sup>Leaf: <code>Reduce-canSee-work.patch</code></sup></sub>
  </li>
  <li>
    <i>Don't iterate over empty tick effect collections</i> ((original by <a href="https://github.com/hayanesuru">hayanesuru</a>)<br>
    <sub><sup>Leaf: part of <code>optimize-tickEffects.patch</code></sup></sub>
  </li>
  <li>
    <i>Event-driven</i><br>
    Update (and keep cached) values or take certain actions
    when the underlying conditions change, instead of calculating the value
    or considering the action every time it is requested.
    <ul>
      <li>
        <i>Entity#playerPassengerCount</i>
      </li>
      <li>
        <i>Mob#isLeashed</i>
      </li>
      <li>
        <i>Mob#isPersistent</i>
      </li>
      <li>
        <i>Mob#mustDespawnBecauseOfPeacefulDifficulty</i>
      </li>
      <li>
        <i>Mob#requiresCustomPersistence</i>
      </li>
      <li>
        <i>Mob#shouldDespawnInPeaceful</i>
      </li>
    </ul>
  </li>
  <li>
    <i>Inline player UUID comparison</i>
  </li>
  <li>
    <i>Initialize sensing with low capacity</i><br>
    Most mobs only ever target at most 1 entity (typically a nearby player or a mob farm bait entity)<br>
    so we create their sensing cache with an initial capacity of 2 instead of 16.<br>
    <sub><sup>Leaf: <code>Initialize-line-of-sight-cache-with-low-capacity.patch</code></sup></sub>
  </li>
  <li>
    <i>Local code optimization</i><br>
    Make small, localized procedures faster.
    <ul>
      <li>
        <i>DedicatedServer#getScaledTrackingDistance</i> (original by <a href="https://github.com/hayanesuru">hayanesuru</a>)<br>
        <sub><sup>Leaf: <code>Optimize-getScaledTrackingDistance.patch</code></sup></sub>
      </li>
      <li>
        <i>EntityBasedExplosionDamageCalculator#getBlockExplosionResistance (reduce allocations)</i> (original by <a href="https://github.com/2No2Name">2No2Name</a>)<br>
        <sub><sup>Leaf: <code>Reduce-lambda-and-Optional-allocation-in-EntityBased.patch</code></sup></sub>
      </li>
      <li>
        <i>EntityGetter#getNearestPlayer</i> (original by <a href="https://github.com/Taiyou06">Taiyou</a>)<br>
        <sub><sup>Leaf: <code>Slightly-optimise-getNearestPlayer.patch</code></sup></sub>
      </li>
      <li>
        <i>GateBehavior#tickOrStop (remove stream)</i> (original by <a href="https://github.com/Taiyou06">Taiyou</a>)<br>
        <sub><sup>Leaf: <code>Remove-stream-in-GateBehavior.patch</code></sup></sub>
      </li>
      <li>
        <i>LevelChunk#getBlockStateFinal</i>(original by <a href="https://github.com/hayanesuru">hayanesuru</a>)<br>
        <sub><sup>Leaf: <code>optimize-LevelChunk-getBlockStateFinal.patch</code></sup></sub>
      </li>
      <li>
        <i>MobEffectUtil#getDigSpeedAmplification</i> (original by <a href="https://github.com/Taiyou06">Taiyou</a>)<br>
        <sub><sup>Leaf: <code>Optimise-MobEffectUtil-getDigSpeedAmplification.patch</code></sup></sub>
      </li>
      <li>
        <i>MobSensor#checkForMobsNearby (remove stream)</i> (original by <a href="https://github.com/Taiyou06">Taiyou</a>)<br>
        <sub><sup>Leaf: <code>Remove-stream-in-MobSensor.patch</code></sup></sub>
      </li>
      <li>
        <i>PatchedDataComponentMap#equals</i> (original by <a href="https://github.com/HaHaWTH">HaHaWTH</a>)<br>
        <sub><sup>Leaf: <code>Optimize-PatchedDataComponentMap-equals.patch</code></sup></sub>
      </li>
    </ul>
  </li>
  <li>
    <i>Minimize size of packed dirty synched entity data item list</i> (original by <a href="https://github.com/hayanesuru">hayanesuru</a>)<br>
    <sub><sup>Leaf: <code>Optimize-SynchedEntityData-packDirty.patch</code></sup></sub>
  </li>
  <li>
    <i>Only update frozen ticks if changed</i> (original by <a href="https://github.com/hayanesuru">hayanesuru</a>)<br>
    <sub><sup>Leaf: <code>Only-update-frozen-ticks-if-changed.patch</code></sup></sub>
  </li>
  <li>
    <i>Optimize entity data serializer list</i><br>
    Make <code>EntityDataSerializers#SERIALIZERS</code> a simple list
    and store the index in each <code>EntityDataSerializer</code> directly.
  </li>
  <li>
    <i>Optimize global block state palette</i><br>
    Store the index in <code>Block#BLOCK_STATE_REGISTRY</code> in each <code>BlockState</code> directly.
  </li>
  <li>
    <i>Optimize matching item checks</i><br>
    <sub><sup>Leaf: <code>Optimize-matching-item-checks.patch</code></sup></sub>
  </li>
  <li>
    <i>Optimize pushable selector</i> (original by <a href="https://github.com/OverwriteMC">OverwriteMC</a>)<br>
    Avoid duplicated <code>Bukkit#isPushable</code> check, already checked inside the <code>Bukkit#canCollideWithBukkit</code>.<br>
    <sub><sup>Leaf: <code>Optimize-pushable-selector.patch</code></sup></sub>
  </li>
  <li>
    <i>Optimize registry values</i><br>
    Optimize registry value to id conversion, and optimize maps that use registry values as keys.
  </li>
  <li>
    <i>Optimize tag checks</i><br>
    Store the tags for each registry value in an efficient data structure.
  </li>
  <li>
    <i>Pre-compute</i>
    Pre-compute values instead of repeatedly computing them whenever needed.
    <ul>
      <li>
        <i>Enchantment#matchingSlot</i><br>
        <sub><sup>Leaf: replaces <code>Remove-stream-in-matchingSlot.patch</code></sup></sub>
      </li>
    </ul>
  </li>
  <li>
    <i>Pre-compute biome fiddle table</i> (original by <a href="https://github.com/hayanesuru">hayanesuru</a>)<br>
    <sub><sup>Leaf: part of <code>cache-biome-for-mob-spawning-and-advancements.patch</code></sup></sub>
  </li>
  <li>
    <i>Pre-compute block state predicates</i> (original by <a href="https://github.com/hayanesuru">hayanesuru</a>)<br>
    Pre-computes some commonly tested predicates on <code>BlockBehaviour</code>.<br>
    Leaf:
    <ul>
      <li>part of <code>Cache-block-state-tags.patch</code></li>
      <li><code>optimize-canHoldAnyFluid.patch</code></li>
      <li>part of <code>optimize-getOnPos.patch</code></li>
      <li><code>optimize-isStateClimbable.patch</code></li>
    </ul>
  </li>
  <li>
    <i>Predict Halloween</i><br>
    Pre-compute the epoch milliseconds for Halloween, for faster comparison.<br>
    <sub><sup>Leaf: <code>Predict-Halloween.patch</code></sup></sub>
  </li>
  <li>
    <i>Quick NearestVisibleLivingEntities entity iteration</i> (original by <a href="https://github.com/Taiyou06">Taiyou</a>)<br>
    <sub><sup>Leaf: part of <code>Optimize-SetLookAndInteract-and-NearestVisibleLiving.patch</code></sup></sub>
  </li>
  <li>
    <i>Reduce RandomSource instances</i> (original by <a href="https://github.com/foss-mc">foss-mc</a>)<br>
    Re-use <code>RandomSource</code> instances where it doesn't affect game mechanics.<br>
    <sub><sup>Leaf: <code>Reduce-RandomSource-instances.patch</code></sup></sub>
  </li>
  <li>
    <i>Minimize evaluation work</i><br>
    Minimize the total time cost of evaluations by re-ordering them from cheap to expensive,
    or delaying conditionally needed calculations until it is certain their result is required.
    <ul>
      <li>
        <i>RespawnAnchorBlock#explode</i> (original by <a href="https://github.com/Dreeam-qwq">Dreeam</a>)<br>
        Compute <code>inWater</code> as late as possible.<br>
        <sub><sup>Leaf: part of <code>Optimize-respawn-anchor-explosion.patch</code></sup></sub>
      </li>
    </ul>
  </li>
  <li>
    <i>Replace division by multiplication</i> (original by <a href="https://github.com/2No2Name">2No2Name</a>)<br>
    Multiplication is faster than division in every environment.<br>
    <sub><sup>Leaf: <code>Replace-division-by-multiplication-in-CubePointRange.patch</code></sup></sub>
  </li>
  <li>
    <i>Skip Bukkit callEvent early if no listeners</i> (original by <a href="https://github.com/lilingfengdev">lilingfengdev</a>)<br>
    <sub><sup>Leaf: <code>Skip-event-if-no-listeners.patch</code></sup></sub>
  </li>
  <li>
    <i>Skip client-side code</i><br>
    Do not perform actions server-side if the result is only used client-side.
    <ul>
      <li>
        <i>Leashable#getLeashHolder</i> (original by <a href="https://github.com/wling-art">MrlingXD</a>)<br>
        <sub><sup>Leaf: <code>Optimize-getLeashHolder.patch</code></sup></sub>
      </li>
    </ul>
  </li>
  <li>
    <i>Skip cloning advancement criteria</i> (original by <a href="https://github.com/etil2jz">etil2jz</a>)<br>
    <sub><sup>Leaf: <code>Skip-cloning-advancement-criteria.patch</code></sup></sub>
  </li>
  <li>
    <i>Skip enderman teleport if requires main thread chunk load</i> (original by <a href="https://github.com/PaulBGD">PaulBGD</a>)<br>
    <sub><sup>Leaf: <code>Reduce-enderman-teleport-chunk-lookups.patch</code></sup></sub>
  </li>
  <li>
    <i>Skip entity move if movement is zero</i> (original by <a href="https://github.com/ishland">ishland</a>)<br>
    Run a simplified version of <code>Entity#move()</code> if the movement delta is zero.<br>
    <sub><sup>Leaf: <code>Skip-entity-move-if-movement-is-zero.patch</code></sup></sub>
  </li>
  <li>
    <i>Skip negligible planar movement multiplication</i><br>
    Skip calling <code>Entity#getBlockSpeedFactor()</code> from <code>Entity#move()</code>
    when planar delta movement is negligible (within 1.0E-6 threshold).<br>
    <sub><sup>Leaf: <code>Skip-negligible-planar-movement-multiplication.patch</code></sup></sub>
  </li>
  <li>
    <i>Skip PlayerCommandSendEvent if no listeners</i> (original by <a href="https://github.com/billygalbreath">BillyGalbreath</a>)<br>
    <sub><sup>Leaf: <code>Skip-PlayerCommandSendEvent-if-there-are-no-listener.patch</code></sup></sub>
  </li>
  <li>
    <i>Skip canSee self check for chunk map player update</i> (original by <a href="https://github.com/MrPowerGamerBR">MrPowerGamerBR</a>)<br>
    Skip the self check in <code>CraftPlayer#canSee</code> if called from <code>ChunkMap#updatePlayer</code>,
    as it is checked already at that point.<br>
    <sub><sup>Leaf: <code>SparklyPaper-Optimize-canSee-checks.patch</code></sup></sub>
  </li>
  <li>
    <i>Sort tryAddFrost checks</i> (original by <a href="https://github.com/2No2Name">2No2Name</a>)<br>
    Sort the checks in <code>LivingEntity#tryAddFrost()</code>
    in ascending order of cost.<br>
    <sub><sup>Leaf: <code>Check-frozen-ticks-before-landing-block.patch</code></sup></sub>
  </li>
  <li>
    <i>Store canSee in a fast-access format</i><br>
    Complement the map that backs <code>canSee</code>
    by a packed boolean array for fast operations.
  </li>
  <li>
    <i>Store despawn ranges in enum map</i> (original by <a href="https://github.com/hayanesuru">hayanesuru</a>)<br>
    <sub><sup>Leaf: part of <code>optimize-despawn.patch</code></sup></sub>
  </li>
  <li>
    <i>Store mob counts in an array</i> (original by <a href="https://github.com/ishland">ishland</a>)<br>
    <sub><sup>Leaf: <code>Store-mob-counts-in-an-array.patch</code></sup></sub>
  </li>
  <li>
    <i>Store seenBy in a fast-access format</i><br>
    Replace the <code>seenBy</code> set by a list (for fast iteration)
    and packed boolean array (for fast contains checks).
  </li>
  <li>
    <i>Faster implementation for subclass</i><br>
    Override a superclass method with a faster implementation
    specific to the subclass.
    <ul>
      <li>
        <i>LevelChunk#getBlockStateFinal</i>(original by <a href="https://github.com/hayanesuru">hayanesuru</a>)<br>
        <sub><sup>Leaf: part of <code>optimize-LevelChunk-getBlockStateFinal.patch</code></sup></sub>
      </li>
    </ul>
  </li>
  <li>
    <i>Update boss bar within tick</i> (original by <a href="https://github.com/jellysquid3">jellysquid3</a>)<br>
    Performs boss bar update code at most once per tick during <code>tick()</code>,
    instead of every time <code>updateBossbar()</code> is called.
    <br>
    <sub><sup>Leaf: <code>Update-boss-bar-within-tick.patch</code></sup></sub>
  </li>
  <li>
    <i>Use fastutil collections</i><br>
    Use <code>it.unimi.dsi.fastutil</code> collections
    instead of other (such as <code>java.util</code>) collections.<br>
    <sub><sup>Leaf: <code>Replace-throttle-tracker-map-with-optimized-collecti.patch</code></sup></sub>
  </li>
  <li>
    <i>Use linked collections</i><br>
    Use linked data structures for collections that are frequently iterated over.<br>
    <sub><sup>Leaf: <code>Use-linked-map-for-entity-trackers.patch</code></sup></sub>
  </li>
</ul>
