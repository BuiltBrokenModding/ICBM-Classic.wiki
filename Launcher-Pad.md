# Launcher Pad

Launcher pad is a single block providing a place to load and fire missiles. On it's own it contains no way to trigger the launch or encode targeting information. In order to do this it needs to be connected to a launch network and controller.

## Placement

Launchers can be placed on all 6 sides of a block as of v5.4.x. Allowing missiles be fired in different direction to better meeting base designs. Though this does come with considerations. Such as needing to account for turn angle of the missile. As well differences in flight time.

## Flight Logic

By default launchers will encode the missile with the following flight logic patterns:

* Engine Warmup - simulation of engine starting it's burn process, causes a few ticks delay
* Slow Climb - simulates missile overcoming gravity to climb, disabled if missile isn't aiming up
* Lock Height - handled the lock height setting and will move in a set direction
* Arc - actual ballistic flight calculations

## GUI

`TODO insert picture of UI`

### Lock Height

Distance to wait after firing the missile before starting flight arc/path.

### Frequency

Numeric value used to encode laser and remote trigger systems. This can be shared between machines and is not unique per player.

### X, Y, Z

World position/coordinates. Can use F3 or mini-maps mods to manually get position data or radar gun to transfer into the device.

## Inaccuracy

Inaccuracy is distance and number of missiles launcher in a fire solution. This doesn't need calculated by hand as it shows in the launcher screen. In general firing fewer missiles and short distances ensures best hit on target.

< TODO insert chart for default inaccuracy >

Servers and modpacks can change how inaccuracy works.

### Configs
    
| File Name | Default Value | Usage |
| --------- | ------------- | ----- |
| max_range | 10_000 | in meters/blocks as whole numbers, Limit of launcher range |
| min_inaccuracy_range | 2.0 | in meters/blocks, inaccuracy added by default before any other calculations | 
| scaled_inaccuracy_range | 10.0 | in meters/blocks, inaccuracy at max range to apply. Will scale by distance_sq. |
| scaled_inaccuracy_per_launcher | 1.0 | in meters/blocks, inaccuracy to apply for each launcher added to a firing solution |

### Math

Following is the math used as of v5.4.0. See source for actual calculations in case results are inconsistent.

Simple:
     distance_sq = diff(launcher, target)^2
     simple_version = (distance_sq / range^2) * S_D + launchers * S_L

Sudo code:
     
     # static values from config
     min = CONFIG_VALUE("min_inaccuracy_range") default 2
     scale_distance = CONFIG_VALUE("scaled_inaccuracy_range") default 10f
     scale_launchers = CONFIG_VALUE("scaled_inaccuracy_per_launcher") default 1f
     range = CONFIG_VALUE("max_range") default 10km
     
     # calculation of inaccuracy
     inaccuracy = min

     distance = sq delta between target and launcher
     scaled = distance / range^2
     inaccuracy += scaled * scale_distance

     IF launcher_count > 0 then
       inaccuracy += (launcher_count - 1) * scale_launchers 

     # offset, this is computed as an xyz but shown as single line here
     Hit Offset = (inaccuracy * random(0.0, 1.0f)) * randomYawAngle(0.0, 360.0f);

# Legacy


## Launcher Multi-block

Launcher is comprised of 3 different components; screen, base, and frame. In order to launch a missile at minimal the base and screen need to be setup. To improve accuracy the frame can be included.



## Inaccuracy Multi-block

Inaccuracy is based on tier of support frame. By default this is 30 meters without a support, 15 meters for tier 1, 7 meters for tier 2, and 1 meter for tier 3.

Calculation works as a normal distribution. So missiles are more likely to hit near the center than near the edge.

    Hit Offset = (inaccuracy * random(0.0, 1.0f)) * randomYawAngle(0.0, 360.0f);

# History

* v5.4.x - Launchers gained the ability to rotate to face different directions. Allowing for missiles to fire sideways and event down
* v5.x.x - Launchers were reworked to remove multi-block functionality and simplify the launcher to a single block. It still requires an external block to handle targeting but is self contained in all other ways. Allowing other mods and interaction to fire missiles. Without limiting the player to required visual only features such as supports.