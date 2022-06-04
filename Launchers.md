# General

Launchers includes a few different types (Launcher)[#Launcher], (Handheld)[#Handheld], and (Cruise)[#Cruise].

# Launcher

## Launcher Screen UI

`TODO insert picture of UI`

### Detonation Height

As of 4.3.X this is the distance from the target to ignite the explosive. In theory if the missile is coming strait down the value can be thought of as height(Y axis). Shorter ranges this will be arc distance from target.

Calculation works by running x-z plane flat distance to target. Then a distance check to target if flat distance is close enough. This does mean larger values will result in unexpected behavior if thought as perfect arc or height distance.

`TODO insert diagram showing the above calculation`

### Lock Height

Distance to wait after firing the missile before starting flight arc/path.

### Frequency

Numeric value used to encode laser and remote trigger systems. This can be shared between machines and is not unique per player.

### X, Y, Z

World position/coordinates. Can use F3 or mini-maps mods to manually get position data or radar gun to transfer into the device.

## Inaccuracy

Inaccuracy is based on tier of support frame. By default this is 30 meters without a support, 15 meters for tier 1, 7 meters for tier 2, and 1 meter for tier 3.

Calculation works as a normal distribution. So missiles are more likely to hit near the center than near the edge.

    Hit Offset = (inaccuracy * random(0.0, 1.0f)) * randomYawAngle(0.0, 360.0f);

## Components

Launcher is comprised of 3 different components; screen, base, and frame. In order to launch a missile at minimal the base and screen need to be setup. To improve accuracy the frame can be included.

## Tier 1

## Tier 2

## Tier 3

# Handheld

# Cruise