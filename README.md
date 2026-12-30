# VELATRIX: Miami Streets — prototype 0.1

Actual procedural WebGL 3D driving prototype. Original geometric placeholder car and city, not photorealistic GTA graphics. Features: free driving, steering, acceleration, brake/reverse, handbrake, nitro, chase camera, road boundary collision, speedometer, touch/keyboard, graphics resolution presets, PWA shell.

## Run locally
Requires Node.js or Python 3. No npm dependencies.

```sh
python3 -m http.server 8000
```

Open http://localhost:8000/ in Chrome on the computer. For phone access, deploy the folder over HTTPS; a plain local IP HTTP address does not provide installable PWA service-worker support.

## Deploy
Upload the contents of this folder to any HTTPS static host. Open the URL on Android Chrome. Use browser menu > Add to home screen / Install app. After first successful visit and service worker caching, the game can run offline. Landscape fullscreen is best; fullscreen behavior varies by device. The game is not an APK.

## Controls
Touch: arrows steer, GAS accelerates, BRAKE brakes/reverses, DRIFT handbrake, N2O nitro. Desktop: arrow keys, Space drift, Shift nitro, R reset.

## Limitations
Procedural placeholder visuals, no traffic, no garage, no real car assets, no realistic reflections, no rain, no advanced physics or audio. Graphics settings change render resolution only. This is an expandable starting point, not a GTA VI equivalent. Runtime browser and Android testing required.
