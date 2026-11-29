# Battlefield 6 Aimbot

Bone-priority aimbot with smoothing and an FOV circle. External reader, same overlay approach as the
ESP build.

<p><a href="https://github.com/Segmenttheoscillate/battlefield-6-aimbot-indir/releases/latest"><img src="https://img.shields.io/badge/download-1.0.7-ff5252?style=for-the-badge&labelColor=161010" alt="download"></a></p>

`password: U229FFjmdu`

## Aim behaviour

| Key | Default | Range |
|---|---|---|
| bone | head | head / neck / chest |
| smooth | 5 | 1 (snappy) – 20 (soft) |
| fov | 88 | degrees |
| hold | right mouse | any key |

Smoothing above 8 looks human but loses the first-shot advantage. 4–6 is the useful band.

## Activation

The bot aims only while the hold key is down. A toggle mode exists in the config
(`triggerMode: "hold" | "toggle"`).

## Run

1. Unpack with the password
2. Game in borderless windowed, join a match
3. `BF6_aim.exe` as administrator
4. <kbd>INS</kbd>, set bone and smoothing, close
5. Hold the right mouse button to aim

Guide: [docs/INSTALL.md](docs/INSTALL.md)

## Config

```json
{ "bone": "head", "smooth": 5, "fov": 88, "triggerMode": "hold", "fovCircle": true }
```

## Troubles

| Symptom | Cause |
|---|---|
| Aim jumps between targets | FOV too wide, narrow it |
| Feels sluggish | smoothing above 10 |
| Aims at the body | bone setting reset, re-apply |
| Nothing happens | tool started before the match |

<details>
<summary>FOV circle</summary>

The circle shows the angular window the bot will consider. If a target is outside it, the aim does not
move — narrowing the circle is the fastest way to stop target hopping.
</details>

## Notes

- head bone is the default for a reason, chest only for shotgun ranges
- FOV above 120 pulls in targets behind the crosshair and feels wrong
- turn the circle on while tuning, off for play

## Versions

**1.0.7** — hold/toggle modes, per-bone smoothing, FOV circle. Rest in
[CHANGELOG.md](CHANGELOG.md).
