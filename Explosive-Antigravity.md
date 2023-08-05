# Anti-Gravity

Causes blocks to float up as an [Entity Flying Block](Entity-Flying-Block) before restoring them to block form. Will push entities up as well to simulate an anti-gravity effect.

## Logic

Detects all blocks within the radius and converts them slowly into floating blocks. Each floating block is an entity similar to falling sand/gravel. Will thread detection before spawning 20 blocks per tick. At a random chance of 75% so long as the block has a hardness of under 1000.

Uses a [legacy threading](thread-large-explosive) mechanic to function. 

## Config

| Name | Default | Purpose |
| - | - | - |
| scale | 30 | radius |