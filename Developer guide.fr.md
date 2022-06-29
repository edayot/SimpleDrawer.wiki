# Interface IO de Simpledrawer 

Tu es un datapacker et tu veux interagir avec les drawer ? Ce guide est fait pour toi.
Assure toi de l'utiliser, même si tu es un datapacker avancé car les fonctionnalités de l'interface IO ne vont pas changer dans le future$, seulement comment cela marche à l'intérieur.


## Insérer des items dans un drawer

 
D'abord recherche le drawer item en utilisant le drawer block (cela assure de chercher le bon, en effet sur un même bloc il peut y avoir plusieurs drawer item, mais il n'y a qu'un seul drawer block par bloc)
```mcfunction
#function namespace:search
tag @e[type=glow_item_frame,tag=simpledrawer.drawer.block,distance=..1,limit=1] add namespace.example
scoreboard players operation #test_id simpledrawer.math = @e[tag=namespace.example] simpledrawer.id
execute as @e[type=minecraft:glow_item_frame,tag=simpledrawer.drawer.item,distance=..1] if score @s simpledrawer.id = #test_id simpledrawer.math run function namespace:found
tag @e[tag=namespace.example] remove namespace.example
```

Ensuite le drawer essaye de mettre l'item
```mcfunction
#function namespace:found
data modify storage simpledrawer:io input set from <a Item NBT>
function simpledrawer:drawer/working/input
execute if score #success simpledrawer.io matches 1 run function namespace:fill
execute if score #success simpledrawer.io matches 0 run function namespace:not_fill
```

Assures-toi que l'item `storage simpledrawer:io input` vient soit modifié, tu peux :
- Prendre l'item `storage simpledrawer:io output`, c'est ce qu'il reste après le remplissage
- Utiliser l'item modifier `simpledrawer:set_count_output`
- Prendre le score `#count_output simpledrawer.io` c'est le reste en quantité après le remplissage


## Prendre les items du drawer

La même chose que pour insérer : 
```mcfunction
#function namespace:search2
tag @e[type=glow_item_frame,tag=simpledrawer.drawer.block,distance=..1,limit=1] add namespace.example
scoreboard players operation #test_id simpledrawer.math = @e[tag=namespace.example] simpledrawer.id
execute as @e[type=minecraft:glow_item_frame,tag=simpledrawer.drawer.item,distance=..1] if score @s simpledrawer.id = #test_id simpledrawer.math run function namespace:found2
tag @e[tag=namespace.example] remove namespace.example
```

Ensuite le drawer item essaye de prendre le nombre d'item.
```mcfunction
#function namespace:found2

scoreboard players set #count simpledrawer.io <Le nombre que tu veux enlever>
function simpledrawer:drawer/working/output
execute if score #success simpledrawer.io matches 1 run function namespace:unfill
execute if score #success simpledrawer.io matches 0 run function namespace:not_unfill
```
Comment utiliser la fonction:
- cette méthode va essayer de prendre le nombre d'items, si cela ne peut pas cela prendra le maximum que le drawer a.
- Si tu veux tester l'item avant de le prendre, tu peux copier `èntity @s Item.tag.simpledrawer. Item`

L'item pris sera dans : `storage simpledrawer:io output`



## Je fais un item qui stocke des items, et je ne veux pas qu'il aille dans le drawer car cela fait des NBT trop long

Dans le function tag #simpledrawer:disabled_input tu ajoutes :

```mcfunction
execute if score #good_item simpledrawer.math matches 1 if data storage simpledrawer:io input{<a simple nbt check>} run scoreboard players set #good_item simpledrawer.math 0
```



