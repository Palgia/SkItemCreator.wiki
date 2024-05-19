# How to create my item

It's pretty simple.

1. Create a .yml file in plugins/SkItemCreator/items (_example: myitem.yml_)  
2. Set the options you want to use in your .yml file and do /skic reload [filename] (_example: /skic reload myitem_)  
3. Done!

You can find a lot of examples in the default configs.

# Type of item
Defines the type of your item.
```yaml
type: DIAMOND_SWORD
```

If you have ItemsAdder enabled, you can use this to get and item from this plugin.
```yaml
itemsadder-type: "iasurvival:ruby"
```
Item type must always be placed in quotes when using ItemsAdder type.

# Custom name
```yaml
name: "&aMy item"
```
This value supports hex colors.
```yaml
name: "<#f60e57>My item"
```

# Lore
You can use default colors or hex colors.
```yaml
lore:
  - "&fline 1"
  - "<#f60e57>line 2"
```

# Save NBT (Only blocks)
If your item is a block, you can save the NBT of your item when placed. It means that when a player break the block,
the item with the full original nbt (lore, name etc.) will drop.

**Warning: Saving NBT in blocks is not natively supported by Minecraft. So please avoid using blocks that can be
  changed by physics or other things, such as grass, ice... Or disable it by yourself.**  
**Note: Blocks which have this setting enabled can't be pushed by pistons. Explosions are supported.**

```yaml
save-nbt: true
```

# Self drop (Only blocks)
If your item is a block and has ```save-nbt: true```, you can define if the block should drop itself or not when broken.

```yaml
self-drop: true
```

# Skull skin (Only player heads)
If your item's type is a PLAYER_HEAD, you can define its custom skin
```yaml
skull-skin: eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvM2VmMGZjMTk5ZmVkMjNiMDdjZjFhMGVmYWRmNTY0N2UwNGQxNzVjNWQ3ZjMxNjdjNjhkZDBhNmJkNjIzMDdiMCJ9fX0=
```

# Custom model
Set your item's custom model data. Useful if you use your own server resource pack without using ItemsAdder, Oraxen etc.
```yaml
custom-model: 23
```

# Dye (Only dyeable items)
Colors the item with RGB data
```
dye: 251,55,251
```

# Trim (Only armors)
Applies trim to the item (only works if the item is a piece of armor)
``` yaml
trim:
  material: gold
  pattern: silence
```

# Potion color (Only potions)
Define a custom color for your item if it's a potion. Must be HEX, without #
``` yaml
potion-color: "1d1d21"
```
# Potion effects (Only potions)
Define effects for your potion, with the pattern <effect>:<duration>:<amplifier>
``` yaml
potion-effects:
  - "resistance:1000:2"
  - "regeneration:1000:2"
  - "speed:1000:2"
```

# Attributes
Define any attributes by using <attribute>:<slot>:<amount>
```yaml
attributes:
  - generic.attack_damage:mainhand:150
```

# NBT Tags
Set custom nbt tags
```yaml
custom-tags:
  - mytag:10
  - myanothertag:YAY
```
Text and numbers are automatically detected. Thus, writing "mytag:10" will consider 10 as an integer, for example.   

