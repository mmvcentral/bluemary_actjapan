# System Architecture Analysis

## Overview

Blue Mary 2K2 (bluemary_actjapan) is a KOF2002-style MUGEN character with multiple arrangement modes, MAX mode, and compatibility with Team Art of Fighting (龍虎の拳) character display.

---

## Fight Mode Architecture

### Mode Selection (Var 36)

| Var(36) | Mode | Palettes | Features |
|---------|------|----------|----------|
| 0 | Normal | 0–6 | Standard KOF2002 moveset |
| 1 | Arrange 1 | 7–9 | Alternate moves |
| 2 | Arrange 2 | 10–12 | MAX mode, GC blowback, Team Dragon & Tiger |

### State File Mapping

- **st1** (MaryAct3rd_N.cns): Normal/Arrange states
- **st2** (MaryAct3rd_S.cns): Secondary state set
- **st3** (MaryAct3rd_H.cns): Tertiary state set
- **st4** (MaryAct3rd_AI.cns): AI behavior

---

## Skill Architecture

### Special Moves (State Ranges)

| State | Move | Command | Notes |
|-------|------|---------|-------|
| 970 | Real Counter | D,DB,B + X/Y | Requires Var(30)=0 |
| 1000 | Back Drop Real (98) | F,DF,D,DB,B,F + X/Y | Var(36)!=0 |
| 1050 | Head Crash | B,DB,D,DF,F + B (from 970) | Var(36)!=0 |
| 1100 | Spin Fall (X) | D,DF,F + X | |
| 1120 | M. Spider (from Spin Fall hit) | D,DF,F + X/Y on hit | State 1105/1155 |
| 1150 | Spin Fall (Y) | D,DF,F + Y | |
| 1200 | Straight Slicer (A) | B,F + A | |
| 1220 | Straight Slicer (B) | B,F + B | |
| 1300 | Vertical Arrow (A) | F,D,DF + A | M. Snatcher variant |
| 1350 | Vertical Arrow (B) | F,D,DF + B | |
| 1400 | M. Reverse Face Lock | D,DB,B + A | Var(30)=0 |
| 1500 | M. Head Buster | D,DB,B + B | Var(30)=0 |
| 1900 | Head Crash 98 | F,DF,D,DB,B,F + A/B | Var(36)!=0 |

### Super Arts (State Ranges)

| State | Move | Power Cost | Conditions |
|-------|------|------------|------------|
| 3100 | M. Dynamite Swing | 1000 | |
| 3200 | M. Splash Rose (X) | 1000 | |
| 3205 | M. Splash Rose (Y) | 1000 | |
| 3300 | M. Dynamite Swing MAX | 2000 | Var(32)!=0 |
| 3400 | M. Typhoon (MAX2) | 2000 | Life<=Var(7), Var(32)!=0 |
| 3600 | M. Twister Rose (MAX) | 2000 | Var(32)!=0 |

### Counter-Party Animations

- **Real Counter (970)** → Back Drop Real (1000) or Head Crash (1050) on follow-up input
- **Spin Fall (1100/1150)** → M. Spider (1120) on MoveHit during air state
- **Dangerous Spider** — Null/disabled; would transition to 1800/1810 on Spin Fall hit during states 500–530

---

## Animation Mapping

### Basic Actions (AIR)

- **0**: Stand
- **5**: Turn
- **6**: Crouch turn
- **11**: Crouch
- **20/21**: Walk fwd/back
- **100**: Dash
- **101**: Dash stop
- **195**: Taunt

### Attack Animations

- **200–235**: Standing normals (close/far)
- **400–430**: Crouching normals
- **500–530**: Jump normals
- **600**: Blowback attack
- **610**: Air blowback
- **700**: Hammer Arch (cancel)
- **710**: Hammer Arch
- **720**: Climbing Arrow (disabled)
- **730**: Double Rolling

### Helper System

- **Helper 7999**: AI controller
- **Helper 7100, 7200, 7300**: Special move helpers (follow-up damage scaling via fVar(38))
- **Helper 8888**: MAX mode / Striker helper
- **Explod 8500, 8501, 8520**: MAX mode timer display
- **Explod 8600, 8601**: Alternate timer (Arrange 2)

---

## Variable Reference

| Var | Purpose |
|-----|---------|
| 1 | Special gauge position (0: bottom, 1: top) |
| 3 | Hit count / attack correction |
| 4 | GC evade window (15 frames) |
| 7 | MAX2 life limiter |
| 11 | Dive-in flag |
| 12 | CPU difficulty |
| 13 | Counter hit flag |
| 15 | Super follow-up block |
| 20–23 | Hit count scaling |
| 25 | Jump direction flag |
| 26 | Ground state flag |
| 28 | Hold down flag |
| 29 | Normal move follow-up block |
| 30 | Quick MAX / recovery |
| 31 | Strong combo |
| 32 | MAX mode (0/1/2) |
| 36 | Arrangement mode |
| 37 | ST call state clear |
| 38 | fVar(38) — follow-up damage scale |
| 40, 41 | Striker helpers |
| 43 | PowerAdd modifier (Arrange 2: +40) |
| 44, 45 | Juggle control |
| 48 | Blowback counter hit timer |
| 49 | Small explosion target ID |

| fVar | Purpose |
|------|---------|
| 2 | Power cost modifier (1000 in MAX) |
| 31 | Striker consumption limit |
| 32 | MAX use flag |
| 33 | MAX mode timer |
| 38 | Follow-up damage scale (0.65–0.85) |

---

## Compatibility

- **TsMUGEN004**: Striker and reserved variable support
- **Team Dragon & Tiger (龍虎の拳)**: Character display compatibility in Arrange 2
- **GC blowback**: Deals damage (unlike base KOF)
