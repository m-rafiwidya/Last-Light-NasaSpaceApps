# Last Light

A Moon mission design game set at the real Apollo 12 landing site, made for the
NASA Space Apps Challenge 2026 (challenge: Space Mission Design Game) by Team Tandborste.

## Play

Download the [latest release](https://github.com/m-rafiwidya/Last-Light-NasaSpaceApps/releases/latest)
for Windows, macOS or Linux.

To run from source, open `game/project.godot` in Godot 4.7 and press Play.

## Controls

| On foot | Rover (Kite) |
|---|---|
| Move: WASD | Drive: WASD |
| Look: mouse | Camera: C |
| Interact: E | Reset upright: F |
| | Lights: L |
| | Arm: R, then click to grab/release |

Every key can be rebound in Settings > Controls.

## Data sources

- **Terrain:** NASA LROC NAC elevation model of the Apollo 12 site (2 m sampling)
- **Gravity:** 1.62 m/s^2 (NASA Moon by the Numbers)
- **Sun/Earth positions:** NASA JPL Horizons
- **Star map:** ESA Gaia stars via NASA/Goddard Scientific Visualization Studio (Deep Star Maps 2020)

Simulated values are labelled in the game's Data Sources screen.

## AI disclosure

Code, 3D models (via Blender scripts), music and sound were made with Claude
(Anthropic) through Claude Code. Voices were generated with ElevenLabs, reading
lines written by the team.

## Team

- **Fahd Muhammad Zahid** (Institut Teknologi Bandung)
- **Muhammad Rafi Widyatama** (Universiti Malaya)
- **Faiq Haydar Dzikrullah Satriawan** (Monash University)

ORIGINAL PROTOTYPE: Rayhan Satrio Adi Nurdjaman, former team member (first-person base), see
[CREDITS.md](CREDITS.md).
