# The Texture Cache
### Header: `Insight/Systems/Managers/Texture_Manager.h`
Each scene has a dedicated folder with a `Resources.json` file. Contained in this file is a `Textures` array that holds information about all textures in the scene. All textures for a scene are parsed and stored in the texture manager. Each texture in the `Resource.json` is given a unique id with the `ID` field. This is to prevent duplications of textures in memory from two objects that share the same texture map.

### Texture Cache Example
Notice in `Actors.json` for an object with a static mesh component, there is no file path for the texture. Instead, the value is an ID that correlates to a texture id in the `Resource.json` file. When a material is loaded for the static mesh, the ID used to call `TextureManager::GetTextureByID(<ID>, <TextureType>)` and a StrongTexturePtr (std::shared_ptr<Texture>) to the texture is returned. From there you can bind it to the pipeline or do any other operations on it.

### Textures Organization in the Texture Cache
The texture cache in `Resource.json` organizes textures in a way to make it easier for the JSON runtime parser to interpret. All fields used for loading a texture from the cache are listed here. For more information see `Insight/Rendering/Texture.h`
* Name - The name of the texture to be displayed in the editor.
* ID - The unique id of this texture. This will be the same for `*MapID` field the material section of the `StaticMeshComponent` in the `Actors.json` file.
* Filepath - The _Asset_ directory relative file path in the _project directory_ to the textures location on disk. Ex) Insight Projects/MyProjectName/Assets/Textures/CoolTexture.png
* Type - The type of texture this texture is. There are 4 different texture types to comply with Physically-Based materials. Use one of the following identifiers (0-4) when marking your textures. 
> 0 - Albedo Texture, also correlates to the `ALBEDO` `eTextureType` enum <br />
> 1 - Normal Texture, also correlates to the `NORMAL` `eTextureType` enum <br />
> 2 - Roughness Texture, also correlates to the `ROUGHNESS` `eTextureType` enum <br />
> 3 - Metallic Texture, also correlates to the `METALLIC` `eTextureType` enum <br />
> 4 - Ambient Occlusion Texture, also correlates to the `AO` `eTextureType` enum <br />
* GenerateMipMaps - Boolean value, weather to generate mip maps for this texture or not.