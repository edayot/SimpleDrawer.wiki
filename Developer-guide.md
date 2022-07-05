# Simpledrawer IO calls

You are a datapacker and want to interact with drawers? This guide is made for you.
Be sure to use it even if you an advanced datapacker because the IO functionality will not change in the future, only how it work internally.


## Insert items into a drawer

 
First search the drawer item using the drawer block (ensure to find the good drawer item because there is maybe multiple drawer item in one block and only one drawer block per block)
```mcfunction
#function namespace:search
tag @e[type=glow_item_frame,tag=simpledrawer.drawer.block,distance=..1,limit=1] add namespace.example
scoreboard players operation #test_id simpledrawer.math = @e[tag=namespace.example] simpledrawer.id
execute as @e[type=minecraft:glow_item_frame,tag=simpledrawer.drawer.item,distance=..1] if score @s simpledrawer.id = #test_id simpledrawer.math run function namespace:found
tag @e[tag=namespace.example] remove namespace.example
```

Then the drawer item tries to input the item
```mcfunction
#function namespace:found
data remove storage simpledrawer:io input
data modify storage simpledrawer:io input set from <a Item NBT>
function simpledrawer:drawer/working/input
execute if score #success simpledrawer.io matches 1 run function namespace:fill
execute if score #success simpledrawer.io matches 0 run function namespace:not_fill
```

Ensure to modify the item where `storage simpledrawer:io input` come from, you can :
- Take the Item NBT `storage simpledrawer:io output` that what remains after the fill
- Use the item modifier `simpledrawer:set_count_output`
- Take the score `#count_output simpledrawer.io` that what remains in term of count after the fill


## Extract items from the drawer

Same thing as input : 
```mcfunction
#function namespace:search2
tag @e[type=glow_item_frame,tag=simpledrawer.drawer.block,distance=..1,limit=1] add namespace.example
scoreboard players operation #test_id simpledrawer.math = @e[tag=namespace.example] simpledrawer.id
execute as @e[type=minecraft:glow_item_frame,tag=simpledrawer.drawer.item,distance=..1] if score @s simpledrawer.id = #test_id simpledrawer.math run function namespace:found2
tag @e[tag=namespace.example] remove namespace.example
```

Then the drawer item tries to output the number of item.
```mcfunction
#function namespace:found2
scoreboard players set #count simpledrawer.io 0
scoreboard players set #count simpledrawer.io <The number that you want to output>
function simpledrawer:drawer/working/output
execute if score #success simpledrawer.io matches 1 run function namespace:unfill
execute if score #success simpledrawer.io matches 0 run function namespace:not_unfill
```
How to use after :
- This method will extract the number of items, if it can't then you get the max that the drawer has.
- If you want to test the NBT before extracting, you can copy `èntity @s Item.tag.simpledrawer.Item`

The output item will be in `storage simpledrawer:io output`



## I make a item that store Items and don't want them in a drawer because there is a too long nbt

In the function tag #simpledrawer:disabled_input you can add :

```mcfunction
execute if score #good_item simpledrawer.math matches 1 if data storage simpledrawer:io input{<a simple nbt check>} run scoreboard players set #good_item simpledrawer.math 0
```


