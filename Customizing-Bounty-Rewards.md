Customizing bounty objectives is quite easy. All you need to do it edit `config/bountiful/rewards.json`.

### A Typical Entry
Here is an example of a typical reward entry:
```json
{
  "content": "minecraft:gold_ingot",
  "unitWorth": 900,
  "weight": 100
}
```
Here is a description of each key:
* `content` - A string describing the reward. For rewards, this will always be an item.
  * For these items, the syntax is `modid:itemid`. If it contains metadata, use `modid:itemid:meta`
    * Examples: `minecraft:iron_axe`, `minecraft:stick`
* `unitWorth` - The total "worth" of a single one of this item. Used for finding appropriate rewards for a given bounty.
* `weight` - This is an arbitrary number that determines how often, relatively, this reward will be picked compared to another. Rewards with higher weights will be picked more often.

Optional keys (NOTE: **v2.2+**!):
* `stages` - If you are using GameStages, this is a list of stages that are required for this reward to start showing up in bounties on bounty boards. 
* `nbt_data` - This determines any additional NBT data that is present on the reward item. If any quotation marks are present in this data, you must escape them by putting a '\' before each quotation mark. 
  * Note: If there is no NBT data associated with this objective, do not include this key at all. 