# Scene class
## Header: `Insight/Core/Scene/Scene.h`
The scene is owned by the game layer and is the container for everything in the world during the simulation.

# JSON Parsing
Each scene is stored in a `.iescene` folder in your project directory. Inside are three main files that contain the data necessary to load your scene into the engine. <br />
* Actors.json: Holds all actors in the scene with their corresponding components. <br />
* Meta.json: Holds extra data used for the scene such as the display name. <br />
* Resources.json: Resource files used for asset caching in the scene. For more information on how asset caching works in Insight, see: [Texture Manager](https://github.com/GCourtney27/InsightEngine/wiki/Texture-Manager)