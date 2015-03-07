# Misc
* Log strings on Android
* Fix seg fault on Android at scene change

# Scenes
* Mechanism to send data with a scene change to the next scene

# Systems
* Specify in scene which systems should be started
* Use events to flexible start and stop systems during runtime

## Event system
* flexible event arguments 
* More/all gui events
* More events for edit component

## Entity component system
* entity hierarchy
* enable/disable entity and component
* check component dependencies 

## Physics system
* Convex mesh collision shape
* soft bodies
* LocalInertia field in DotScene and script api
* Load values from config (gravity)

## Gui system
* Gui depends on viewport/camera. At the moment just one camera possible

# Engine

* processes/threads and scheduler
* Gui for creating and managing projects
* New clean scene format (and editor!)

## Build system
* Integrate android and ios in the main CMakeLists.txt
* Build and distribute binaries for all platforms

## Libraries
* graphic plugins: SkyX, Hydrax, ...
* Smartbody animations
* OpenAL/Sound
* RakNet

## Debug-Tools

* In-Game console
* Frame-lock (Pause-Modus)
* Profiling
* Free-Fly-Camera/Camera-Switching

# Examples

* Release example application for engine
* Add First- and Third Person Controller with Collider