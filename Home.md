Flint is a high performance, low-level, OOP based, cross-platform graphics API. The API abstracts out new generation backend APIs (ie: Vulkan, Directx 12, ...) and allows applications to be ported to multiple platforms, without the hustle of abstractions.

# How is it designed?
Flint does not support dynamic API switching. Meaning that the backend API is selected at compile time. Wrappers can be made using inheritance from the user's end but Flint natively does not support that.

# Architecture
Everything is based on the `FInstance` object. Using this, the client (the user/ host application) can create a `FDisplay` or a `FDevice` object. `FDisplay` does not have any parent-properties. It holds information about a single display/ window. The `FDevice` object in the other hand is the basis of all the assets.

Using the `FDevice` object, the client can create,
* `FBuffer` objects.
* `FImage` objects.
* `FSampler` objects.
* `FScreenBoundRenderTarget` objects.
* `FOffScreenRenderTarget` objects.
* `FCommandBufferList` objects.

### *FScreenBoundRenderTarget* and *FOffScreenRenderTarget*
`FScreenBoundRenderTarget` object uses a `FDevice`, `FDisplay` and buffer count. These objects draws to a frame and displays it to a given window. Now remember, a display **cannot** be shared among multiple render targets.

`FOffScreenRenderTarget` object is mainly used for computations (ie: Shadow maps, Light calculations, ...). Unlike screen bound RTs, these objects only use a device and a buffer count only as it does not render images to a display. Instead it stores the computed image to a `FPostProcessContainer` object, which is similar to the `FImage` object. The client can then use this data for rendering.

Another point to mention is the pipeline objects. There are three main pipeline types,
* Graphics Pipeline: Uses rasterization to draw.
* Compute Pipeline: For compute purposes.
* Ray Tracing Pipeline: Uses ray tracing to draw. Might not be supported on some devices in which the compute pipeline might be needed for software based raytacing.

Here these three pipeline types are there for the two render targets,
* `FScreenBoundGraphcisPipeline`: for screen bound RT.
* `FOffScreenGraphicsPipeline`: for off screen RT.

## !Under Construction!