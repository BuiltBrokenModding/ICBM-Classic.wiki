# Contagious

Green Gas cloud that inflicts damage on any entity caught in the effect. When entering the cloud the player will receive several potion effects. This includes a custom effect [contagion](potion-contagion), [blindness](https://minecraft.fandom.com/wiki/Blindness), [hunger](https://minecraft.fandom.com/wiki/Hunger_(effect)), [weakness](https://minecraft.fandom.com/wiki/Weakness), and [mining fatigue](https://minecraft.fandom.com/wiki/Mining_Fatigue). 

After several ticks the player will be hit with flat damage. This will scale for each tick the player is inside the cloud. Starting at 1 and growing by .2 every hit count. With hits being calculated every 5 ticks or 4 times a second. 

## Logic

Shares the same logic as other gas based explosives. See [Gas Blast](blast-gas) page for more details.

## Configs

| Name | Default | Purpose |
| - | - | - |
| scale | 20 | Size of the gas cloud |


## History

* Was implemented to mimic bio-weapons