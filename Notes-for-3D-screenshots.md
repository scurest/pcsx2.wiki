These are some scattered notes for the rough draft of a 3D screenshot feature in PCSX2.
A working ripper is offered, but it should be considered prototype quality only.

The code can be found in the [`feature/3d-screenshot`](https://github.com/scurest/pcsx2/tree/feature/3d-screenshot) branch.

## Instructions for taking a 3D screenshot

1. Download the [latest release](https://github.com/scurest/pcsx2/releases/tag/latest-3d-screenshot). Extract and run the included PCSX2. Do any normal setup (install BIOS files, configure controllers).

2. Play a game until something you want to rip is on-screen.

> [!IMPORTANT]   
> 3D screenshots only work in the Software renderer!
> Ensure **Settings ‣ Graphics ‣ Renderer** is set to "Software".
> You can also toggle it with **Tools ‣ Toggle Software Rendering**.

3. To take a shot, pick **Tools ‣ Save Single Frame GS Dump** from the menu, or press <kbd>Shift</kbd>+<kbd>F8</kbd>.
If emulation is paused, you won't get the shot until you unpause.

4. Open your data directory with **Tools ‣ Open Data Directory**.
The OBJ file and textures are located under `<DATA DIRECTORY>/snaps/screenshots_3d/<GAME NAME>/`.

## Importing into Blender

Import the OBJ into Blender.
A scale like 0.01 is usually a good starting point.
You will also want to enable the **Vertex Groups** option.

The model will usually be too big to see.
You can either keep manually guessing scales until you find one that works, or you can run this script after import to automatically scale to a reasonable size.

```py
# Tested with Blender 3.6
import bpy
from mathutils import Vector

# Scale so AABB fits in a cube this size
target_size = 10

obs = bpy.context.selected_objects
if obs:
    bounds = [ob.matrix_world @ Vector(bound) for ob in obs for bound in ob.bound_box]
    maxs = [max(bound[i] for bound in bounds) for i in range(3)]
    mins = [min(bound[i] for bound in bounds) for i in range(3)]
    max_axis = max(maxs[i] - mins[i] for i in range(3))
    for ob in obs:
        ob.scale *= target_size / max_axis
```

Then use **View ‣ Frame All** (hotkey: <kbd>Home</kbd>) to fit it in view.

## Culled polygons

There are two vertex groups in the model.
"Normal" is what the PS2 would have actually drawn and "Culled" is polys it would have skipped.
This lets you choose if you want to deal with the culled tris or not.

![](vertex-groups.png)

(If you don't have vertex groups, you forgot to enable the **Vertex Groups** option when you imported.)

Rips are often easier to work with *without* the culled tris, at least at first.
To get rid of them, enter Edit Mode, select everything in the "Culled" group, and hide or delete it.
Finding the model in the viewer can often be easier with the culled polys hidden too, even if you want to unhide them later.

A typical example:

![](normal-and-culled.png)

Culled tris consist of:

1. Tris that were offscreen. You want these.
2. If the game uses backface culling, tris that were backfacing. You want these.
3. Garbage tris. You don't want these.

Example: Chulip. Uses backface culling. Minimal garbage.

![](chulip-culled.png)

Example: FF12. Doesn't use backface culling. Garbage on characters. Probably easier to delete "Culled".

![](ff12-culled.png)

Example: Kingdom Hearts. Uses backface culling. Lots of environment garbage, but character models are clean.

![](kh-culled.jpg)

## Selecting by material

Selecting by material and deleting is a good way to clean up lots of unwanted tris (eg. skyboxes, shadows).

You can also use select by material to find a particular object in the scene

1. Search for a texture that object uses in the dump directory.
2. Find the material with the same name in mesh's material list.
3. Select polys by material.
4. Do **View ‣ Frame Selected**.

Example: Characters models appear to be missing in Klonoa 2, but they are actually just in a weird location and can be found this way.

## Depth axis stretched

Models will always be stretched along the depth axis (global Y, local Z in Blender).
You will need to scale it by sight until it looks right.

I usually view it from above and look for something that should be circular to use as a reference.

## Vertex Color

RGB vertex colors are exported for shading.
Vertex alpha is NOT exported (not supported by OBJ).

The PS2 usually uses the same modulate formula as the PS1 to combine the vertex color and texture, so I'm just using [the PS1 Blender script](https://raw.githubusercontent.com/scurest/blender-ps1-shader/master/ps1ify.py) to set the Blender shaders.

![](vertex-color.jpg)

## No Normals

There are no normals in the OBJ.
Normals are never submitted to the GS, only the vertex colors they are turned into.

## Texture alpha channel expansion

PS2 uses the modulate formula `2 * vertexAlpha * textureAlpha` for the alpha channel.
Many games bake a factor of 0.5 into the texture's alpha channel, effectively removing the factor of 2.
This means many textures which morally "should" be opaque actually have Alpha=50%.

To fix this, we automatically expand the original range of the alpha channel to cover the full 0-255 range.

![](alpha-expansion.png)

The "-XA128" in the filename means "expanded alpha from an original maximum value of 128".

"-XA0" means the original alpha channel was entirely 0 and was replaced with 255 everywhere.

## Bad face orientation

Face orientations are often wrong.
A common pattern is this alternating "checkering" of backwards tris:

![](face-orientation.png)

This pattern is caused by triangle strips: each tri in a strip alternates orientation.
I made an attempt to handle this, which made each strip consistent but unfortunately did not make them correct, so I abandoned it.

## How it works

Games perform vertex shading on the PS2's vector units (or, less efficiently, the CPU) and submit the resulting vertices to the GS (Graphics Synthesizer, the PS2's GPU).

The ripper sits in front of the GS and only sees the vertices submitted to it.
There is no visibility into the vector units/vertex shading, which do not appear to have any obvious edges for a ripper to get traction on, such as the PS1's RTPS/NCLIP operations.

### Positions

Positional data for a vertex available at the GS comprises

* XY, the vertex coordinate in screen pixels.
* Z, the depth value to be written into the depth buffer.
* Q. This should generally be 1/z, where z is the original z value the depth was computed from, which is needed by the GS for perspective-correct UV interpolation.

Expecting that games translate and squish the camera-space viewing volume to fit a standard frustum, then do a perspective divide to convert to orthographic projection, we recover z as 1/Q and use this to undo the perspective divide on XY.

However we are unable to undo the squishing of the camera-space, resulting in the different scales on the XY and Z axes, and the reliance on 1/z breaks down near the origin as we approach division by zero.

No use is currently made of the Z/depth value.

### Culling

The GS can cull tris, but does not perform the cull test itself.
Instead each tri is submitted with a bit that tells if it should be culled.
The ripper gets culled tris by simply ignoring this bit (note that this changes the behavior of the GS when the ripper is running).

(The reason for this design vis-à-vis just not submitted the culled tris at all appears to be that you can keep the same topology, ie. keep precomputed triangle strips going.
However, some games (Dawn of Mana) do actually appear to just not submit backfacing tris at all.)

Note that not all culled tris are culled because they are backfacing.
For example, suppose you want to end one triangle strip and start another.
A game can simply submit both lists one after another as one strip.
Normally this would result in two "garbage" tris joining the two strips, but the game can simply mark those two tris for culling.

## Big Open Problems

1. Can recovery of the 3D positions be improved? Can the "jumble of culled garbage" near the origin be fixed?
2. Can we automatically distinguish and omit garbage from the culled tris?
3. Can we automatically determine the correct face orientations?
4. Export more information for shading (vertex alpha, texture wrapping, etc.) and write a script for PS2 Blender shaders.
