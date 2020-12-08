## Introduction?
The basic config can be located at `plugins/CrashClaim/config.yml`

When a config option is listed as `one.two`, the file representation will be
```yml
one:
  two: value
```

Note that most servers will only need to touch the basic config.

## Config.yml


| Option | Default Value | Description |
| ------------- | ------------- | ------------- |
| `money-per-block`  | `0.01`  | The amount of currency charged per block of a newly formed claim.  |
| `disabled-worlds`  | none  | The name of disabled worlds that claiming is prohibited in.  |
| `visual-type`  | none  | The name of disabled worlds that claiming is prohibited in.  |


visualization:
  visual-type: glow
  visual-use-highest-block: false
  alert:
    type: ACTIONBAR
    fade-in: 10
    duration: 1
    fade-out: 10
  visual-colors:
    GOLD: ORANGE_CONCRETE
    RED: ORANGE_CONCRETE
    GREEN: ORANGE_CONCRETE
    YELLOW: ORANGE_CONCRETE
    DARK_RED: ORANGE_CONCRETE
    DARK_GREEN: ORANGE_CONCRETE
    WHITE: ORANGE_CONCRETE
visualize:
  visualize-claim-items:
    world: OAK_FENCE
    world_nether: OAK_FENCE
    world_the_end: OAK_FENCE
events:
  teleport:
    ENDER_PEARL: block
    COMMAND: block
    PLUGIN: block
    NETHER_PORTAL: block
    END_PORTAL: block
    SPECTATE: block
    END_GATEWAY: block
    CHORUS_FRUIT: block
    UNKNOWN: block