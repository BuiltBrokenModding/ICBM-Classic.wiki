# General

Launchers are devices that allow firing missiles with target data. Some launchers support the ability to connect to launcher networks. Allowing several launchers to fire at the same target using a firing solution. Generally given by a launcher controller.

| Launcher | Type | Usage |
| - | - | - |
| [Launcher Pad](Launcher-Pad) | Block | Single missile launcher able to be linked to a launcher network |
| Cruise | Block | Single missile launcher that is standalone and aimable, optionally supports launcher network |
| RPG | Item | Single missile launcher that can be hand fired by entities |

## Development

New launchers can be implemented using [IMissileLauncher](https://github.com/BuiltBrokenModding/ICBM-Classic/blob/dev/1.12-5.x.x/src/main/java/icbm/classic/api/launcher/IMissileLauncher.java) capability. Helpers exist to supply logic and handled basic interaction.

Launcher network support requires implementing ILauncherNode. This isn't exposed in the API as of 5.3.0 but may be capability driven in the future.
