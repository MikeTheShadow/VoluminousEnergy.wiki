Voluminous Energy adds various Machines (also known as Tile Entities or Block Entities) to the game for processing and generating energy. 

# Primitive Blast Furnace
The Primitive Blast Furnace is an early way to obtain more efficient fuels than Coal. The purpose of the Primitive Blast Furnace is to convert Coal into Coal Coke, which can be used in the Primitive Stirling Generator or the Stirling Generator as fuel with a longer burn time.

## Crafting
![Primitive Blast Furnace Recipe](https://i.imgur.com/vS2OBEb.png)<br>
5x Iron Ingot + 1x Furnace (Vanilla) = 1x Primitive Blast Furnace

# Primitive Stirling Generator
The Primitive Stirling Generator is an early energy generation source. Since it's primitive, it doesn't have mechanisms to prevent the over-burning of fuel that later energy generation systems have. As a Stirling Generator, it takes solid, coal-like fuels to generate energy. It Generates 40 FE/t by default.
## Crafting
![Primitive Stirling Generator](https://i.imgur.com/pzgZ4Ty.png)<br>
6x Iron Ingots + 2x Iron Gear + 1x Furnace = 1x Primitive Stirling Generator

# Crusher
The Crusher is an early machine that can be used for ore doubling or grinding down ores that cannot be immediately processed in a furnace. The Crusher requires Energy to operate. Chief Ores such as Bauxite and Rutile need to be crushed in the Crusher before they can be refined down into their desired elements (Aluminum, Titanium).

## Crafting
![Crusher Recipe](https://i.imgur.com/FeN3Dpn.png)<br>
3x Flint + 2x Stone Gears + 1x Iron Gear + 2x Iron Ingot + 1x Iron Block = 1x Crusher

# Electrolyzer
The Electrolyzer is an important machine that breaks down raw resources (typically chief ores and chief compounds) into their elemental components using energy (modelled after how Electrolyzers in real-life use electricity to separate atoms in molecules using a process called electrolysis). This is useful for the production of Aluminum and Titanium, as there is no way in Voluminous Energy to obtain these two resources directly without an Electrolyzer. 

## Crafting
![Electrolyzer Recipe](https://i.imgur.com/uSUpnD5.png)<br>
3x Iron Ingots + 2x Stone Gear + 1x Iron Block + 2x Redstone Dust + 1x Microchip = 1x Electrolyzer

# Compressor
The Compressor is used to compress ingots into plates.

## Crafting
![Compressor Recipe](https://i.imgur.com/gF01v0m.png)<br>

# Centrifugal Agitator
The Centrifugal Agitator uses centrifugal forces to agitate a solution made of two fluids. The centrifugal forces applied in the agitation processes results in the "unmixing" of the two heterogeneous fluids in the solution. This machine takes in one fluid and outputs two fluids. For example, Compressed Air in the Centrifugal Agitator will be split into Oxygen and Nitrogen (since air is a solution consisting of Oxygen and Nitrogen).

## Crafting
![Centrifugal Agitator Recipe](https://i.imgur.com/fyxMAvk.png)<br>

3x Aluminum Ingots + 2x Aluminum Gears + 1x Carbon Gear + 2x Microchip + 1x Carbon Shielded Aluminum Machine Frame = 1x Centrifugal Agitator

# Stirling Generator
The Stirling Generator is a non-primitive energy source using solid fuels. The Stirling Generator has circuitry to prevent the over-burning of fuel, and is more efficient than the Primitive Stirling Generator, generating 128 FE/t by default, with different solid fuels resulting in different burn times.

## Crafting
![Stirling Generator Recipe](https://i.imgur.com/e5BeU8C.png)<br>

# Combustion Generator
The Combustion Generator generates energy based on a liquid Oxidizer and a liquid Fuel.

## Crafting
![Stirling Generator Recipe](https://i.imgur.com/Je32Q92.png)<br>
2x Aluminum Gears + 1x Microchip + 2x Glass Pane + 2x Carbon Gears + 1x Carbon Shielded Aluminum Machine Frame + 1x Primitive Stirling Generator = 1x Combustion Generator


# Aqueoulizer
The Aqueoulizer is a machine that takes in a solid—typically dust—and aqueoulizes (dissolves) the dust into a fluid (a solvent, typically water) to create an aqueous solution.

## Crafting
![Aqueoulizer Recipe](https://i.imgur.com/5VNanBR.png)<br>

# Air Compressor
The Air Compressor is a machine that uses energy to compress air. Compressed Air is a basic oxidizer, and can be used to create Oxygen via the Centrifugal Agitator. The Air Compressor works best when adjacent sides are free and exposed to air. The more sides that are covered with blocks, the slower the Air Compressor will be at generating compressed air.

## Crafting
![Air Compressor Recipe](https://i.imgur.com/anLOURo.png)<br>


# Distillation Unit
The Distillation Unit is a multiblock machine that refines Petroleum Products. It is a key machine if the player chooses to take advantage of Oil for energy, beyond Crude Oil.

## Crafting
![Distillation Unit Recipe](https://i.imgur.com/pJsb0n6.png)<br>

## Multiblock Structure
![Multiblock Structure](https://i.imgur.com/CF2DKu6.png)<br>
3x3x3 solid structure of Aluminum Machine Casings

# Pump
The Pump pumps fluid of one type. The fluid type is determined by fluid that is DIRECTLY BELOW the Pump when it is placed. It covers a radius that is large enough to completely drain an Oil Geyser (assuming the fluid is extracted from the Pump, as the Pump can only hold 4 Buckets of fluid before operation suspends). The Pump needs to have stored energy to run, but energy is only consumed when it hits a block with the correct fluid and collects it.

# Gas Furnace
The Gas Furnace is a furnace that runs off of combustible fluids. The fluids that it can combust are the same as what constitutes as fuel in the Combustion Generator. The Gas Furnace is technically more efficient per unit of liquid fuel when compared to the Electric Furnace since no efficiency losses are incurred from burning the fuel and converting heat energy to electricity (FE in Minecraft). This is similar to how in real life Gas Furnaces are technically more efficient than electric furnaces.

# Electric Furnace
The Electric Furnace is a furnace that runs off of FE energy. Although technically meant to be obtained later in the game than the Gas Furnace, it is technically less efficient than the Gas Furnace when comparing burning a liquid fuel in the Combustion Generator to generate FE vs burning the liquid fuel in the Gas Furnace. However, the Electric Furnace still has advantages. It doesn't require any complex piping (via 3rd party mods), and can run off of any energy source (not limited to liquid fuels), and can be hooked up to your main energy grid which may be considered simpler than having a separate fluid delivery network.

Otherwise, compared to the Gas Furnace, the Electric Furnace is not faster and can process the same furnace and blasting recipes that the Gas Furnace can process.

# Centrifugal Separator
The Centrifugal Separator is a machine that uses centrifugal forces to separate composite materials. It works similarly to the Centrifugal Agitator, but instead of fluids for items, particularly dusts. It can take in 1 item along with a bucket (if required by the recipe) and can output up to four items.

The Centrifugal Separator was added in the 0.2 update.

# Implosion Compressor 
The Implosion Compressor is a machine that uses implosion forces to compress items, usually dusts, back into their original form. The Implosion Compressor uses gunpowder as a way to cause an explosion in which the explosive force is directed inwards in the implosion chamber to compress the inputted item.

The Implosion Compressor was added in the 0.2 update.

# Blast Furnace
The Blast Furnace is an industrialized and upscaled version of the primitive blast furnace. However, this time, the blast furnace is capable of maintaining high temperatures thanks to the fluid chamber intended for hot fluids (such as lava). The Blast Furnace can be primarily used for alloying metals that require significant heat.

The Blast Furnace is a multiblock structure, that uses the same shape as the Distillation Unit, but uses Titanium Machine Casings instead of Aluminum ones to be able to withstand the heat of liquid heat sources.

The Blast Furnace was added in the 0.2 update. In 0.2, all of the recipes for the blast furnace use the same temperature, as only one fluid heat source, Lava, is available in the game. 