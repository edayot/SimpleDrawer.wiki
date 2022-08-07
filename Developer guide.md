# Simpledrawer IO calls

You are a datapacker and want to interact with drawers? This guide is made for you.
Be sure to use it even if you an advanced datapacker because the IO functionality will not change in the future, only how it work internally.


## Insert items into a drawer

 
First search the drawer item using the drawer block (ensure to find the good drawer item because there is maybe multiple drawer item in one block and only one drawer block per block)


```mcfunction
#function namespace:search
data remove storage simpledrawer:io input
data modify storage simpledrawer:io input set from <a Item NBT>
tag @e[type=glow_item_frame,tag=simpledrawer.drawer.block,distance=..1,limit=1] add namespace.example
execute as @e[tag=namespace.example] run function simpledrawer:drawer/working/input_block
tag @e[tag=namespace.example] remove namespace.example
```

Ensure to modify the item where ``storage simpledrawer:io input`` come from, you can :
- Take the Item NBT ``storage simpledrawer:io output`` that what remains after the fill
- Take the score ``#count_output simpledrawer.io`` that what remains in term of count after the fill
- Use the item modifier ``simpledrawer:set_count_output`` to set to #count_output
- The score ``#count_insert simpledrawer.io`` to know how many items as been insert in the drawer
- Use the item modifier ``simpledrawer:remove_count_output`` to remove #count_insert

Note : 
- The score ``#nothing_changed simpledrawer.io`` indicate that there is a success item match but nothing changed (can be use with a Count:0 input to test if it's the good item in the drawer) 
- If the item does seems to enter in the drawer check the function tag : ``#simpledrawer:disabled_input``





## Extract items from the drawer

Same thing as input : 
```mcfunction
#function namespace:search2
tag @e[type=glow_item_frame,tag=simpledrawer.drawer.block,distance=..1,limit=1] add namespace.example
scoreboard players set #count simpledrawer.io 0
scoreboard players set #count simpledrawer.io <The number that you want to output>
function simpledrawer:drawer/working/output_block
execute if score #success simpledrawer.io matches 1 run function namespace:unfill
execute if score #success simpledrawer.io matches 0 run function namespace:not_unfill
tag @e[tag=namespace.example] remove namespace.example
```

Then the drawer item tries to output the number of item.

How to use after :
- This method will extract the number of items, if it can't then you get the max that the drawer has.
- If you want to test the NBT before extracting, you can try input a item with a 0 Count

The output item will be in ``storage simpledrawer:io output``, i you only need the count it's in ``#count_output simpledrawer.io``



## I make a item that store Items and don't want them in a drawer because there is a too long nbt

In the function tag #simpledrawer:disabled_input you can add :

```mcfunction
execute if score #good_item simpledrawer.math matches 1 if data storage simpledrawer:io input{<a simple nbt check>} run scoreboard players set #good_item simpledrawer.math 0
```


