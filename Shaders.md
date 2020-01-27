We allow loading rendering shaders to be used on sprites and in the future even more things. The system closely matches Godot's system because, well, it's easy to implement.

# Defining a shader.

Shaders are defined through the prototype system. The arch-type you want is `shader`.
Shaders can be defined to load Godot shader source code, or use the preset shader options (aking to Godot's `CanvasItemMaterial`). This can be configured through the `kind` property of the prototype.

Every shader needs an ID for it to be referenced by. This can be set through the `id` property of the prototype.

## The `canvas` kind:

`canvas` matches Godot's `CanvasItemMaterial`. There are a whopping two properties:

* `blend_mode`: The way the object is drawn over the scene. These are the same as the [equivalent for Godot](https://godot.readthedocs.io/en/3.0/classes/class_canvasitemmaterial.html). Barring the naming being slightly different. Possible values are `mix`, `add`, `subtract`, `multiply` and `premultiplied_alpha`
* `light_mode`: The way the object interacts with light. Again equivalent to Godot's, with the values being `normal`, `unshaded` and `light_only`.

For example, the `unshaded` prototype used for computer displays:

```yml
- type: shader
  id: unshaded
  kind: canvas
  light_mode: unshaded
```


## The `source` kind:

`source` allows you to load shaders from source code. The source code used here is Godot's shading language, which you can read about [here](https://godot.readthedocs.io/en/3.0/tutorials/shading/shading_language.html).

`source` has one property, `path`, the path to a file containing the actual source code. Right now I settled on `.gdsl` for the file extension of these shaders.

## Stencil Test Parameters

Shader support stencil operations. This is an advanced rendering feature that can be useful for some things if you know what you're doing. The feature closely mimics the stencil parameters as exposed by OpenGL (and far as I can tell, Vulkan too). See [The OpenGL wiki](https://www.khronos.org/opengl/wiki/Stencil_Test) if you need a reference.

Stencil parameters are defined in a separate `stencil` object. As an example:

```yml
- type: shader
  id: stencilDraw
  kind: canvas
  stencil:
    ref: 1
    op: Keep
    func: NotEqual
```

Indeed, stencil parameters are independent from the shader `kind`.

The options are:

* `ref`: The reference to compare / write as passed to the second parameter of `glStencilFunc`.
* `ref`: The reference to compare / write as passed to the second parameter of `glStencilFunc`.
* `ref`: The reference to compare / write as passed to the second parameter of `glStencilFunc`.
