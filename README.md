# ActuallyPlayable+

## Description

This modification makes the first ever version of Minecraft (rd-132211) actually playable. It adds essential features such as a functional inventory, custom block textures, a dedicated block system, and a survival mode foundation.

## Features

- Full 9‑slot inventory with proper atlas texture slots
- 3D hand holding the currently selected block (animated on use)
- Correct block textures for wood (top/bottom vs sides) and grass/dirt
- Balanced block hardness – stone cannot be broken instantly with bare hands
- Crack animation during block breaking
- Inventory item icons rendered directly from terrain.png
- Survival mode logic (place, break, collect items, basic crafting with C key)

## Requirements

- **Java 17** – the mod will not run on Java 8
- Clean Minecraft client **rd-132211** (official jar)
- **xdelta3** or **DeltaPatcher** to apply the patch
- A launcher that supports custom Java versions and instances (e.g. PolyMC, PrismLauncher, MultiMC or any fork)

## Installation
**Warning! this is currently not done, wait while we release the xdelta file in releases and then we make a better guide it may be innacurate for now.**
### Step 1 – Obtain a clean client jar

Download the official `rd-132211` version through your launcher. Locate the `minecraft.jar` file inside the version folder (usually `.minecraft/versions/rd-132211/`).

### Step 2 – Apply the patch

Use either xdelta3 (command line) or DeltaPatcher (GUI).

**Using xdelta3:**
```bash
xdelta3 -d -s minecraft.jar ActuallyPlayablePlus.xdelta actuallyplayable.jar
```

**Using DeltaPatcher:**
- Open DeltaPatcher
- Set `Original file` to the clean `minecraft.jar`
- Set `XDelta patch` to `ActuallyPlayablePlus.xdelta`
- Set `Output file` to `actuallyplayable.jar`
- Click `Apply patch`

### Step 3 – Create a launcher instance

1. In your launcher (PolyMC, PrismLauncher, MultiMC), create a new instance with **Java 17**.
2. Replace the instance's jar file with the patched `actuallyplayable.jar` (or rename the patched jar to match the instance's name, e.g. `rd-132211.jar`).
3. If the launcher does not automatically pick up natives, copy the original `natives` folder from the clean version into the instance folder.

### Alternative (standalone, without launcher)

Place `actuallyplayable.jar` and the `lib` folder (containing all required libraries) in the same directory, then run:

```bash
java -cp "actuallyplayable.jar;lib/*" com.mojang.rubydung.RubyDung
```

## Screenshots

<img width="1579" height="857" alt="screenshot1" src="https://github.com/user-attachments/assets/4aacfb18-1d50-407d-aa28-888f9bc5a1bd" />
<img width="1581" height="861" alt="screenshot2" src="https://github.com/user-attachments/assets/45c14a13-a96f-40ca-a3df-228771612fe5" />
<img width="1592" height="857" alt="screenshot3" src="https://github.com/user-attachments/assets/8de0e74a-f2de-4a65-bd65-a91e60866594" />


## Planned Features (Roadmap)

| Feature | Status |
|---------|--------|
| Mobs | Planned |
| Crafting | Planned |
| Tools | Planned |
| Bobbing (view/hand sway) | Planned |
| New blocks | Planned |

## Support

For bug reports and suggestions, please use the **GitHub Issues** section. A dedicated Discord server will be created in the future – stay tuned.

## Legal Notice

This modification is **not affiliated** with Mojang Studios or Microsoft. You must own a legitimate copy of Minecraft rd-132211. The patch file (`ActuallyPlayablePlus.xdelta`) contains only the differences between the original client and the modified version; the original client is **not** distributed.
