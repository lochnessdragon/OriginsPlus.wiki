# Modify Block Drops Power Type
```originsplus:modify_block_drops``` Allows customizing how many items a block will generate when it drops. The name is a bit of a misnomer. The power doesn't actually change what types of items the block will drop, just how many of those items it will drop.

**Fields:**
- ```chance```: ```float``` - *The chance that the player will get extra blocks (higher is better. between ```0.0``` and ```1.0```)*
- ```extra_rolls```: ```float``` - *The number of extra items that the block will drop given the above chance test succeeds.*
- ```block_condition```: [Block Condition](https://github.com/apace100/origins-fabric/wiki/Block-Condition) - *Controls which blocks this power affects.*