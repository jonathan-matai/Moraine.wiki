`"fileType" : "MORAINE_SHADER"` : This line is necessary for the application to regcognize .json file as a shader descriptor file

## Shader Input
### Vertex Input
Vertex input is defined in the following struct
```
"vertexBindings":
[
    {
        "locations":
        [
            {
                "type": "float3",
                "offset": 0
            },
            {
                "type": "float",
                "offset": 16
            }
        ],
        "inputRate": "vertex",
        "stride": 20
    },
    {
        "locations":
        [
            {
                "type": "float4x4",
                "offset": 0
            }
        ],
        "inputRate": "instance",
        "stride": 64
    }
]
```
`"vertexBindings"` is an array of structs containig following members
- `"locations"` is an array of locations
- `"inputRate"` Specifies whether this input changes per Vertex `"vertex"` or per Instance `"instance"`
- `"stride"` is the stride between each vertex

`"locations"` is an array of structs containing following members
- `"type"` is the type of the variable
- `"offset"` is the per-vertex/per-instance offset of the location in bytes

### Descriptor Input
Descriptor input is defined in the following struct
```
"descriptorBindings":
[
    [
        {
            "type": "combinedImageSampler",
            "elementCount": 3,
            "stage": "fragmentShader"
            "unnormalizedUVs": true
        },
        {
            "type": "constantBuffer",
            "stage": "fragmentShader"
        }
    ],
    [
        {
            "type": "storageBuffer",
            "elementCount": 1,
            "stage": "vertexShader"
        }
    ]
]
```
`"descriptorBindings"` is an array of Descriptor Sets.

Each descriptor set is an array of bindings.

- `"type"` is the type of the variable
- `"elementCount"` is the array size for arrays. If this field is not defined, one element is created
- `"stage"` is the Shader Stage the binding is used in
- `"unnormalizedUVs"`: When set to true, UVs are given in pexels not normalized


### Variable Types
- **"floatN"**:   a n-component float vector
- **"intN"**:     a n-component int vector
- **"uintN"**:    a n-component uint vector
- **"float"**:    a float
- **"int"**:      an integer
- **"uint"**:     an unsigned integer
- **"floatNxM"**: a N by M float matrix
- **"combinedImageSampler"** a combined image sampler
- **"constantBuffer"** a constant buffer
- **"constantArray"** a constant buffer array
- **"storageBuffer"** a storage buffer

## Shader Stages
Shader stages are described using the following struct
```
"vertexShader" :
{
    "glslSource"    : "sourceCode.vert",
    "spirvVulkan"   : "copiledBinary.vert.spv"
}
```
`"glslSource"` is only neccessary for compilation and can be removed afterwards

In the same way, all Shader Stages are desribed:
- "vertexShader"
- "fragmentShader"
- ...

## Other settings

`"topology"` : The topolgy used for rendering. Can be one of the following values:
- pointList
- lineList
- lineStrip
- triangleList
- triangleStrip
- triangleFan
- lineListAdj
- lineStripAdj
- triangleListAdj
- triangleStripAdj
- patchList

`"polygonMode"` : Can be one of the following values:
- fill
- line
- point

`"backfaceCulling"` : Specifies whether backface (counter-clockwise) culling is enabled, can be `true` or `false`

`"lineWidth"` : The line width in pixels

`"multiSampling"` : A value between 0 and 1 describing how strong textures should be smoothed. Requires MSAA to be enabled.

`"depthTest"` : If depth buffering is used, set this to `true` otherwise to `false`

`"blending"` : If blending is used, set this to `true` otherwise to `false`
