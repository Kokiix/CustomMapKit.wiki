### Custom Spawners

TLDR; `NetworkObjects` are really fragile and you need to copy the exact one from the kit (or at least its metadata) to use for custom spawners.

I have no idea if FishNet can work for mods (I don't think so?), but my current setup of the map kit doesn't use any of its editor features at all. As of writing, thankfully the only prefab in the map kit with a `NetworkObject` is the item spawner. 

Normally when building a game with FishNet, FishNet editor features will write some hidden properties into each particular `NetworkObject` component (which can be seen in the text data of the prefab/scene). In this case, the `NetworkObject` on the spawner NEEDS to know that there is (or will be) an `ItemSpawner` component on the same object that inherits from `NetworkBehavior`. A new `NetworkObject` component created without FishNet editor features will not have this data, and will cause the `ItemBehavior`'s `NetworkBehavior` to become null.