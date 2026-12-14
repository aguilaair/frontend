# fix/rgb-color-min-brightness-2271

Screenshots for home-assistant/frontend#56847. Gallery More Info light demo, light theme,
an RGB light in `color_mode: rgb` with `rgb_color: [1, 0, 0]` and `brightness: 255`.
Blue picked on the color wheel. The mock `light.turn_on` follows HA: `brightness_pct: 0`
turns the light off.

| File | Build | Service call sent | Result |
|---|---|---|---|
| `before.png` | `dev` (merge base 0302df6d2) | `light.turn_on {rgb_color: [0,0,255], brightness_pct: 0}` | light off |
| `after.png` | `fix/rgb-color-min-brightness-2271` (e3d9bf81a) | `light.turn_on {rgb_color: [0,0,1]}` | light on, `rgb_color: [0,0,1]`, brightness 255 |
