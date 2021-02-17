### HFX Language
This page contains reference and example for the HFX files - a superset of shading languages.

## Properties

```
properties {
   albedo_texture("Albedo", 2D) = ""
   scale("Scale", Float) = 16.0
}
```

## Layouts

### Vertex declarations
```
vertex main3DPositionNormal {
   binding 0 12 vertex
   binding 1 12 vertex
   binding 3 64 instance

   attribute float3 Position 0 0 0
   attribute float3 Normal 1 1 0
   attribute float4 InstanceTransform 3 3 0
   attribute float4 InstanceTransform 3 4 16
   attribute float4 InstanceTransform 3 5 32
   attribute float4 InstanceTransform 3 6 48
}
```

### Resource Layouts
```
list gbuffer {
    cbuffer ViewConstants ViewConstants;
    texture2D albedo;
    sampler2D linear_sampler
}
```

## Samplers
```
sampler_states {
    state linear_sampler {
        Filter MinMagMipLinear
        AddressU Clamp
        AddressV Clamp
    }
}

```

## Render States
```
render_states {
    state main {
        Cull Back
        ZTest LEqual
        ZWrite On
    }

    state linesZTest {
        Cull None
        ZTest LEqual
        ZWrite Off
        BlendMode Alpha
    }
}
```
## Shader Code
```
glsl PositionOnly {

    #pragma include "Platform.h"

    #if defined VERTEX

    layout (location = 0) in vec3 Position;

    layout (std140, binding=0) uniform ViewConstants { 
        mat4                    view_projection_matrix;
        mat4                    projection_matrix;
        vec4                    resolution;
    };

    void main()
    {
        gl_Position = view_projection_matrix * vec4(Position.xyz, 1.0f);
    }
    out vec4 vTexCoord;

    #endif // VERTEX

    #if defined FRAGMENT

    layout (location = 0) out vec4 Out_Color;
    
    void main()
    {
        Out_Color = vec4(1,1,1,1);
    }
    #endif // FRAGMENT
}
```
## Passes

For standard vertex/fragment shader rendering:
```
pass GBuffer {
    resources = gbuffer
    render_states = main
    vertex_layout = gbuffer
    vertex = GBuffer_V
    fragment = GBuffer_F
}
```

For compute shader:
```
pass transmittance_lut {
    dispatch = 32, 32, 1
    resources = LocalCompute
    compute = transmittance_lut
}
```

