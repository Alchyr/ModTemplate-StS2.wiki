This guide does not cover how to write shaders or the gdshader language. Refer to the [Godot Documentation](https://docs.godotengine.org/en/stable/tutorials/shaders/introduction_to_shaders.html) for more information.

# Loading Shaders

### Loading `.gdshader` files at runtime
You can load shaders at runtime like so
```cs
Shader MyShader = GD.Load<Shader>("res://<MODNAME>/shaders/my_shader.gdshader");
```
where `<MODNAME>` is the name of your mod.

### Re-Using base game shaders
You can also load exisiting shaders from the base game
```cs
Shader BaseGameShader = GD.Load<Shader>("res://shaders/hsv.gdshader"),
```

### Writing Shader Code in .cs files
if your shader is especially short, or you don't want your mod to include a `.pck` file, you can include the shader source code directly within your C# source code by setting the Shader's `Code` property to a string containing the shader's code.

```cs
private static readonly Shader TintShader = new Shader
    {
        Code =
            @"
shader_type canvas_item;

uniform vec4 tint_color : source_color = vec4(1.0);

void fragment() {
    vec4 color = COLOR;
    color.rgb *= tint_color.rgb;
    COLOR = color;
}
"};
```

# Applying Shaders

> [!NOTE]
> When applying shaders to anything in the base game, you will almost certainly need to look at the decompiled godot project to find where nodes are, so take a look at [Decompiling](Decompiling) with [GDRE tools](https://github.com/GDRETools/gdsdecomp) if you haven't already.

If you want to apply a shader to a single node that doesn't have an existing shader applied, the process is straightforward. Get a reference to the node and set its `Material` to a new `ShaderMaterial` with your shader.

```cs
node.Material = new ShaderMaterial() { Shader = MyShader };
```

To set shader uniforms, use `SetShaderParameter`

```cs
var material = new ShaderMaterial() { Shader = MyShader };
material.SetShaderParameter("is_wax", false);
node.Material = material;
```

If you want to apply a shader to a group of nodes, or a node that already has a shader applied, there are several options:

### CanvasGroup
You can wrap an existing node in a CanvasGroup and then apply your shader to the CanvasGroup. This won't work if any children of the target node are CanvasGroups.
TODO: code example
TODO: pros and cons


### SubViewport
You can wrap an existing node in a SubViewport and SubViewportContainer
TODO: code example
TODO: pros and cons


### BackBufferCopy
TODO


### Replace the Shader
You can replace a base game shader with one of your own. When doing this, make sure any uniforms that existed in the original shader also exist in your replacement shader.
TODO: code example

Pros
- best performance
Cons
- poor compatibility with other mods
- hard to reuse shader code

> [!NOTE]
> When using any approach that involves changing the scene tree, be careful that you don't break any references to that node in code. Nodes without a unique name (the % symbol in the godot editor) are more susceptible to this.

