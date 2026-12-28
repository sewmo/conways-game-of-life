# conways-game-of-life

Conway's Game of Life, in C and SDL2.

**Created:** 26 April 2026 or earlier  
**Last changed:** 26 April 2026

<img width="596" height="616" alt="Screenshot 2026-04-26 154042" src="https://github.com/user-attachments/assets/841dd047-bc65-4760-be91-2212cc7791ef" />

## About

The Game of Life was created by the British mathematician John Horton Conway in 1970. It's called a zero-player game, because everything that happens depends only on the cells you start with.

It takes place on a two-dimensional grid of cells that are either alive or dead. The grid changes in steps called generations, and in each one, every cell looks at its eight neighbours:

1. A live cell with fewer than two live neighbours dies, as if by underpopulation.
2. A live cell with two or three live neighbours lives on.
3. A live cell with more than three live neighbours dies, as if by overpopulation.
4. A dead cell with exactly three live neighbours comes alive, as if by reproduction.

## Tools and libraries

- GCC
- [SDL2](https://www.libsdl.org) for the graphics
- SDL2_ttf for the text

## Building

On Windows, you can download the repository as a ZIP file, extract it and run `main.exe`.

On Linux, install SDL2 and SDL2_ttf and run:

```
gcc src/main.c -o main -lSDL2 -lSDL2_ttf
```

## Usage

Run it from the project folder, because it loads its font from `assets/`:

```
$ ./main
```

| Input | Action |
|---|---|
| Left click | Turn a cell on or off, while the simulation is stopped |
| Middle click | Clear the grid |
| Space | Start or stop the simulation |
| Up | Slow down, by 5 ms per generation |
| Down | Speed up, by 5 ms per generation |
| Q | Quit |

## License

MIT, see [LICENSE](LICENSE).
