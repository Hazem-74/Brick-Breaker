# Brick Breaker Game

## Project Name and Short Description
**Brick Breaker** is a classic arcade-style game implemented in C++ using the CMUgraphicsLib. Players control a paddle to bounce a ball and destroy bricks, aiming to clear all bricks while managing lives and collecting various power-ups. The game features both a design mode, where users can create custom levels, and a play mode.

## Purpose and Main Features
The primary purpose of this project is to provide an interactive and engaging Brick Breaker game experience, demonstrating object-oriented programming principles, collision detection, game state management, and user interface design with the CMUgraphicsLib.

**Main Features:**
*   **Design Mode:** Allows users to create custom brick layouts by adding various types of bricks to the game grid.
    *   **Brick Types:** Normal, Hard, Bomb, Rock, Laser, and Power bricks, each with unique properties and images.
    *   **Save/Load Level:** Users can save their custom brick designs to a file and load them later.
    *   **Remove Bricks:** Option to remove bricks from the grid in design mode.
*   **Play Mode:** Engages players with dynamic gameplay.
    *   **Paddle Control:** Player controls a paddle using arrow keys to bounce the ball.
    *   **Ball Physics:** Realistic ball movement and collision response, including angle adjustments upon paddle hits.
    *   **Collision Detection:** Robust collision system between the ball, paddle, and different brick types.
    *   **Power-Ups:** Collectible power-ups drop from "Power" bricks, offering temporary advantages or disadvantages.
        *   **Positive Power-ups:** WindGlide (paddle speed up), WidePaddle, FasterBall, FireBall (ball destroys multiple bricks), Magnet (ball sticks to paddle), MultipleBall (spawns more balls).
        *   **Negative Power-ups:** Quicksand (paddle slow down), NarrowPaddle, SlowerBall, ReversePaddle (paddle direction reversed).
    *   **Lives System:** Players start with multiple lives and lose one if the ball goes off-screen.
    *   **Scoring:** Points are awarded for breaking bricks.
    *   **Game State:** Pause, Continue, and Stop options during gameplay.
    *   **Win/Loss Conditions:** Win by destroying all bricks, lose by running out of lives.
*   **Graphical User Interface:** Built with CMUgraphicsLib for rendering game elements and handling user input.

## Summary of Each File's Role and Key Logic

*   **`Ball.h` / `Ball.cpp`**: Defines the `ball` class, inheriting from `collidable`. Handles ball movement, collision detection with other collidable objects (paddle, bricks), and implements the `collisionAction` for bouncing and special effects like `FireBall`. Includes logic for `Xinc`/`Yinc` to control speed and direction.
*   **`Bricks.h` / `Bricks.cpp`**: Defines the base `brick` class and its specialized derived classes: `normalBrick`, `LaserBrick`, `PowerBrick`, `HardBrick`, `RockBrick`, `removedBrick`, and `BombBrick`. Each brick type has a `strength` property and an overridden `collisionAction` that dictates what happens when the ball hits it (e.g., decreasing strength, dropping power-ups, or being destroyed). Includes `BrickType` and `PowerType` enums.
*   **`Collectables.h` / `Collectables.cpp`**: Defines the abstract base `Collectables` class and various concrete power-up classes like `WindGlide`, `Quicksand`, `ReversePaddle`, `WidePaddle`, `NarrowPaddle`, `FasterBall`, `SlowerBall`, `FireBall`, `Magnet`, and `MultipleBall`. Each power-up has a `duration`, `speed` (for falling), and implements `collisionAction` (applies effect to paddle or ball) and `resetAction` (reverts the effect).
*   **`DEFS.h`**: Contains global enumeration `operationType` defining various UI operations and game modes (e.g., `DRAW_RECT`, `SAVE`, `LOAD`, `TO_PLAY`, `EXIT`). These are used by the toolbar and controller.
*   **`Functions.h` / `Functions.cpp`**: Contains commented-out code for `Timer` and `Lives` functionality. The core logic for these features has largely been integrated directly into `game.cpp`.
*   **`game.h` / `game.cpp`**: The central class managing the overall game flow. It initializes the game window, toolbars, grid, paddle, and ball. It handles switching between design and play modes, processes user input (mouse clicks, keyboard presses), manages scoring and lives, updates game state, and orchestrates the movement and interaction of all game objects. It contains the main game loop (`go()` method).
*   **`gameConfig.h`**: A header file defining a global `config` struct. This struct holds various game-wide configuration parameters such as window dimensions, toolbar/status bar heights, brick sizes, ball and paddle initial positions, colors, brick strengths, and icon widths.
*   **`grid.h` / `grid.cpp`**: Manages the 2D array of `brick` pointers (`brickMatrix`) that forms the game grid. It handles drawing the grid lines, adding new bricks, deleting bricks, and managing the collection of `Collectables` that might drop from bricks.
*   **`main.cpp`**: The entry point of the program. It creates an instance of the `game` class and calls its `go()` method to start the game loop.
*   **`paddle.h` / `paddle.cpp`**: Defines the `Paddle` class, inheriting from `collidable`. Manages paddle movement based on arrow key input, and includes collision detection logic for interacting with the ball and collectables.
*   **`playToolBar.h` / `playToolBar.cpp`**: Implements the toolbar specific to the play mode. It contains icons for `Pause`, `Continue`, and `Stop` game actions. These icons are derived from `playToolbaricon` and execute game state changes when clicked.
*   **`toolbar.h` / `toolbar.cpp`**: Implements the toolbar specific to the design mode. It contains icons for adding various `BrickType`s (`NormalBrick`, `HardBrick`, `BombBrick`, `RockBrick`, `LaserBrick`, `PowerBrick`), `Save` / `Load` functionality, `Remove` bricks, switching to `Play` mode, and `Exit` the game. Each icon is derived from `toolbarIcon` and performs its respective action on click.
*   **`drawable.h` / `drawable.cpp`**: The abstract base class for all objects that can be drawn on the screen. It holds common properties like `imageName`, `uprLft` (upper-left corner), `width`, and `height`. It provides a virtual `draw()` method and utility functions for setting image paths and dimensions.
*   **`collidable.h` / `collidable.cpp` (and `collidable .h`)**: The abstract base class for all objects that can participate in collisions. It inherits from `drawable` and introduces the `CollisionInfo` struct to store details about a collision. It defines a pure virtual `collisionAction()` method, which derived classes must implement to handle responses to collisions. (Note: `collidable .h` appears to be a duplicate or older version; `collidable.h` is the functional one.)
*   **`resource.h`**: A standard Microsoft Visual C++ generated include file, typically used for managing application resources like icons, cursors, and string tables. It does not contain game logic.

