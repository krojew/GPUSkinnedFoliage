# GPU Skinned Foliage

Epic's DynamicWind plugin animates skinned foliage with one of eight ambient wind motions per mesh, chosen from the direction each instance faces, so a field of grass does not sway in lockstep. Instanced skinned meshes whose instances are spawned on the GPU, such as grass from a PCG Instanced Skinned Mesh Spawner running on the GPU, do not get that choice: every instance plays the same motion, and DynamicWind's wind forces have no visible effect on them. GPU Skinned Foliage gives those instances the same per-direction motion that instances added on the CPU get, and lets wind forces move them. The plugin itself needs no setup.

## Requirements

- The Dynamic Wind plugin (`DynamicWind`). GPU Skinned Foliage enables it as a dependency. Epic marks it experimental.
- A shader platform at the SM6 feature level or higher. DynamicWind does not run in worlds below SM6, and the plugin skips those scenes as well.
- Win64, Linux or Mac.
- PCG only if you spawn the instances with PCG. The plugin does not depend on PCG: it handles any instanced skinned mesh component whose instances are written on the GPU and whose transform provider is DynamicWind's.

## Installation

Put the plugin in your project's `Plugins` folder, or install it from Fab. Enable GPU Skinned Foliage in Edit > Plugins (Rendering category) and restart the editor. DynamicWind is enabled with it. There is nothing to place in a level.

## Quick start

The plugin only changes how DynamicWind picks motions for GPU-spawned instances, so the steps are the usual DynamicWind and PCG setup:

1. Import a rigged grass mesh as a skeletal mesh, for example `/Game/Foliage/SK_Grass`, and enable Nanite on it. DynamicWind also takes a mesh without Nanite if Optimize for Instancing is on in the build settings of its LODs.
2. Give the mesh DynamicWind skeletal data with Is Ground Cover on, so DynamicWind does not scale the wind by bone height. DynamicWind adds the data through the Import Dynamic Wind Skeletal Data functions of its Blueprint library, from a description of the mesh's joints.
3. Create the transform provider: in the Content Browser, Add > Miscellaneous > Transform Provider Data, and pick Dynamic Wind Data in the class picker. Name it, for example, `TP_GrassWind`.
4. In a PCG graph, for example `/Game/Foliage/PCG_Grass`, give the points the mesh to spawn: an Add Attribute node with a Soft Object Path attribute, named for example `GrassMesh`, set to `/Game/Foliage/SK_Grass.SK_Grass`. Feed the points into an Instanced Skinned Mesh Spawner, set its Mesh Attribute to `GrassMesh`, and under its Template Descriptor set Transform Provider to `TP_GrassWind`. The spawner takes the mesh from the attribute, not from the Template Descriptor's Skinned Asset. Give the points random yaw, for example with a Transform Points node, or every instance faces the same way and plays the same motion anyway.
5. Make the spawner run on the GPU. The engine hides this node's Execute on GPU setting: the override that shows it in `UPCGSkinnedMeshSpawnerSettings` is commented out, marked as pending testing. The setting still takes effect when set from editor Python, for example from the Output Log in Python mode:

   ```python
   graph = unreal.load_asset("/Game/Foliage/PCG_Grass")
   for node in graph.get_editor_property("nodes"):
       settings = node.get_settings()
       if isinstance(settings, unreal.PCGSkinnedMeshSpawnerSettings):
           settings.set_editor_property("execute_on_gpu", True)
   unreal.EditorAssetLibrary.save_loaded_asset(graph)
   ```

6. Decide where the wind comes from. The plugin does not drive the wind. DynamicWind starts with its default wind, 5 m/s along +X, and keeps it until something in your project calls `UDynamicWindSubsystem::UpdateWindParameters` (Blueprint: Update Wind Parameters on the Dynamic Wind Subsystem) with your own direction and speed, for example from a weather system.
7. Generate the graph and play. Instances facing different directions now sway differently.

## How it works

DynamicWind evaluates its ambient wind once per mesh for each of eight 45-degree yaw ranges. Every instance reads one of those eight poses through a small per-instance value that DynamicWind keeps in GPU Scene, the renderer's GPU copy of instance data. Instances added on the CPU get the value for their yaw when they are added.

A component whose instances are written on the GPU is created without room for that value. All of its instances read the first pose, whatever direction they face. When a wind force takes over an instance, DynamicWind rewrites the value to point at the instance's own simulated pose. With no value to rewrite, the force has no visible effect.

