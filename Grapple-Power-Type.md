# Grapple Power Type
```originsplus:grapple```: Allows the player to use a grappling hook for movement. (Works like **Hypixel**'s grapple)

Fields:
- ```cooldown```: ```int``` - *How many seconds should the player wait before being able to grapple again.*
- ```sound_on_thrown```: ```string``` - *The sound that should play when the player throws a grapple.*
   - Ex: ```minecraft:entity.fishing_bobber.throw``` 
- ```sound_on_retract```: ```string``` - *The sound that should play when the player retracts the grapple.*
   - Ex: ```minecraft:entity.fishing_bobber.retract```
- ```strength```: ```double``` - *Controls how fast the grapple is thrown from the player.*
- ```hud_render```: [HUD Render](https://github.com/apace100/origins-fabric/wiki/Hud-Render) - *The information used to display the cooldown bar near the toolbar*
- ```key```: [Key](https://github.com/apace100/origins-fabric/wiki/Key) - *The key that activates/retracts the grapple hook.*