# Horror Puzzle Game - "The Fever Dream"

## Overview
A 3D horror puzzle game where a father falls into a deep illness-induced sleep and must solve mysterious puzzles throughout a nightmarish world to wake up.

## Story
The player character, a father, collapses from a mysterious illness. As he falls asleep, he finds himself in a haunting, distorted version of familiar places. To escape this nightmare and wake up, he must solve cryptic puzzles scattered throughout the environment. Each puzzle solved brings him closer to consciousness, but dark forces seem intent on keeping him asleep.

## Game Features
- **3D First-Person Exploration**: Navigate through eerie, horror-themed environments
- **Puzzle System**: Multiple types of puzzles (logic, pattern recognition, environmental)
- **Horror Atmosphere**: Ambient sounds, lighting, and visual effects to create tension
- **Progression System**: Solve puzzles to collect "awakening fragments" that track progress
- **Enemy Encounters**: Surreal creatures that can hinder or chase the player

## Project Structure
```
Content/
├── Blueprints/
│   ├── Player/
│   ├── Puzzles/
│   ├── Enemies/
│   └── Interactive/
├── Maps/
│   └── MainLevel/
├── Materials/
├── Meshes/
├── Sounds/
├── Characters/
└── Animations/

Source/
├── HorrorGame.Build.cs
├── HorrorGame.h
├── HorrorGame.cpp
├── Player/
│   ├── PlayerCharacter.h
│   └── PlayerCharacter.cpp
├── Puzzle/
│   ├── PuzzleBase.h
│   ├── PuzzleBase.cpp
│   ├── SimplePuzzle.h
│   └── SimplePuzzle.cpp
├── UI/
│   ├── PuzzleHUD.h
│   └── PuzzleHUD.cpp
└── Gameplay/
    ├── GameMode.h
    └── GameMode.cpp
```

## Getting Started
1. Open the project in Unreal Engine 5.x
2. Build the C++ code
3. Start with the MainLevel map
4. Expand with additional puzzles and environments

## Development Roadmap
- [ ] Player movement & interaction system
- [ ] Basic puzzle framework
- [ ] First puzzle implementation
- [ ] Horror atmosphere & sound design
- [ ] Enemy AI
- [ ] UI/HUD system
- [ ] Level progression
- [ ] Save/Load system
