# Changelog for Release 1.1.0.4 (01.04.2020)
https://github.com/Stephan-S/FS19_AutoDrive/releases  
This version can also be downloaded in the ingame modhub.
* FIX: Loading fertilizer/seeds at multisilos
* FIX: Fixed handling park job for Courseplay controlled vehicles
* TWEAK: AutoDrive now invokes a FieldExit Task dependent on the vehicle settings when driving for Courseplay
* TWEAK: Combine unloader now unregisters after leaving the vicinity of the harvester to allow more space for the following unloader
* ADDED: Setting to switch between holding down L-CTRL or using the second editor mode
* ADDED: Possibility to switch between destination icons

***
  
_The latest Release Candicate can be downloaded at the bottom of the github page._  
# Changelog 1.1.0.5-RC1 (07.04.2020)
* FIX: Refueling at refuel triggers works again
* FIX: Driver no longer unloads at any trigger along the path but respects Max Trigger range setting properly
* FIX: MP syncing of trailer cover states
* FIX: MP syncing of auger wagon pipe states
* FIX: HUD is now limited at the screen's boundary
* FIX: Proper reset of selected node when leaving extended editor mode
* FIX: TrailerModule now stores the info that it already unloaded during this task to prevent multiple unload retries when using multiple targets
* FIX: Courseplay send to park fix
* FIX: Height of moved nodes no longer allows a move below terrain height
* FIX: Changed pipe node index to use proper function
* FIX: Fixed wrong HUD translations for edit and delete buttons
* FIX: Fix for issue #1292
* FIX: Fix for unload destination dropdown being active but invisible in wrong mode
* TWEAK: New icons in the dropdown list
* TWEAK: AutoDrive now checks for water level during pathfinding
* TWEAK: Selected node (green) will now automatically be connected with new created nodes
* TWEAK: Pickup & Deliver mode should now also apply loopCounter when using multiple targets
* TWEAK: Added debug drawing of pahtfinder paths
* TWEAK: Made wideHud a setting (user setting on server)
* TWEAK: Changed CP callback deletion behaviour (AD can be disabled and restarted and yet CP will now still be called upon arrival to continue work)
* TWEAK: Changed center fruit sensor width to 95%
* TWEAK: Disabled smoother driving for active unloaders on the field
* TWEAK: Adjusted collision box to ground height
* ADDED: Reverse Driving (Activate in 'Experimental Settings')
* ADDED: Reverse unloading into bunker silos
* ADDED: Added LSHIFT-modifier to connect reverse routes in editor mode
* ADDED: Button in dropdown list to close all folders
* ADDED: New GUI to view notification history
* ADDED: New setting to select duration of notifications

# Changelog 1.1.0.5-RC2 (08.04.2020)
* FIX: new recorded routes in MP were invisible
* FIX: button for route manager doesn't work

# Changelog 1.1.0.5-RC3 (20.05.2020)
* FIX: at the end of a drive-through silo will be stopped
* TWEAK: improvements in pathfinding
* TWEAK: improved field exit strategy
* TWEAK: reverse driving with semi-trailers improved
* TWEAK: automatic correction of critical waypoint errors when saving (e.g. waypoints connected to themselves)
* TWEAK: improved collaboration between AutoDrive and CoursePlay
* TWEAK: improved display of messages when using CoursePlay
* TWEAK: CP-Button can be switched to AIVE by right clicking
* ADDED: new debug channel for the route network
* ADDED: marking of open routes and unconnected waypoints by a dead end sign (can be approached as destination)
* REMOVED: all route nets completely removed from the mod (deprecated)
  

***

  _last update: 30.05.2020_  
  