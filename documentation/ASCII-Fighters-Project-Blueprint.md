# ASCII FIGHTERS

## Project Development Blueprint

**Project status:** Pre-development / concept established\
**Version:** 0.1\
**Primary language:** Python\
**Initial platform target:** Windows\
**Planned distribution:** itch.io\
**Game type:** Real-time, side-view fighting game with 3D environments
rendered as ASCII

------------------------------------------------------------------------

## 1. Project vision

ASCII FIGHTERS is an original real-time fighting game developed in
Python without using a conventional game engine.

Its defining visual feature is that both the fighters and the
three-dimensional environments are represented using ASCII characters.
The game will run in a custom application window.

The project has two goals:

1.  Build and release a complete, playable fighting game on itch.io.
2.  Strengthen the developer's existing programming, mathematics,
    logical reasoning, and problem-solving skills through independent
    engineering.

## 2. Confirmed design decisions

  Area                       Current decision
  -------------------------- -------------------------------------------------
  Programming language       Python
  Conventional game engine   None
  Presentation               Custom application window
  Combat perspective         Side-view
  Combat                     Real-time
  Environment                Actual 3D geometry rendered as ASCII characters
  Fighters                   ASCII characters
  Fighter animation          Manually designed animation frames
  Animation system           Small, custom, reusable animation library
  Initial platform           Windows
  Distribution               itch.io

## 3. Development philosophy

The developer's creativity, logical problem-solving skills, mathematics,
and programming knowledge are to remain central to the project.

AI-generated implementations and AI-generated game assets will not be
used. Assistance may be requested when the developer is stuck, but the
developer remains responsible for the implementation and engineering
decisions.

Assistance should prioritize: - Conceptual explanations. - Mathematical
reasoning. - Algorithmic guidance and pseudocode. - Debugging and
diagnosis. - Design trade-offs and code review when requested.

The purpose is to strengthen skills through building, not outsource the
engineering.

## 4. Proposed technology

These are candidates to evaluate, not irrevocable commitments.

  Technology                 Potential responsibility
  -------------------------- -----------------------------------------------------
  Python                     Main programming language and game logic
  Pygame                     Application window, input, and presentation support
  NumPy                      Optional numerical operations
  Custom software renderer   3D-to-ASCII rendering
  Custom animation library   Animation data and playback
  Custom game framework      Game loop and game systems

Dependencies should be adopted only when their role is understood and
justified. The project will not use a conventional game engine.

## 5. Proposed architecture

### Core

-   Application lifecycle
-   Game loop
-   Timing and configuration
-   Game-state management

### Graphics and rendering

-   Window and display management
-   3D geometry representation
-   Coordinate systems and transformations
-   Camera and perspective projection
-   Rasterization
-   Depth handling
-   ASCII character mapping
-   Colour, lighting, and shading

### Animation library

-   Manually authored frames
-   Animation sequences
-   Frame timing and playback
-   Looping and non-looping playback
-   Animation transitions
-   Support for different fighter dimensions

### Gameplay

-   Fighter representation
-   Movement and physics
-   Collision detection
-   Combat and attacks
-   Blocking, damage, and health

### Input

-   Keyboard input
-   Player controls
-   Input processing

### Audio

-   Sound effects
-   Music playback
-   Audio management

### Opponent logic

-   Computer-controlled opponents
-   Decision-making
-   Difficulty behaviour

## 6. Animation library

The game will use a small, custom animation library. Initial animation
frames will be manually designed by the developer.

Planned initial animation set: 1. Idle 2. Walking 3. Running 4. Jumping
5. Punching 6. Kicking 7. Blocking 8. Taking damage 9. Knockout

The library should support configurable frame durations, sequential
playback, looping, non-looping sequences, and transitions. Animation
playback should be kept separate from combat logic.

Smoothness and responsiveness are priorities. Animation timing should
not depend on rendering speed.

## 7. Development roadmap

### Phase 1 --- Project foundation

-   Establish the repository and directory structure.
-   Configure the Python development environment.
-   Investigate the application window and input approach.
-   Study the game loop and time-step concepts.

**Milestone:** A minimal application window with a controlled update
loop.

### Phase 2 --- ASCII rendering engine

-   Establish a character-grid representation.
-   Study 3D coordinate systems and vectors.
-   Explore transformation matrices and rotations.
-   Study camera transformations and perspective projection.
-   Investigate rasterization and depth buffering.
-   Convert rendered geometry into ASCII characters.
-   Explore colour and lighting.

**Milestone:** Display and rotate a 3D object rendered using ASCII
characters.

### Phase 3 --- Environment construction

-   Represent 3D environment geometry.
-   Establish the side-view camera and fighting plane.
-   Create arena boundaries and environmental objects.
-   Improve depth, lighting, and shading.
-   Evaluate rendering performance.

**Milestone:** A functioning 3D ASCII fighting arena.

### Phase 4 --- Animation library

-   Design initial ASCII fighter frames.
-   Decide how animation data is represented.
-   Implement and test frame playback.
-   Add timing, looping, and transitions.
-   Evaluate smoothness and consistency.

**Milestone:** A smoothly animated ASCII fighter.

### Phase 5 --- Fighting mechanics

-   Implement fighter movement.
-   Introduce jumping and gravity.
-   Implement collision detection.
-   Add attacks, blocking, and damage.
-   Connect combat events to animation.
-   Implement health and round logic.

**Milestone:** Two fighters can engage in real-time combat.

### Phase 6 --- Game experience

-   Menus and match flow.
-   Player configuration and character selection.
-   Opponent behaviour.
-   Additional game modes.
-   Audio and visual polish.

**Milestone:** A complete playable game experience.

### Phase 7 --- Testing and optimisation

-   Test individual systems and their integration.
-   Diagnose and fix bugs.
-   Evaluate performance on target hardware.
-   Improve responsiveness and game balance.
-   Refine animations and environments.

**Milestone:** A stable release candidate.

### Phase 8 --- itch.io publication

-   Prepare the Windows build and required dependencies.
-   Test the packaged build on a clean environment where possible.
-   Prepare the itch.io page, description, controls, and screenshots.
-   Publish the game.

**Final milestone:** ASCII FIGHTERS 1.0 released on itch.io.

## 8. Repository organisation

Proposed starting structure:

``` text
ASCII-Fighters/
├── documentation/
│   └── project-blueprint.md
├── src/
├── assets/
├── tests/
├── experiments/
├── README.md
└── .gitignore
```

GitHub will track the source history and project changes. Meaningful
commits should describe completed changes, for example: -
`Establish project structure` - `Document rendering approach` -
`Implement perspective projection`

## 9. Development rules

1.  Understand the problem before implementing a solution.
2.  Use mathematics and reasoning rather than unexplained shortcuts.
3.  Build and test systems incrementally.
4.  Avoid unnecessary dependencies.
5.  Keep architecture understandable and maintainable.
6.  Investigate bugs rather than blindly replacing code.
7.  Document significant technical decisions.
8.  The developer writes and owns the implementation.
9.  Maintain consistency without sacrificing academic responsibilities.
10. Treat difficult problems as opportunities to practise
    problem-solving.

## 10. Definition of success

The project is successful when it has: - A functioning custom
application. - 3D environments rendered using ASCII characters. -
Manually authored, smooth fighter animations. - Responsive real-time
combat. - Integrated and tested game systems. - A complete playable
experience. - A successful itch.io release.

------------------------------------------------------------------------

## Project motto

**Built through creativity. Driven by logic. Powered by mathematics.**

*ASCII FIGHTERS --- Development Blueprint, Version 0.1*
