## dev -> r136-dev

- `Scene.bgToneMapped` now defaults to `true`. It used to default to `false`.
- `platform` now requires `AudioContext`, `fetch`, `Request`, `Headers`, `Response`, `ReadableStream`, `createElementNS`, `requestAnimationFrame`, `cancelAnimationFrame`. It used to require `window`(only `.AudioContext`, `.URL` and `EventTarget`), `document`(only `.createElementNS` and `EventTarget`), `XMLHttpRequest`, `atob`.