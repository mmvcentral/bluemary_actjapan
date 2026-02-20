# Blue Mary 2K2 (bluemary_actjapan)

## Introduction

**Character name:** Blue Mary (Mary Mary PX)  
**Source:** The King of Fighters 2002  
**Original creator:** ActJapan  
**Version:** 1.09  
**MUGEN version:** 1.0.4.14  
**Completion:** 97%

This character is a MUGEN edit of Blue Mary from *The King of Fighters 2002*. It is based on TESTP's *Blue Mary / KOF99* character and has been modified into a KOF2002-style arrangement.

### Character Storyline

Blue Mary (Mary Ryan) is a private investigator and former mercenary from the *Fatal Fury* and *The King of Fighters* series. She uses a hybrid fighting style combining Sambo, Aikido, and street fighting. In KOF 2002, she appears as part of the Fatal Fury Team and retains her signature grappling and counter-based moveset.

---

## Documentation Index

- [docs/log.md](docs/log.md) — Creator update history and changelog
- [docs/TRANSLATION.md](docs/TRANSLATION.md) — Japanese-to-English translation table for comments in CNS, CMD, and DEF files
- [docs/architecture.md](docs/architecture.md) — System architecture analysis (fight modes, skills, animations)

---

## System Architecture

### Fight Modes

The character supports two arrangement modes controlled by `Var(36)`:

| Value | Mode | Description |
|-------|------|-------------|
| 0 | Normal | Standard KOF2002-style play |
| 1 | Arrange 1 | Alternate move set (palettes 7–9) |
| 2 | Arrange 2 | Extended features including MAX mode, GC blowback, Team Dragon & Tiger compatibility (palettes 10–12) |

### Key Variables

- **Var(30)** — Quick MAX mode / recovery flag
- **Var(31)** — Strong combo flag
- **Var(32)** — MAX mode active (1 = active, 2 = ending)
- **Var(36)** — Arrangement mode (0/1/2)
- **Var(44), Var(45)** — Juggle control
- **fVar(2)** — Power cost modifier for supers (1000 in MAX mode)
- **fVar(33)** — MAX mode timer

### Special Moves

| Command Name | Move | Input | State |
|--------------|------|-------|-------|
| Vertical_a/b | Vertical Arrow / M. Snatcher | F,D,DF + A/B | 1300/1350 |
| Spinfall_x/y | Spin Fall / M. Spider | D,DF,F + X/Y | 1100/1150 |
| Slicer_a/b | Straight Slicer | B,F + A/B | 1200/1220 |
| Crouch_a/b | Club Clutch | D,DF,F + A/B | — |
| RealCtr_x/y | Real Counter | D,DB,B + X/Y | 970 |
| BkDrpReal_y | Back Drop Real | B,DB,D,DF,F + Y | 1000 |
| HdCsh_b | Head Crash | B,DB,D,DF,F + B | 1050 |
| BkDrpReal98_x/y | Back Drop Real 98 | F,DF,D,DB,B,F + X/Y | 1000 |
| HdCsh98_a/b | Head Crash 98 | F,DF,D,DB,B,F + A/B | 1900 |
| Reversal_a | M. Reverse Face Lock | D,DB,B + A | 1400 |
| Reversal_b | M. Head Buster | D,DB,B + B | 1500 |

### Super Arts

| Command | Move | Power | State |
|---------|------|-------|-------|
| MTyphoon | M. Typhoon (MAX2) | 2000+ | 3400 |
| DynamiteSwingMAX | M. Dynamite Swing MAX | 2000+ | 3300 |
| DynamiteSwing | M. Dynamite Swing | 1000+ | 3100 |
| SplashRose_MAX | M. Twister Rose (MAX) | 2000+ | 3600 |
| SplashRose_x/y | M. Splash Rose | 1000+ | 3200/3205 |

### Basic Throws

- **Victor Throw (P throw):** fwd_y / back_y — State 800
- **Head Throw (K throw):** fwd_b / back_b — State 850

### Blowback & Evasion

- **Blowback attack (by):** State 600 (ground), 610 (air)
- **Quick emergency evade:** gc_fwd (1000 power) — State 4000
- **Forward evade:** q_fwd — State 4050
- **Back evade:** q_back — State 4150
- **GC blowback:** by while guarding — State 4500

### File Structure

| File | Purpose |
|------|---------|
| bluemary_actjapan.def | Character definition, palettes, state files |
| MaryAct3rd_Public.cns | Common state logic, data, helpers |
| MaryAct3rd_N.cns | Normal/Arrange states (st1) |
| MaryAct3rd_S.cns | State set 2 |
| MaryAct3rd_H.cns | State set 3 |
| MaryAct3rd_AI.cns | AI behavior |
| MaryAct3rd.cmd | Command definitions and state -1 logic |
| MaryAct3rd.air | Animation definitions |

---

## License

This character is an edit by the original author. Ported characters may not be redistributed without permission. Modifications are allowed, but please contact the creator before publishing modified versions. Direct linking to files is discouraged.

---

*Creative Circle License — Edition from original author (ActJapan)*
