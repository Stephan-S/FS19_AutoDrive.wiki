# Changelog for Release 1.1.0.7 (16.12.2020)
You need the latest version of FS19.
This version can also be downloaded in the ingame modhub.
* FIX: added missing AIVE #1605
* FIX: loops were not counted in MP
* FIX: ignore invalid in-out waypoints when reading config
* TWEAK: reset park at end job if no park position set
* TWEAK: show go to destination in HUD if no park pos found
* TWEAK: keep engine on if unloading is still in progress
* ADDED: support for trailed combines
* ADDED: load water from water plane of map
* REMOVE: ingame help as it was obsolete

***

# Changelog for Release 1.1.0.8 (28.02.2021)
https://github.com/Stephan-S/FS19_AutoDrive/releases/latest 
This version can NOT be downloaded in the ingame modhub, only 1.1.0.7! 

### FIX: Middle click snaps waypoint to vehicle in edit mode #1723
### TWEAK: Changed calculation of reverse distance and speed after harvester unloading
### TWEAK: improved waypoint movement, do not glitch into / below visible ground
### TWEAK: removed message harvester unloader could not reach harvester as it will restart finding the harvester after some time itself
### TWEAK: several translation updates
### TWEAK: fixed simultaneous recording on MP
### TWEAK: refuel DEF and ELECTRIC at triggers where DEF, ELECTRIC or DIESEL are available
### TWEAK: path finding:
- setting avoidFruit works now also outside of field borders to avoid driving through a field with fruit to the next network waypoint if possible
- setting pathFinderTime should only be slightly increased if avoidFruit is not proper working with sufficient headland is available (~20+ m), high value will increase the calculation time
- 3 fallback scenario will automatic take effect: 
- First fallback (setting restrictToField is enabled) will extend the "field border" by ~30+ meters around the field pathfinding was started - extend the room for vehicle to find a path
- Second fallback (setting restrictToField is enabled) will deactivate all field border restrictions
- Third fallback (setting avoidFruit is enabled) will disable fruit avoid automatically if no path was found
- If fallbacks will not succeed to find a path you will get the message path not found.
- Overall performance improvement to reduce calculation time and FPS drops. Synchronize calculation time between multiple vehicles with ongoing path calculation.
### ADDED: support auger wagon over-/unloading to trailer
- vehicle will slow down to 5km/h at setting maxTriggerDistance before target and open pipe
- unload to all trailers on the way to target
- if not unloaded complete, drive to target and wait to be unloaded somehow (as in the past)
### ADDED: retry unload at trigger
- unloader wil stay at trigger and retry to unload only if trigger is not already 100% full when reaching the trigger
- Limitation: if trigger is 100% full when reaching the unload trigger, vehicle continue to destination  (LS engine limitation) and wait to unload somehow (as in the past)
### ADDED: overload to fillable (liquids) trailer
### ADDED: adExportRoutesAsExternalMod console command to create route export as a mod, which could be used by other users / machines on the same map
### ADDED: Editormode (red bubbles): start auto-connection on selected waypoint with LCTRL key hold
### ADDED: CP park vehicle now use the park position from selected vehicle/attachment
### ADDED: new key+mouse combination to set/delete P destination
left-mouse -> no change, will send vehicle to park in every AD Mode
### ADDED: remove assigned parking space:
* Editormode (red bubbles) + LCTRL + right-mouse on P -> set/override P with 1st destination in HUD
* Editormode (red bubbles) + LALT + right-mouse on P -> delete assigned parking space
 
***

  _last update: 28.02.2021_  
  