# Item flags
Set item flags (All flags here: https://skripthub.net/docs/?id=10829)
```yaml
item-flags:
  - hide enchants
```

# Rarity
You can define the item's rarity. All rarities can be configured in config.yml
```yaml
rarity: legendary
```

# Item category
You can store your object in a category of objects to differentiate it from others.    
Useful for creating class objects, talismans etc.  

**This feature is only useful when using the API**

```yaml
item-category: TALISMANS
```
```yaml
item-category: CROSSBOWS
```
etc.

# RPG stats
**You need SkRPG installed to use this!**

You can set a predefined or random statistic amount.
```
stats:
  - strength:10~20
  - speed:8
```
In this example, speed stat will always be 8. But strength can be set between 10 and 20.   
Be careful, obtaining the item with **/skic get** or from the **/skic gui** menu always gives a fixed amount. Random statistics are only effective with the **API** or the command **/skic randomgen <item>**  

# Enchants (Vanilla or Advanced)
Set vanilla enchants with "enchants" following the pattern <enchant>:<level>
```yaml
enchants:
  - EFFICIENCY:10
  - UNBREAKING:10
```

You can use AdvancedEnchantment with "advanced-enchants".
```yaml
advanced-enchants:
  - "enderslayer:5"
```

# Disable behaviors
You can disable certain behaviors of an item to restrict its utility (for example, prevent an item from being consumed or placed).  
```yaml
disabled-behaviors:
  - CONSUME
```

All behaviors below:
| Behavior   | Description                       |
|-----------|-----------------------------|
|CONSUME|Prevents the item from being consumed|
|DAMAGE|Prevents the item from dealing damage|
|DROP|Prevents the item from being dropped|
|INVENTORY-CLICK|Prevents the item from being moved in inventory|
|WEAR|Prevents the item from being weared|
|PLACE|Prevents the item from being placed (useful for skulls or blocks)|
|BREAK|Prevents the item from breaking blocks (useful for tools)|
|LEFT-CLICK|Prevents all left-click actions with this item|
|RIGHT-CLICK|Prevents all right-click actions with this item|

# Conditions
Allows setting conditions for using the item.
```yaml
conditions:
  has-permission:
    value: rank.admin
```

More informations in the item conditions page.

# Disable default layout
A default layout for all items can be defined in config.yml   
If you don't want the layout to be applied on an item, you can set this to **false**. (default to true)
```yaml
use-layout: false
```

# Execute skript code
You can execute some skript code directly in the item's file to avoid creating an .sk file.
```yaml
skript-effects:
  cooleffect1:
    #All events: BREAK_BLOCK, DROP, ITEM_BREAK, RIGHT_CLICK, LEFT_CLICK, PLACE, KILL, DAMAGE
    event: BREAK_BLOCK
    #You can cancel events with 'cancel event' line (Does not work if event is not cancellable)
    effects:
      #- cancel event
      - apply haste 2 to player for 5 seconds replacing the existing effect
      - broadcast "&a%player% has a very good pickaxe ! :)"
```

You can set a chance of triggering the effect from 0 to 100, using ```chance``` option.

```yaml
skript-effects:
  cooleffect1:
    #Chance of 50%
    chance: 50
    #All events: BREAK, BREAK_BLOCK, DROP, ITEM_BREAK, RIGHT_CLICK, LEFT_CLICK, PLACE, KILL, DAMAGE, DRAG_AND_DROP
    event: BREAK_BLOCK
    #You can cancel events with 'cancel event' line (Does not work if event is not cancellable)
    effects:
      #- cancel event
      - apply haste 2 to player for 5 seconds replacing the existing effect
      - broadcast "&a%player% has a very good pickaxe ! :)"
```
## Event placeholders

Skript effects features placeholders that let's you interact with event-values.

```yaml
skript-effects:
  firedamage:
    #All events: BREAK, BREAK_BLOCK, DROP, ITEM_BREAK, RIGHT_CLICK, LEFT_CLICK, PLACE, KILL, DAMAGE, DRAG_AND_DROP
    event: DAMAGE
    #You can cancel events with 'cancel event' line (Does not work if event is not cancellable)
    effects:
      - ignite {victim} for 10 seconds
```

**List of placeholders:** {clicked-item}, {victim}, {attacker}, {event-block}, {clicked-entity}, {clicked-block}, {event-item}, {clicked-slot}  

# Custom durability
Allows setting a custom durability on the item. The display of the durability can be changed in the config.yml file.  
```yaml
custom-durability: 100
```

You can also define the events that cause a decrease in durability. The default events are BREAK and DAMAGE if this section is not specified.  
```yaml
damage-durability-events:
  - BREAK
  - DAMAGE
```

Available events are BREAK and DAMAGE. Use the API to decrease the durability of an item outside of these two events.

# Cast MythicMobs skills
You can cast a skill using this section. 
**Mana** only works if **SkRPG** is installed.
```yaml
mythic-skills:
  #Casts the spell verycoolspell on righ-click.
  CoolSkill:
    mana-cost: 30
    cooldown: 12 seconds
    #All events: BREAK, BREAK_BLOCK, DROP, ITEM_BREAK, RIGHT_CLICK, LEFT_CLICK, PLACE, KILL, DAMAGE, DRAG_AND_DROP
    event: RIGHT_CLICK
```

In this example, the skill "CoolSkill" will be casted when right-clicking, using 30 mana, with a 12 seconds cooldown.   
**All events**: BREAK_BLOCK, DROP, ITEM_BREAK, RIGHT_CLICK, LEFT_CLICK, PLACE, KILL, DAMAGE

You can set a chance of triggering the skill from 0 to 100, using ```chance``` option.

```yaml
mythic-skills:
  #Casts the spell verycoolspell on righ-click.
  CoolSkill:
    #Chance of 30%
    chance: 30
    mana-cost: 30
    cooldown: 12 seconds
    #All events: BREAK_BLOCK, DROP, ITEM_BREAK, RIGHT_CLICK, LEFT_CLICK, PLACE, KILL, DAMAGE
    event: RIGHT_CLICK
```