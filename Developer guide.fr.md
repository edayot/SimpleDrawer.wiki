# Appels d'entrées-sorties pour SimpleDrawer

Vous êtes un datapacker et vous voulez interagir avec les drawers ? Ce guide est fait pour vous. Soyez sûr de l'utiliser même si vous êtes un datapacker avancé car la fonctionnalité IO ne changera pas dans le futur, seulement la façon dont elle fonctionne en interne.

## Insérer des éléments dans un drawer

Recherchez d'abord l'élément du drawer en utilisant le bloc drawer (assurez-vous de trouver le bon élément de drawer car il peut y avoir plusieurs éléments de drawer dans un bloc et seulement un bloc drawer par bloc).

```mcfunction
#function namespace:search
data remove storage simpledrawer:io input
data modify storage simpledrawer:io input set from <a Item NBT>
tag @e[type=glow_item_frame,tag=simpledrawer.drawer.block,distance=..1,limit=1] add namespace.example
execute as @e[tag=namespace.example] run function simpledrawer:drawer/working/input_block
tag @e[tag=namespace.example] remove namespace.example
```

Assurez-vous de modifier l'élément d'où provient `storage simpledrawer:io input`, vous pouvez :

- Prendre l'item NBT `storage simpledrawer:io output` que ce qui reste après le remplissage.
- Prendre le score `#count_output simpledrawer:io` dis combien d'items il reste par rapport à l'input
- Utiliser le modificateur d'item `simpledrawer:set_count_output` change le Count à #count_output
- Le score ``#count_insert simpledrawer.io`` dis combien d'items on été mis dans le drawer
- Utiliser le modificateur d'item ``simpledrawer:remove_count_output`` pour enlever #count_insert d'items

Note :

- Le score `#nothing_changed simpledrawer.io` indique qu'il y a une correspondance d'item réussie mais que rien n'a changé (peut être utilisé avec une entrée Count:0 pour tester si c'est le bon item dans le drawer).
- Si l'objet ne semble pas entrer dans le drawer, vérifiez la fonction tag : `#simpledrawer:disabled_input`

## Extraire les objets du drawer

Même chose que pour l'entrée :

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

Ensuite, l'élément du drawer essaie de sortir le nombre d'éléments.

Comment utiliser après :

- Cette méthode va extraire le nombre d'items, si elle ne peut pas le faire, vous obtenez le maximum que le drawer possède.
- Si vous voulez tester le NBT avant d'extraire, vous pouvez essayer d'entrer un élément avec un compte de 0.

L'élément en sortie sera dans le `stockage simpledrawer:io output`, si vous avez seulement besoin du compte, il est dans `#count_output simpledrawer.io`.

## Je crée un item qui stocke des items et je ne veux pas qu'ils soient dans un drawer parce qu'il y a un trop long nbt.

Dans le fonction tag #simpledrawer:disabled_input vous pouvez ajouter :

```mcfunction
execute if score #good_item simpledrawer.math matches 1 if data storage simpledrawer:io input{<a simple nbt check>} run scoreboard players set #good_item simpledrawer.math 0
```
