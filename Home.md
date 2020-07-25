## Insight Engine
Originally written in 10 weeks, Insight is a full game engine made for my 2019 Capstone project. It is written in C/C++ with DirectX 11 being the driver for graphics. A demo of the work done during this time can be found [here](https://www.youtube.com/watch?v=48_5aoXeIpg).

### Post-Capstone
Insight has received numerous updates such as a togglable DirectX 12 renderer (also supports deferred shading), Mono C# scripting scene graph, additional post-processing, and much more.

**World Editor**
* Quickly add new Actors, update transforms, and adjust components in real-time without having to close the engine and recompile. ImGui is being used to provide quick window docking and display information for Actors.

**Physically-Based Shading with Image-Based Lighting**
* Insight uses a full PBR pipeline for materials. Albedo, Normal, Roughness, Metallic, and Ambient Occlusion maps are all put to use to produce very realistic surfaces. Specular Image-Based Lighting (IBL) is also used to ground the objects in the scene
Currently supported renderers:
- Direct3D 11 (Deferred Shading)
- Direct3D 12 (Deferred Shading)
- Metal (Comming Soon)

**Rigid Body Physics**
* Sphere to sphere physics enables object interaction. Overlap events are dispatched to Lua where they can be handled by the user.

**Lua Scripting**
* Lua allows for quick modification to an Actor's behavior in the scene simply add a new Lua Script Component and get your objects interacting with each other.

**C# Scripting**
The C# programming language offers a more expandable and readable code option to game development. Insight allows for rapid modification to game logic using the Mono C# scripting framework.

**JSON File IO**
* Save and load your scenes. In the background, JSON is being used to store all actors and their corresponding components.
