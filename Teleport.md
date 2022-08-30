# Teleport

This event is used to detect teleports through ender pearls or chorus fruits. <br>
The event can be cancelled to prevent the teleportation.

```js
onEvent("morejs.player.start_trading", (event) => {
    /**
     * `event.entity`: Entity that is teleported
     * `event.type`: Type of the teleport. Either "ender_pearl" or "chorus_fruit"
     * `event.x`: X coordinate of the teleport. Can be set.
     * `event.y`: Y coordinate of the teleport. Can be set.
     * `event.z`: Z coordinate of the teleport. Can be set.
     */
});
```
