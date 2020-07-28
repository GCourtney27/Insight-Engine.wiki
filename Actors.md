## class SceneNode
- Base class: None
The base class for any actor to be placed in the scene and use the scene graph hierarchy. Contains a list of all children attached to it and a pointer to its parent. Scene root will always have a null parent pointer.

## class AActor
- Base class: SceneNode.h <br />
The base class for an entity to be placed in the scene. Derives from SceneComponent that allows for placement in the scene graph.

## class ACamera
- Base class: AActor.h <br />
Basic class for a camera to be placed in the scene. There can only be one camera in the scene at any given time. To get the camera call `ACamera::Get()`
### struct ACamera::ViewTarget
A view target is a virtual camera that can be placed in the scene. Since there can be only one camera in the scene, setting the view target will set all core properties of the camera such as the position, rotation, field of view, and view planes.

## class APlayerCharacter
- Base class: AActor.h <br />
The player character is the controllable actor the player uses when playing the game. When spawned, the camera will be attached to the player character. There can only be one player character in the scene at any given time. To get the player character call `APlayerCharacter::Get()`

## APlayerStart
- Base class: AActor.h <br />
A placable point in the world where the player character will bed spawned on event `BeginPlay`. There can only be one in the world at any given time.