## Build System
Unknown. This project likely uses a simple makefile or direct compiler commands, or it was developed in an IDE like Visual Studio.

## Requirements
*   **Compiler:** A C++ compiler supporting C++11 or newer (due to the use of `std::chrono`). Examples include g++ (GNU Compiler Collection) or clang++.
*   **C++ Standard:** C++11 or higher.
*   **Libraries:**
    *   `CMUgraphicsLib`: A custom graphics library, typically provided in educational settings. Ensure its headers (`CMUgraphicsLib/CMUgraphics.h`, `CMUgraphicsLib/auxil.h`) are accessible and its pre-compiled library (`.lib` on Windows, `.a` on Linux/macOS) is linked during compilation.

## How to Clone
To get a copy of this project, use git clone:
```bash
git clone https://github.com/Hazem-74/Brick-Breaker.git
```

## How to Build and Run (Step-by-Step)
Assuming `CMUgraphicsLib` headers are in an `include` directory and its static library (`libCMUgraphics.a` for Linux/macOS or `CMUgraphics.lib` for Windows) is in a `lib` directory relative to your project. Adjust paths (`-I` and `-L`) as necessary.

1.  **Navigate to the project directory:**
    ```bash
    cd /path/to/BrickBreaker/Project
    ```

2.  **Compile the source files:**
    On Linux/macOS (using g++):
    ```bash
    g++ *.cpp -o BrickBreaker -I/path/to/CMUgraphicsLib/include -L/path/to/CMUgraphicsLib/lib -lCMUgraphics -std=c++11 -Wall
    ```
    On Windows (using g++ from MinGW/MSYS2):
    ```bash
    g++ *.cpp -o BrickBreaker.exe -I"C:\path\to\CMUgraphicsLib\include" -L"C:\path\to\CMUgraphicsLib\lib" -lCMUgraphics -static -std=c++11 -Wall
    ```
    *(Note: The `-static` flag might be needed on Windows to link `CMUgraphics.lib` correctly.)*

    If using a different compiler or IDE (e.g., Visual Studio), ensure all `.cpp` files are included in the project, `CMUgraphicsLib` is correctly configured as a dependency, and the C++ standard is set to C++11 or later.

3.  **Run the executable:**
    ```bash
    ./BrickBreaker
    ```
    On Windows:
    ```bash
    BrickBreaker.exe
    ```

## Example Output or Usage

Upon launching the game, you will enter **Design Mode**:

1.  **Adding Bricks:**
    *   Click on any brick icon in the top toolbar (e.g., "Normal Brick", "Hard Brick", "Power Brick", etc.).
    *   The status bar will prompt you to "Click on empty cells to add [Brick Type] Bricks".
    *   Click anywhere within the grid area to place bricks.
    *   Right-click to stop adding bricks.
2.  **Removing Bricks:**
    *   Click the "Remove" icon (eraser image) in the toolbar.
    *   Click on an existing brick to remove it.
    *   Right-click to stop removing bricks.
3.  **Saving/Loading Designs:**
    *   Click the "Save" icon to save your current brick layout to `save.txt`.
    *   Click the "Load" icon to clear the current grid and load a design from `save.txt`.
4.  **Starting Play Mode:**
    *   Once your level design is ready, click the "Play" icon in the toolbar.
    *   The game will switch to **Play Mode**.

In **Play Mode**:

1.  **Launch the Ball:**
    *   Initially, the ball will be attached to the paddle. Press the `Spacebar` to launch the ball.
2.  **Control Paddle:**
    *   Use the `Left Arrow` and `Right Arrow` keys to move the paddle horizontally.
3.  **Gameplay:**
    *   Bounce the ball off the paddle to break bricks.
    *   Collect power-ups that drop from "Power" bricks by moving the paddle underneath them.
    *   Observe your score increase as you break bricks.
    *   Keep an eye on your remaining lives displayed in the play toolbar.
    *   If the ball goes off the bottom of the screen, you lose a life.
4.  **Play Mode Controls:**
    *   The play toolbar at the top offers `Pause`, `Continue`, and `Stop` options.
    *   Click `Pause` to freeze the game. Press `Continue` to resume.
    *   Click `Stop` to return to the design mode.
5.  **Game End:**
    *   The game ends if you run out of lives (Game Over).
    *   The game also ends if you destroy all bricks (You Win!).
