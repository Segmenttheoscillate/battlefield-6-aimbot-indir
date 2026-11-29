# Install

## Need

- Windows 10 22H2 / 11 x64
- borderless windowed
- administrator rights

## Steps

1. Unpack with the README password
2. Launch the game, join a match
3. `BF6_aim.exe` as administrator
4. <kbd>INS</kbd>, set bone `head`, smoothing `5`, FOV `88`
5. Close the menu, hold right mouse to aim

## Settings

`config\aim.json`

```json
{ "bone": "head", "smooth": 5, "fov": 88, "triggerMode": "hold", "fovCircle": true }
```

`triggerMode` is `hold` or `toggle`. `smooth` runs 1 to 20, higher is softer.

## Tuning

1. Turn `fovCircle` on
2. Narrow the FOV until the circle covers roughly the screen centre
3. Play a match with `smooth` at 6, raise or lower by feel
4. Turn the circle off afterwards

## Problems

- Target hopping: FOV too wide
- Sluggish: smoothing above 10
- Body shots: bone setting reverted
- No reaction: started before the match
