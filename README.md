# The Videogame #228

A 3D platformer made in **Unreal Engine 5.7** using **Blueprints only** (no C++).
Final project for the Unreal Engine 1 course (GameLab, KBTU, Fall 2026).

**Developer:** Krivenko Rostislav

## Links

- Packaged Windows build: see [Releases](../../releases) (`TheVideogame228_Build.zip`)
- Full gameplay video: https://youtu.be/zc1725IEc0I
- Final project levels video (Upside Down + Museum): https://youtu.be/IZxRL231HfU

## How to play the build

1. Download and unzip `TheVideogame228_Build.zip`.
2. Run `TheVideogame228.exe`.
3. Choose a mode in the main menu: **Play**, **Upside Down** or **Museum**.

**Controls:** WASD - move, Space - jump, Mouse - camera, E - interact.

## How to open the project

1. Install Unreal Engine **5.7**.
2. Clone the repository and open `Level1_08_09_26.uproject`.
3. The first launch compiles shaders and can take a while.
4. Start from the `MainMenu` map.

## Levels

| Level | Description |
|---|---|
| MainMenu | Start screen with access to all modes |
| Zero_Level | Introduction level |
| First_Level | Main gameplay level: hazards, enemies, collectibles, spline camera and spline hazard |
| BossArena | Boss fight with the excavator B.I.G. D.I.G. 1337 |
| RewardLevel | Buy a car with collected coins, YOU WIN screen |
| **UpsideDown_Level** | Final project: synthwave 2.5D version of the game |
| **Museum_Level** | Final project: interactive exhibition and credits |

## Final project levels

### Upside Down Level
A short alternative version of the game in a neon synthwave style.
- 2.5D side camera with movement locked to one plane
- Custom materials: neon edge platforms, Fresnel rim glow, world-space grid with distance fade, procedural synthwave sun
- Fog, post process (bloom, chromatic aberration, film grain, vignette) and colour language: cyan = safe, orange = moving, pink = danger
- Five sections: moving platforms, enemy stomp jumps, spikes, rolling pipe chase with a breakable barricade, and a Glitch Zone that rolls the camera 180 degrees
- Collectibles, checkpoints, death and respawn, Good Job dialog with return to the main menu

### Museum (Showcase and Credits)
A gallery with six halls and signs for every exhibit:
1. Collectibles - coin, shield, jump boost, extra life, collectible spawner
2. Hazards - spikes, roller, rolling pipe and breakable barricade, kill zone, checkpoint
3. Enemies and Boss - patrol enemies that can be stomped, animated boss showcase (slam, stun, spin)
4. Systems and Cameras - moving platforms, Glitch Zone corridor, spline camera path, car showroom
5. Materials Gallery - custom materials and texture library
6. Credits - game info, level screenshots, asset credits and exit portal to the menu

## Credits

- Developer: Krivenko Rostislav
- AI assistant: Claude (Anthropic) - idea consultant and help with tricky problems
- Construction Site VOL.1 - Dekogon Studios
- Misc Props UB Free Pack - UB
- Concrete 07 Scanned Materials - ScansMatter
- Pack Bonus Textures - Lord Enot Store
- Stylized NYC Street Props - Entroverse Lab
- Vehicle Variety Pack - Epic Games
- Sci-Fi Trooper Man v.3 - ProMaxx Studio
- Paragon: Wraith (sound) - Epic Games
- Whisper - Leks
- Dead Bodies Sitting and Lying Poses - nikoff
- Free Animation Pack - Gamma Studio
- Perfect Fire VFX - Vefects
- 50 Free Game Sounds Pack - PlaceHolder Inc
- Boss music: Magic Dance - I'm Gonna Fight Still Breathing
- Third Person Template and Level Prototyping - Epic Games
