# Install

It is recommended to use a launcher such as curse forge or modrith to do this for you. As both will download any requirements and do the setup work for you. Making the process seamless and without stress.

However manual install can still be done. For those new to this it is recommend to google a guide or watch a video. As the following is a high level step list each with their own requirements. Make sure to only use trusted and official sites. 

0) Figure out which Minecraft and Mod version you wish to install. Say for example Minecraft 1.12 and ICBM v6.x.x
1) (if not installed already) Download and Install Java for the version (java 8 for 1.12)
2) (if not installed already) Download and Install [Minecraft](https://www.minecraft.net/en-us/download) for the version supported. 
3) (if not installed already) Download and Install [Forge](https://files.minecraftforge.net/net/minecraftforge/forge/) for the same version 
4) Download ICBM for the matching version
5) (optional) Download a supporting mod for power and crafting resources such as [Mekanism](https://www.curseforge.com/minecraft/mc-mods/mekanism)
6) (optional) Download a supporting mod such as JEI for recipe help
7) Place ICBM and other mods into your minecraft install's `mods` folder.

***

# Launcher setup

Before starting make sure you have a supporting mod for power and crafting. ICBM team recommends [Mekanism](https://www.curseforge.com/minecraft/mc-mods/mekanism) and has tuned some of our recipes to match. If you are not use to mekanism we recommend their tutorials first. https://wiki.aidancbrady.com/wiki/Main_Page

As for launcher setup it is important to understand the launcher isn't a single block. It is a connection of different blocks working together. This concept is known as emergent multiblock, sometimes also called dynamic multiblock. Most setups will have a launch pad to hold the missile, connector blocks to relay power & data, and a controller to send commands from users.

Rest of the tutorial will show you how to setup and fire a missile. Recipes will not be shown as mods like JEI can provide this insight.


## Basics

[Launchers](https://github.com/BuiltBrokenModding/ICBM-Classic/wiki/Launchers) are comprised of 3 main blocks [launch pad](https://github.com/BuiltBrokenModding/ICBM-Classic/wiki/Launcher-Pad), connector, and controller. With the pad acting as the storage and firing point. Connector a way to supply power, data, and resources. Controller as the firing solution planner and trigger.

Additionally some supporting blocks may be required depending on your modpack. Primarily power is needed unless disabled in the config. This is often supplied via wires or direct connection of a generator block. For purpose of this tutorial we will use Mekanism power cables. 

Optionally resource pipes or hoppers can be used to feed reloads. For this we will use hoppers but recommend a more performance friendly solution.

### Launch Pad

Often called Launcher Base, this is the simplest way to store a missile for firing. Functionality of the block is strait forward. It is full block with no special collision rules. Allowing for placement on any surface or embedded into the ground. 

![launcher pad demo in a concrete launch area. With an example of a missile loaded and others in different placements](https://github.com/user-attachments/assets/83f6d4dd-93fd-4632-8084-23269fed50e1)

The side with an opening allows for insertion of a missile. Either via interactive click or automation such as pipes/hoppers.

![launcher with hopper and mekanism creative bin. Showing automation potential.](https://github.com/user-attachments/assets/ca1451fd-2f3e-479e-a36d-da26f4db2a37)

Supports placement on all 6 sides of a block. Allowing for wild setup for any creative build.

![Six Launchers all on different sides of the same block](https://github.com/user-attachments/assets/d09b7f40-83e3-4372-83e6-ceda4d3b3a24)


### Connector

In simple terms connectors are decorative versions of pipes and wires featured in other mods. Only they provide access to all blocks in a launcher system. Including anything those blocks may require such as power, inventory, fluids, and data.

Most common connector block you will be using is the Launcher Connector. It is a full sized block with no special collision rules. Its render is also left simple to avoid performance hits and vanish when hidden behind walls. Allowing builders to focus on the missiles and any command center they may desire to create. 

![connector block being shown on its own. As well used in a setup to provide a launcher with inventory and power.](https://github.com/user-attachments/assets/1ab5bb78-619b-46ac-a184-95bf5140efd6)

Additional connector blocks are provided for decorative and build creativity. Such as launcher frames. Which act the same as connector but with a decorative visual.

![image](https://github.com/user-attachments/assets/2cc3530d-b2cf-44dd-9a9f-8e09aeed3073)

### Controller

### Full setup

## Advanced Setups
