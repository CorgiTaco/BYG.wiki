# 1.18 Datapacking Guide

## Recommended Programs to install
* [Visual Studio Code](https://code.visualstudio.com/)

## Before Starting 
This tutorial will rely on BYG's `/worldgenexport` command to generate the datapack for the current world for all mod spaces. Once you run this command.

***

## Datapack Structure
The datapack structure is as follows: `datapack/data/namespace(modid)/worldgen/world_gen_object_type`

`world_gen_object_type` may be one of the following:
* `biome`
* `configured_carver`
* `configured_feature`
* `configured_structure_feature`
* `density_function`
* `noise`
* `noise_settings`
* `placed_feature`
* `processor_list`
* `structure_set`
* `template_pool`



![image](https://user-images.githubusercontent.com/66983020/167767424-171a118a-2b18-4407-ab1f-ddcce4948dc6.png)

within each of these directories are configurations for the different types of world gen objects

## `biome` 
Biomes contain the following information in the Minecraft world:
* Carvers - These are the small caves that generate and should not be confused with noise caves. They have both `air` & `liquid` filling blocks.
* Category - The category most related to this biome. Bare in mind Category as of 1.18 has been replaced with biome tags in most places within MC, and is marked for removal in 1.19! Category may be any of the following values:
`none`,
`taiga`,
`extreme_hills`,
`jungle`,
`mesa`,
`plains`,
`savanna`,
`icy`,
`the_end`,
`beach`,
`forest`,
`ocean`,
`desert`,
`river`,
`swamp`,
`mushroom`,
`nether`,
`underground`,
`mountain`.