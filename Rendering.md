# About
The renderer is a singleton class that can be included anywhere with `"Insight/Rendering/Renderer.h"`. Currently, deferred shading is the only supported rendering path.

### Supported APIs
Renderers can be switched between Direct3D 11 and Direct3D 12. Future support will include Metal on Apple platforms. 
To Query the currently active API call `Renderer::GetAPI()`. This is useful when you want certain actions to be executed on a per API basis. For an example of this, see the [`GeometryManager::InitGlobalInstance()`](https://github.com/GCourtney27/InsightEngine/blob/d3d11-renderer/Engine/Source/Insight/Systems/Managers/Geometry_Manager.cpp) implementation.

### Switching Renderers
Navigate to the menu bar and under the _Graphics_ submenu choose _Renderer_/_Direct3D 11_ or _Direct3D 12_. Restart the engine for your changes to take effect. To manually change the rendering API, navigate to your project directory inside "Insight Projects/YourProjectName/" open "PROFSAVE.ini" and change the `TargetAPI` field to an enum value that correlates to `Renderer::eTargetRenderAPI`.

## Render Passes
Insight has 5 main render passes that compose the final image on the screen. 
1. **Geometry Pass** - All objects are rendered in this pass that are not transparent. Their materials must comply with the physically-based PBR shading pipeline (Albedo, Normal, Metallic, Roughness, Ambient Occlusion). If any texture maps are missing during this pass, default values are applied and adjustable in the editor.
2. **Deferred Light Pass** - Where the main lighting for the scene takes place. Image-based lighting, gamma correction, and HDR tone mapping are also applied here.
3. **Sky Pass** - The skybox is applied to the light pass result buffer. As an optimization, this step is done after the deferred light pass but before the transparency pass and fills in the gaps that geometry isn't covering to reduce overdraw.
4. **Transparency Pass** - All translucent or semi-translucent materials that require subsurface scattering are rendered here.
5. **Post-Process Combine Pass** - Where that main image is sampled and applied to a screen-space quad for presentation. Any post-process effects such as vignette or film grain are applied here as well.

## Hot Reloading Shaders
You can reload shaders at runtime by running the application in release mode or running without the debugger. Navigate to the main menu bar and choose _Graphics/Reload Shaders_ to recompile the deferred, forward, and post-effects pass shaders. Note: Shader reloading is not currently supported for Raytrace shaders.<br />
**Implementation details** <br />
* Upon pressing the _Graphics/Reload Shaders_ button, a shader to reload event is dispatched to the renderer and `OnShaderReload` is invoked which calls the active API context's `OnShaderReload_Impl`. `OnShaderReload_Impl` is overridden in the active rendering context (Direct3D11Context or Direct3D12Context) to initiate shader reloading.