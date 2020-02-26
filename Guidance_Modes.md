# Guidance Modes

In comparison to ACF-2, this new iteration of ACF features a reworked set of guidance modes for bombs and missiles to use.

## Dumb
* Description: Default guidance mode, provides no guidance at all.
* Requirements: None.
* Limitations: None.
* Available for: Everything.
* Usage:
  1. Just fire.

## Radio (MCLOS)
* Description: Manually controlled radio ordnance, requires user input.
* Requirements:
  * An optical computer must be linked to the rack.
  * Said optical computer must also be Active while guiding the missile.
* Limitations:
  * The missile must retain line of sight with its rack in order to be guided. Once it regains line of sight it can be guided again.
  * A rack can only guide one missile at a time (NOT IMPLEMENTED YET).
  * The guiding signal can be jammed (NOT IMPLEMENTED YET).
* Available for:
  * Walleye GBU
  * AT-2
* Usage:
  1. Fire the missile.
  2. Use the "Elevation" and "Azimuth" inputs on the rack to update the missile's direction. Values are on degrees.

## Radio (SACLOS)
* Description: Semi-automatically controlled radio ordnance, requires an aiming entity.
* Requirements:
  * An optical computer must be linked to the rack.
  * Said optical computer must also be Active while guiding the missile.
* Limitations:
  * The missile must retain line of sight with its rack in order to be guided. Once it regains line of sight it can be guided again.
  * The guiding signal can be jammed (NOT IMPLEMENTED YET).
* Available for:
  * AT-2
  * Ataka
* Usage:
  1. Fire the missile.
  2. Aim the optical computer towards the position you want the missile to hit.

## Wire (MCLOS)
* Description: Manually controlled wire ordnance, requires user input.
* Requirements:
  * An optical computer must be linked to the rack.
  * Said optical computer must also be Active while guiding the missile.
* Limitations:
  * The missile must retain line of sight with its rack in order to be guided. If it loses line of sight once, the command line will be cut and the missile will become unguided.
  * The missile will lose guidance once it passes the maximum command line range.
  * A rack can only guide one missile at a time (NOT IMPLEMENTED YET).
* Available for:
  * AT-3
* Usage:
  1. Fire the missile.
  2. Use the "Elevation" and "Azimuth" inputs on the rack to update the missile's direction. Values are on degrees.

## Wire (SACLOS)
* Description: Semi-automatically controlled wire ordnance, requires an aiming entity.
* Requirements:
  * An optical computer must be linked to the rack.
  * Said optical computer must also be Active while guiding the missile.
* Limitations:
  * The missile must retain line of sight with its rack in order to be guided. If it loses line of sight once, the command line will be cut and the missile will become unguided.
  * The missile will lose guidance once it passes the maximum command line range.
  * A rack can only guide one missile at a time (NOT IMPLEMENTED YET).
* Available for:
  * AT-3
  * BGM-71 TOW
* Usage:
  1. Fire the missile.
  2. Aim the optical computer towards the position you want the missile to hit.

## Laser
* Description: Semi-automatically controlled laser ordnance, requires a lasing source.
* Requirements:
  * There must be at least one active laser source on the map for the missile to follow.
  * Optionally, an optical computer could be linked to the rack (The missile will prioritize the laser fired from this computer). This computer must be Active and Lasing. 
* Limitations:
  * The missile must retain line of sight with the laser source it's heading towards.
  * If the missile loses line of sight with the source it's currently following, it'll try to find a new one inside its view cone.
  * The missile will become unguided if it can't see any laser sources.
  * The missile will get jammed by WP smoke clouds (NOT IMPLEMENTED YET).
* Available for:
  * Hellfire
  * Kornet
  * GBU-10
  * GBU-12
  * GBU-16
  * 70mm FFAR
  * Zuni
  * SAKR-10
  * SS-40
* Usage:
  1. Fire the missile.
  2. The missile will follow the most centered laser source it can see.
  * If an optical computer is linked, Active and currently Lasing, the missile will try to prioritize this laser source and use it if it can see it.
  * The missile can use any laser source available on the map.
  * Players can also use the Laser Designation SWEP to lase targets (NOT IMPLEMENTED YET).

## GPS
* Description: World position based guidance.
* Requirements:
  * An optical computer must be linked to the rack.
  * Said optical computer must also be Active while guiding the missile.
* Limitations:
  * The missile must retain line of sight with its rack in order to be guided. Once it regains line of sight it can be guided again.
  * The guiding signal can be jammed (NOT IMPLEMENTED YET).
  * The target position for the missile will be updated every 1 second (NOT IMPLEMENTED YET).
* Available for:
  * GBU-10
  * GBU-12
  * GBU-16
  * SAKR-10
  * SS-40
* Usage:
  * Fire the missile.
  * Use the "Target Pos" input on the rack to define the world position the missile should be guided towards.

