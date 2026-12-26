# Comet 67P/Churyumov–Gerasimenko

Adapted from the [shape model by Mattias Malmer](https://planetary.org/articles/1212-new-shapemodel) (version of December 7, 2014), announced on [the author's blog](https://web.archive.org/web/20160324031854/http://mattias.malmer.nu/2014/12/new-shapemodel/) (archived copy).

**Shape model:** Copyright Mattias Malmer, CC BY-SA 3.0

**Source image credits**, as given by the author:

- ESA/Rosetta/NAVCAM
- ESA/Rosetta/MPS for OSIRIS Team MPS/UPD/LAM/IAA/SSO/INTA/UPM/DASP/IDA

**License:** [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/) ([full text](LICENSE.txt)), the same as the original.

## Files

| File | Contents |
|---|---|
| `comet-67p.obj`, `comet-67p.mtl` | The mesh in a common format (100,000 triangles, units in metres) |
| `probe-comet-67p.bin` | The same mesh in the format the app bundles |
| `probe-comet-67p-0.jpg` | Color texture |
| `probe-comet-67p-0-normal.jpg` | Tangent-space normal map |

## Changes from the original

- Reduced the number of triangles, and centered and rotated the shape.
- Unwrapped the surface and baked the original relief into a normal map.
- Added color and shading.
- Added small rocks, cracks and dust **from imagination**. They are not measured features, so do not use these files for science.

## Format of `probe-comet-67p.bin`

Little-endian. V = number of vertices, I = number of indices.

| Data | Type |
|---|---|
| `ORBYMESH` | 8 bytes |
| Version (1), number of parts (1) | 2 × UInt32 |
| Texture number (0), V, I | 3 × UInt32 |
| Position minimum, position span, UV minimum, UV span | 3 + 3 + 2 + 2 Float32 |
| Positions | V × 3 UInt16 (value ÷ 65535 × span + minimum) |
| Normals | V × 3 Int8 (value ÷ 127) |
| UVs, with the origin at the top left | V × 2 UInt16 (as positions) |
| Triangle indices | I × UInt16 |
