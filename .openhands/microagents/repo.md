# Game2048

## Project Description

This is a browser-based implementation of the popular 2048 puzzle game, built with vanilla JavaScript, HTML, and CSS. The game features a 4x4 grid where players combine numbered tiles by sliding them in four directions (up, down, left, right) using arrow keys. When two tiles with the same number collide, they merge into one tile with their sum. The goal is to create a tile with the number 2048.

The core algorithm uses a clever rotation approach: all directional moves are handled by rotating the board to align with a single "move right" function, then rotating back after the operation.

## File Structure

- `index.html` - Main HTML entry point with the game container and score display
- `index.js` - Game logic including board state management, tile movement/merging, keyboard controls, and rendering
- `index.css` - Styling for the game board, tiles, and score display
- `README.md` - Project documentation (in Chinese)

## Running the Game

This is a static web application with no build process or dependencies. To run:

1. Open `index.html` directly in a web browser, or
2. Serve the directory with any static file server (e.g., `python -m http.server`)

Use arrow keys to play the game.

## Development Notes

- No test framework is configured
- No package manager or build tools are used
- The game state is stored in a 4x4 2D array (`map`)
- Tile colors are defined in `colorMap` for values up to 16384
- The game ends when no moves are possible and the board is full