## Anti-Radiation
* Description: Fire-and-forget [SEAD](https://en.wikipedia.org/wiki/Suppression_of_Enemy_Air_Defenses) ordnance.
* Requirements:
  * There must be at least one active radar on the map.
* Limitations:
  * The radar must remain active for the missile to be able to target it.
  * The radar must retain line of sight with the missile for this to be able to target it.
  * The radar must be aiming towards the missile's direction in order for this to be able to target it (NOT IMPLEMENTED YET).
* Available for:
  * AGM-45
  * AGM-122
* Usage:
  1. Fire the missile.
  2. The missile will target the most centered active radar it can find inside its tracking cone.

## Infrared Homing
* Description: Fire-and-forget heat-seeking ordnance.
* Requirements:
  * There must be at least one contraption, two or more props connected to each other, on the map.
  * Optionally, a targeting radar can be linked to the rack to be able to select the target. The radar must be Active (NOT IMPLEMENTED YET).
* Limitations: 
  * If the map contains an [env_sun entity](https://developer.valvesoftware.com/wiki/Env_sun), the missile will have a small chance to get distracted by it if it's inside its tracking cone (NOT IMPLEMENTED YET).
  * If there's a flare inside the missile's tracking cone, it could distract the missile from the target it was previously intercepting.
  * If a targeting radar is being used to select a target, the target must be within the missile's tracking cone, along with having line of sight with it, for it to be valid (NOT IMPLEMENTED YET).
  * The missile will get jammed by WP smoke clouds (NOT IMPLEMENTED YET).
* Available for:
  * AIM-9
  * FIM-92
  * Strela-1
* Usage:
  1. Fire the missile.
  2. The missile will target the most centered contraption it can find inside its tracking cone.
  * If a target has been selected on the radar, the missile will try to prioritize it (NOT IMPLEMENTED YET).

## Anti-Missile
* Description: Missile defense ordnance.
* Requirements:
  * There must be, at least, one active missile in the air.
  * An anti-missile radar must be linked to the rack.
  * The radar must also be Active during the entire process of intercepting another missile.
* Limitations:
  * The radar must retain line of sight with the target at all moments.
  * The missile must also retain line of sight with the target at all moments.
* Available for:
  * FIM-92
  * Strela-1
* Usage:
  1. Fire the missile.
  2. The missile will be guided towards the most centered target the radar has detected.
  * If a target has been selected on the radar, the missile will try to prioritize it (NOT IMPLEMENTED YET).

## Semi-Active Radar Homing
* Description: Radar reflection based guidance.
* Requirements:
  * There must be at least one contraption, two or more props connected to each other, on the map.
  * A targeting radar must be linked to the rack.
  * The radar must be Active while guiding the missile.
* Limitations:
  * The radar must remain Active and aiming towards the target during the entire guidance process.
  * Both the missile and radar must be able to see the target for it to be targeted properly
  * If there's a flare inside the missile's tracking cone, it could distract the missile from the target it was previously intercepting (STOPGAP).
  * If there's a chaff cloud inside the missile's tracking cone, it could distract the missile from the target it was previously intercepting (NOT IMPLEMENTED YET).
  * The missile will guide itself during the last moments before impact (NOT IMPLEMENTED YET).
* Available for:
  * AIM-9
  * AMRAAM
  * AIM-54
* Usage:
  1. Fire the missile.
  2. The missile will be guided towards the most centered target, based on the missile's view cone, both the missile and radar can see.
  * If a target has been selected on the radar, the missile will try to prioritize it (NOT IMPLEMENTED YET).

## Active Radar Homing
* Description: Radar reflection based guidance with fire-and-forget capabilities.
* Requirements:
  * There must be at least one contraption, two or more props connected to each other, on the map.
  * Optionally, a targeting radar could be linked to the rack.
  * The radar, if used, must be Active while guiding the missile.
* Limitations:
  * If the radar is used, both the missile and radar must be able to see the target for it to be targeted properly.
  * If the radar and missile view cones don't intersect, the missile will guide itself using its own view cone.
  * If there's a flare inside the missile's tracking cone, it could distract the missile from the target it was previously intercepting (STOPGAP).
  * If there's a chaff cloud inside the missile's tracking cone, it could distract the missile from the target it was previously intercepting (NOT IMPLEMENTED YET).
* Available for:
  * Hellfire
  * AMRAAM
  * AIM-54
* Usage:
  1. Fire the missile.
  2. The missile will be guided towards the most centered target.
  * If a radar is used, it'll try to find a target both the radar and missile can see.
  * If radar and missile's view cones don't intersect, the missile will find targets inside its view cone.
  * If the radar can't find any targets, the missile will try to find targets inside its view cone.
  * If no radar is used, the missile will guide itself and find targets inside its view cone.