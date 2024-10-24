Welcome to the Electricity wiki!

# About

This mod aims to add semi realistic electricity to Vintage Story, based on early 20th century tech. 
So, no fancy solar panels or atom reactor for you today!

# Blocks
TBD

# Mechanics
TBD

# Tech Tree
```mermaid
---
title: Tech Tree
---
flowchart TD
    RecipeGridLightBulb[
        RecipeGridLamp
        <hr>Ingriedients:
        - Clear Quartz
        - Sand
        <hr>Recipe: 
        <img src="https://wiki.vintagestory.at/images/thumb/4/44/Crafting_GUI.png/174px-Crafting_GUI.png"/>
    ]

    MetalPlate[Metal Plate]
    LightBulb[Light Bulb]

    RecipeGridLamp[
        RecipeGridLamp
        <hr>Ingriedients:
        - Metal Plate
        - Light Bulb
        <hr>Recipe: 
        <img src="https://wiki.vintagestory.at/images/thumb/4/44/Crafting_GUI.png/174px-Crafting_GUI.png"/>
    ]
    RecipeGridLightBulb --> LightBulb
    MetalPlate --> RecipeGridLamp
    LightBulb --> RecipeGridLamp
    RecipeGridLamp --> Lamp
```
