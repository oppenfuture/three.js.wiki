## dev -> r136-dev

**NOTE**: We still support HDR workflow without floating point texture extensions. You need to set `RGBELoader` and `HDRCubeTextureLoader`'s data type to `UnsignedByteType`.

Besides [Migration Guide](https://github.com/mrdoob/three.js/wiki/Migration-Guide#r115--r116) r115 -> r136:

- `Scene.bgToneMapped` now defaults to `true`. It used to default to `false`.
- `platform` now requires `AudioContext`, `fetch`, `Request`, `Headers`, `createElementNS`, `requestAnimationFrame`, `cancelAnimationFrame`. It used to require `window`(only `.AudioContext`, `.URL` and `EventTarget`), `document`(only `.createElementNS` and `EventTarget`), `XMLHttpRequest`, `atob`.
- `lowerNormalMap` of `MeshStandardMaterial` no longer affects uv transform.
- `f90` of `MeshPhysicalMaterial` is removed(TBD).