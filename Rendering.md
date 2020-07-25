# About
The renderer is a singleton class that can be included anywhere with `"Insight/Rendering/Renderer.h"`. Currently, deferred shading is the only supported rendering path.

### Supported APIs
Renderers can be switched between Direct3D 11 and Direct3D 12. Future support will include Metal on Apple platforms. 
To Query the currently active API call `Renderer::GetAPI()`. This is useful when you want certain actions to be executed on a per API basis. For example of this, see the [`GeometryManager::InitGlobalInstance()`](https://github.com/GCourtney27/InsightEngine/blob/d3d11-renderer/Engine/Source/Insight/Systems/Managers/Geometry_Manager.cpp) implementation.

### Switching Renderers
Navigate to the menu bar and under the _Graphics_ submenu choose _Renderer_/_Direct3D 11_ or _Direct3D 12_. Restart the engine for your changes to take effect.

# The Geometry Manager
To render models on screen it must be registered with the geometry manager first. The `StaticMeshComponent` for the Actor will take care of this for you. To register a model, call: `GeometryManager::RegisterModel(<StrongModelPtr>);` Where `StrongModelPtr` is a shared pointer a model instance.