CondorEngine API Guide.

## Core
`namespace CondorEngine` | `CondorEngine.hpp`

### Classes
Type | Include
-----|--------
Application | `CondorEngine/application.h`
Camera | `CondorEngine/components/camera.h`
Collider | `CondorEngine/components/collider.h`
Component | `CondorEngine/component.h`
Debug | `CondorEngine/debug.hpp`
DefaultScene | `CondorEngine/scenes/defaultscene.h`
Depth | `CondorEngine/materials/depth.hpp`
Diffuse | `CondorEngine/materials/diffuse.hpp`
Light | `CondorEngine/components/light.h`
Material | `CondorEngine/material.h`
Math | `CondorEngine/math.hpp`
Mesh | `CondorEngine/components/mesh.h`
Normal | `CondorEngine/materials/normal.hpp`
Object | `CondorEngine/object.h`
Phong | `CondorEngine/materials/phong.hpp`
Physics | `CondorEngine/physics.h`
Primitive | `CondorEngine/sceneobjects/primitive.h`
Resource<T> | `CondorEngine/resourcemanager.h`
ResourceBase | `CondorEngine/resourcemanager.h`
ResourceManager | `CondorEngine/resourcemanager.h`
Rigidbody | `CondorEngine/components/rigidbody.h`
Scene | `CondorEngine/scene.h`
SceneLight | `CondorEngine/sceneobjects/scenelight.h`
SceneObject | `CondorEngine/sceneobject.h`
SpectatorCam | `CondorEngine/sceneobjects/spectatorcam.h`
Suzane | `CondorEngine/sceneobjects/suzane.h`
Time | `CondorEngine/time.hpp`
Unlit | `CondorEngine/materials/unlit.hpp`
UV | `CondorEngine/materials/uv.hpp`
VertexColor | `CondorEngine/materials/vertexcolor.hpp`

### Enums
Type | Include
-----|--------
ColliderType | `CondorEngine/components/collider.h`
PrimitiveType | `CondorEngine/sceneobjects/primitive.h`

### Structs
Type | Include
-----|--------
Collision | `CondorEngine/physics.h`
Color | `CondorEngine/math.hpp`
ColorRGB | `CondorEngine/math.hpp`
DirectionalLight | `CondorEngine/rendering/renderer.h`
MeshData | `CondorEngine/rendering/renderer.h`
PlaneSize | `CondorEngine/components/collider.h`
Quaternion | `CondorEngine/math.hpp`
Shader | `CondorEngine/rendering/renderer.h`
Texture | `CondorEngine/rendering/renderer.h`
Transform | `CondorEngine/math.hpp`
Vector2 | `CondorEngine/math.hpp`
Vector2Int | `CondorEngine/math.hpp`
Vector3 | `CondorEngine/math.hpp`
Vector3Int | `CondorEngine/math.hpp`
Vector4 | `CondorEngine/math.hpp`
Vector4Int | `CondorEngine/math.hpp`
Vertex | `CondorEngine/rendering/renderer.h`

## Rendering
`namespace CondorEngine::Rendering`

### Classes
Type | Include
-----|--------
ColorRenderFeature | `CondorEngine/rendering/renderfeatures/colorrenderfeature.h`
DefaultRenderer | `CondorEngine/rendering/renderers/defaultrenderer.hpp`
DirectionalShadowMappingRenderFeature | `CondorEngine/rendering/renderfeatures/directionalshadowmappingrenderfeature.h`
MonoRenderFeature | `CondorEngine/rendering/renderfeatures/monorenderfeature.h`
Shadow | `CondorEngine/materials/shadow.hpp`
Renderer | `CondorEngine/rendering/renderer.h`
RenderFeature | `CondorEngine/rendering/rendererfeature.h`