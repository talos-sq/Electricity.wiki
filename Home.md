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
    RecipeGridLightBulb["
        RecipeLightBulb
        <hr>Ingriedients:
        - Clear Quartz
        - Sand
    "]

    MetalPlate[Metal Plate]
    LightBulb[Light Bulb]

    RecipeGridLamp["
        RecipeGridLamp
        <hr>Ingriedients:
        - Metal Plate
        - Light Bulb
    "]
    RecipeGridLightBulb --> LightBulb
    MetalPlate --> RecipeGridLamp
    LightBulb --> RecipeGridLamp
    RecipeGridLamp --> Lamp
```
