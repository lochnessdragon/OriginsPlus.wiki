# Modify Behavior
```originsplus:modify_behavior```: Changes the behavior of mobs towards the player.

**Fields**:
- ```behavior```: ```string``` - *One of hostile, neutral, or passive. Modifies other entities' behavior towards the player. Hostile mobs will attack as soon as they see the player. (Or run away, depending on what they can do) Neutral mobs will wait to attack the player until the player attacks them. Passive mobs will never attack the player.*
- ```entities```: ```[string]``` - *An array of entity ids that this power will affect. (Note: This behavior might not work on all mobs, particularly modded ones. If you would like to see a specific mod's mobs implemented, please create an [issue](https://github.com/lochnessdragon/OriginsPlus/issues).)*