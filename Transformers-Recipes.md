Steam Transformers implementation was inspired by Molecular Transformer from Advanced Solar Panels
But instead of using tons of energy, steam transformers uses steam as a power source and has several inputs which gives us better playground for various recipes. As for the late game and early game. As these machines has nothing with IRL machines, i decided to put recipes to separate config. So players can tweak recipes as they want. No crafttweaker needed.

config location: config/NCS_transformer_recipes.cfg

Sample content:



    S:fluid_transformer <

        steam;ethene;lava;glowstone=pyrotheum*2000

        steam;ethanol;fluorite_water;lapis=cryotheum*2000

        steam;low_quality_steam;null;null=low_pressure_steam*2000

        steam;lead;glowstone*144;null=gold*288

        steam;iron*144;coal*432;null=steel*144

        steam*125;water;lava;null=obsidian

        steam*125;water;null;null=preheated_water

     >

    S:transformer <

        ingotSteel;itemSilicon;stone;null;high_pressure_steam*250=oreBoron*2

        ingotLead;gemEmerald;stone;null;high_pressure_steam*250=oreUranium

     >

     //liquid fuel must go at 5 position


Syntax is simple. All ingredients are separated by ";"

If you need to define stack size or liquid amount, add `*QTY` after ingredient name. 
E.g. `oreBoron*2` or `opencomputers:material:7*5` or `low_quality_steam*500`

Liquids has 1000mb amount by default.

