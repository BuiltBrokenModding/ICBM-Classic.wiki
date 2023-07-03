# Incendiary

On impact generates fire tiles within a set range. Has the ability to replace blocks and melt ice.

## Logic

Loops xyz based on blast size. Any air or replicable tiles it finds gets turned into a fire block. Placement is randomized with a decreased chance at higher distances from center. Explosive resistance of the block is considered and can drain the power of each path.

## Configs

| Name | Default | Purpose |
| - | - | - |
| scale | 14 | Size of the explosive |