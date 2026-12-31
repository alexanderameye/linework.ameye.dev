---
permalink: known-limitations/
---

A list of known limitations in Linework. Have a question? Please [[1 Projects/Linework/Docs/Support/Contact|Contact]]
me.

See the [Discord Community](https://discord.com/invite/cFfQGzQdPn) to read additional support tickets and discussions submitted by users.

> [!warning] WebGL
>
> The WebGL is currently only supported for _Wide Outline_, _Surface Fill_, _Edge Detection_ and _Fast Outline_. _Soft Outline_ is not supported.

> [!warning] Alpha Cutout
>
> Alpha cutout is currently only supported for _Soft Outline_ and _Wide Outline_. _Fast Outline_, _Surface Fill_ and _Edge Detection_ are not supported. See [[../Features/Alpha Cutout|Alpha Cutout]] for more information.

> [!warning] GPU Instancing
>
> GPU instancing is currently only supported for _Fast Outline_, _Soft Outline_ and _Wide Outline_. _Surface Fill_ and _Edge Detection_ are not supported. See [[../Features/GPU Instancing|GPU Instancing]] for more information.

> [!warning] MSAA
>
> Having _Anti Aliasing (MSAA)_ enabled in the Universal Render Pipeline Asset may result in rendering artifacts. This will be resolved in a future update.

> [!warning] VR support
>
> See [[VR|VR]] for more information.

> [!warning] 2D and Sprites support
>
> Sprites and/or the URP 2D renderer are not currently supported See [[2D and Sprites]] for more information.

> [!warning] Temporal Anti-aliasing (TAA)
>
> If the outline is set to render _After Post Processing_, the outline will jitter more than the rest of the scene.

> [!warning] Volume System
>
> This asset has not been designed to work together with the _URP Volume System_.

> [!warning] Deferred Rendering
>
> Linework is not compatible with the deferred rendering mode.

> [!warning] Particles and Transparent Objects
>
> See [[Particles and Transparent Objects]] for more information.

> [!warning] Bleeding Outlines
>
> See [[Bleeding Outlines]] for more information.

> [!warning] Overlapping Outlines
>
> See [[Overlapping Outlines]] for more information.

> [!warning] Graphics.RenderMeshIndirect
>
> See [[Instanced Drawing]] for more information.
