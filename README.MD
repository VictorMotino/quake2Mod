# Vic's BeatEmUp Mod - A Quake 2 Disaster 

## Overview
My mod transforms Quake II into a **beat 'em up style arcade game inspired by Streets of Rage. This is all about melee attacks, combos, and stamina management.

### Features
- **Melee Combat Only**: Both player and enemies fight exclusively with close-range attacks.
- **Player Moveset**:
  - Left Jab: **Q**
  - Right Jab: **E**
  - Heavy Punch: **R**
  - Slam (while airborne): **R in air**
  - Sweep Kick: **F**
- **Stamina System**:
  - UI stamina bar depletes as you attack.
  - Each move consumes stamina based on its power.
- **Combo System**:
  - Chain attacks to build combos (x1, x2, x3...)
  - Performance ranks from **C to S**.
  - Higher ranks reward stamina regeneration.
- **Power-Up Spawns**:
  - Speed Boost
  - Damage Boost
  - Stamina Boost
  - Defense Boost
  - N/A
---

## QUICK GUIDE
1. **Download or build the game DLL/SO**:
   - Windows: `gamex86.dll`
   - Linux/macOS: `gamex86.so`

2. **Create a mod folder** in your Quake II directory:
   quake2/
     baseq2/
     VicsBeatEmUpMod/
       gamex86.dll 
   

3. **Launch Quake II with the Mod**
   `
   quake2.exe +set game VicsBeatEmUpMod
   
   or
   
   ./quake2 +set game VicsBeatEmUpMod
  

---

## Controls
The following keys were bound for optimal play:
```cfg
bind q "cmd +jab"
bind e "cmd +jab"   // alternate jab
bind r "cmd +heavy"
bind f "cmd +kick"
bind H "cmd help"   // opens in-game help overlay
```

---

## How to Play
- Start a new game or load any map.
- Use melee attacks to defeat enemies—they only attack via melee and must get close.
- Manage your stamina bar.
- Chain attacks for combos and earn stamina rewards based on rank.
- Collect power-ups scattered around the map to boost your stats temporarily (15 secs each).