The plugin registers a scene extension with every scene at SM6 or higher. When such a component enters a scene, the extension reserves the value before GPU Scene allocates the instances. In the GPU Scene update that allocates the instances, and in every later one that rewrites them, such as the spawner's GPU write, a compute pass writes the yaw range of each of the component's instances from its transform, rounded the same way DynamicWind rounds it for CPU-added instances. GPU Scene keeps the value until the instances change again. DynamicWind's own passes run later in the frame and overwrite the value for instances a wind force has taken over, so those keep their own motion, and write the yaw range back when the force lets go.

## Settings

The plugin has one console variable, `r.GPUSkinnedFoliage.YawBins`, which can be changed at runtime:

| Value | Behavior |
|---|---|
| 1 (default) | Every GPU-spawned instance gets the motion for its yaw. |
| 2 | Every GPU-spawned instance gets the first motion, which is what all of them play without the plugin. Wind forces still move individual instances. Useful for comparing the two. To hold instances on the first motion after a force lets go of them, the plugin rewrites every instance in every scene update in this mode. |
| 0 | Components that enter the scene from now on are left as the engine creates them. Components that already have the value keep receiving it, so their instances never read an unwritten value. Regenerate the PCG component to see the engine's behavior. |

## Wind forces

DynamicWind's wind forces and push capsules (`UDynamicWindForceComponent`, `UDynamicWindPushCapsuleComponent`) give each instance they reach its own simulated motion. With the plugin, GPU-spawned instances react to them like CPU-added instances, and once a force lets go they return to the motion for their yaw.

## Performance

The plugin adds one compute pass to a scene update only when GPU-spawned DynamicWind instances were allocated or rewritten in it, typically when a PCG component generates. The pass writes one value per instance of those components and leaves every other component alone, and frames without such an update have no pass at all. Each thread group of the pass writes a batch of consecutive instances of one component. It shows up as `GPUSkinnedFoliageYawBins (N instances)` in `profilegpu`. With `r.GPUSkinnedFoliage.YawBins` at 2, every instance is rewritten in every scene update.

## Tests

The GPUSkinnedFoliageTests editor module ships automation specs named `GPUSkinnedFoliage.*`, runnable from the Session Frontend or with `-ExecCmds="Automation RunTests GPUSkinnedFoliage"`. All of them run headless under `-nullrhi` except `GPUSkinnedFoliage.Rendering`, which needs a real RHI: one checks that the plugin's shader compiled, and the others spawn instances on the GPU in a test scene and read back what the plugin wrote. The `GPUSkinnedFoliage.DynamicWind` specs check the two things the plugin relies on in DynamicWind, where its transform provider class lives and how it numbers its motions, so they are the first to fail when an engine update changes either.

## Known limitations

- DynamicWind gives a mesh at most eight ambient motions, one per 45-degree yaw range. Instances whose yaw falls in the same range sway together. More mesh variants give more variety, since each one adds eight motions of its own.
- Only DynamicWind's transform provider is handled. GPU-spawned instances with another provider are left alone.
- Only components whose instances are written on the GPU are handled. Instances added on the CPU already get their motion from DynamicWind and are left alone.
- The plugin uses the renderer's private headers (`ScenePrivate.h`, `SceneExtensions.h`) and depends on how DynamicWind stores its per-instance value. It is tied to the engine version it was built for, and an engine update can break it until the plugin is updated.
- Scenes below the SM6 feature level, such as DirectX 11, the mobile renderer and mobile preview, are skipped. DynamicWind does not animate anything there either.

## Troubleshooting

All the grass sways the same way:
- Check that `r.GPUSkinnedFoliage.YawBins` is 1. If it was 0 when the grass was spawned, regenerate the PCG component.
- Check that the spawner's Template Descriptor > Transform Provider is a Dynamic Wind Data asset. Instances with another provider, or none, are left alone.
- Check that the points have random yaw. Instances that face the same direction share a motion.
- Look for a `LogGPUSkinnedFoliage` warning in the Output Log. It means DynamicWind was not loaded when the engine started.

The grass does not move at all:
- Check that the world runs at SM6 or higher. DynamicWind does nothing below it.
- Check the mesh: Nanite or Optimize for Instancing on, and DynamicWind skeletal data with Is Enabled on. DynamicWind logs a warning for a mesh that has neither Nanite nor Optimize for Instancing.
- If your project calls `UpdateWindParameters`, check the wind speed and amplitude it passes.
- Set `r.GPUSkinnedFoliage.YawBins` to 2. If the grass still does not move, the cause is in the DynamicWind setup, not in this plugin.

Nothing spawns:
- The plugin never adds, removes or hides instances. Set `r.GPUSkinnedFoliage.YawBins` to 0 and regenerate the PCG component. If nothing spawns then either, the cause is in the graph or the mesh. A common one is a Mesh Attribute that names no attribute on the points.

## Support

Report problems at https://github.com/krojew/GPUSkinnedFoliage/issues.
