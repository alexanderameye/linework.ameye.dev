---
permalink: compatibility/
---

Check if Linework will work in your project.

> [!success] Compatibility
>
> Linework is compatible with **Unity 6+** and the **Universal Render Pipeline**. Other combinations are not supported.
> Linework versions before 2.0.0 also work with Unity 2022, however support for Unity 2022 has been deprecated starting from version 2.0.0.

> [!warning] Known Limitations
>
> Please check [[../Known Limitations/Known Limitations|Known Limitations]] for an overview of known limitations of Linework that might be relevant to your project.

## Unity Versions

| Unity Version  | Status           |
| -------------- | ---------------- |
| 7.0            | ❔ not tested    |
| 6.7            | ❔ not tested    |
| 6.6            | ✅ supported     |
| 6.5            | ✅ supported     |
| 6.4            | ✅ supported     |
| 6.3            | ✅ supported     |
| 6.2            | ✅ supported     |
| 6.1            | ✅ supported     |
| 6.0            | ✅ supported     |
| 2023.x         | ❌ not supported |
| 2022.x         | ❌ not supported |
| other versions | ❌ not supported |

## Render Pipelines

| Pipeline                  | Status           |
| ------------------------- | ---------------- |
| Built-In (legacy)         | ❌ not supported |
| Light-Weight (deprecated) | ❌ not supported |
| Universal (URP)           | ✅ supported     |
| High-Definition (HDRP)    | ❌ not supported |

## Renderers

| Renderer               | Status           |
| ---------------------- | ---------------- |
| URP Universal Renderer | ✅ supported     |
| URP 2D Renderer        | ❌ not supported |
| DOTS Hybrid Renderer   | ✅ supported     |

## Platforms

| Platform         | Status                     |
| ---------------- | -------------------------- |
| Windows          | ✅ supported               |
| macOS            | ✅ supported               |
| Linux            | ❔ not tested              |
| Web              | ✅ supported               |
| iOS              | ✅ supported               |
| Android          | ❔ not tested              |
| Consoles         | ❔ not tested              |
| VR/AR            | ❔ not tested (See [[VR]]) |
| Apple Vision Pro | ❌ not supported           |

## Graphics APIs

| Graphics API | Status           |
| ------------ | ---------------- |
| Direct3D11   | ✅ supported     |
| Direct3D12   | ❔ not tested    |
| Metal        | ✅ supported     |
| OpenGLCore   | ❌ not supported |
| OpenGLES3    | ❔ not tested    |
| Vulkan       | ✅ supported     |

## Other

| Rendering Path | Status           |
| -------------- | ---------------- |
| Forward        | ✅ supported     |
| Forward +      | ✅ supported     |
| Deferred       | ❌ not supported |

| Color Space | Status        |
| ----------- | ------------- |
| Linear      | ✅ supported  |
| Gamma       | ❔ not tested |

## Other Assets

Linework should not run in any issues with other assets. If you encounter any issues, please see the [[Contact]] section to get in touch.
