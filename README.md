# Maze Runner — Semester 1 Project

**Name(s): Ethan Kaufman**

## Overview
Describe what your program does and why it uses a graph, stack, and queue.

Running the main method, it prints the headers and base maze, then run DFS and BFS, and finally print the results. You can see a much more in-depth explanation for DFS and BFS in the algorithm explanation tab, but I'll explain a bit here. The graph simply tells the searching algorithms what the neighbors of a cell are, and does nothing other than that. DFS uses a stack, because it allows it to first add all neighbors of a cell to the stack, pop one of those neighbors, add its neighbors to the stack, and so on. It kind of functions like a searching algorithm with ADHD, not able to focus on the neighbors of one cell, and immediately jumping to the next. If it reaches a dead end, it just pops another neighbor from the stack, or, if it ran out, returns an empty list to signify there is no path to the exit. BFS uses a queue, because in order to get to any new neighbors added to the queue, it needs to check all of the older ones, which is why it functions as it does.

## How to run
From this folder, with Java installed:

```bash
javac *.java
java MazeMain
java MazeMain data/maze_corridor.txt
java MazeMain data/maze_no_path.txt
```

Maze files are rectangular grids containing `#` (wall), `.` (walkable), one `S` (start), and one `E` (exit). Movement is allowed up/down/left/right, never diagonally.

## Algorithm explanation
- **Graph construction: Loops through every point in the maze. If the point is open, it adds it and its neighbors to the adjacency map.**
- **DFS and the stack: After initializing the variables, with "frontier" notably being a stack, it double checks exit and graph are not null, then adds start to frontier and discovered. It loops until frontier is empty (meaning that all adjacent cells have been explored without finding an exit). In this loop, it pops a cell from frontier, then adds its open neighbors in reverse order to the frontier. If this popped cell happens to be an exit, it ends the loop prematurely and returns the path right away.**
- **BFS and the queue: Near identical to DFS, but "frontier" is now a queue. After initializing the variables, it double checks exit and graph are not null, then adds start to frontier and discovered. It loops until frontier is empty (meaning that all adjacent cells have been explored without finding an exit). In this loop, it pops a cell from frontier, then adds its open neighbors to the frontier. If this popped cell happens to be an exit, it ends the loop prematurely and returns the path right away.**
- **How parents reconstruct the path: An exit's parents, and the parents of those parents, and so on, will eventually chain back to the start. If they somehow don't, for example if you try to reconstruct a path that doesn't lead back to the start for some reason, it'll just return an empty list.**
- **Why BFS returns a shortest path: It explores in all directions at once, so the first path the reaches the exit will be the fastest one.**

## Core test cases
Complete this table with actual results after testing your program.

| Maze file | DFS: found? / moves | BFS: found? / moves | Notes |
|---|---|---|---|
| maze_corridor.txt | true / 6 | true / 6 | |
| maze_branches.txt | true / 26 | true / 2  | |
| maze_open.txt | true / 8 | true / 8  | BFS and DFS ended with the same amount of moves, but BFS explored many more tiles. |
| maze_no_path.txt | false / null | false / null | |
| maze_obstacles.txt | true / 18 | true / 18 | BFS and DFS ended with the same amount of moves, but BFS explored many more tiles. |

## Extension (required)
Describe the extension you chose, how it works, and how you tested it. Include evidence that it is more than a cosmetic change.

I chose to allow for multiple exits. I did this by changing the exit variables in multiple parts of the code to be ArrayList<Position> instead of just Position. The rest I had to do was change "exit==current" to "exit.contains(current)", and that was all edits to code that I did.

For testing, I made a file called "maze_many_exits.txt", which contains three exits. I then ran it, and got results from it, which are as follows:

| Maze file | DFS: found? / moves | BFS: found? / moves |
| maze_many_exits.txt | true / 4 | true / 3 |

If you were to try to use my old code and inputted this same maze, it would not even run the searches, and tell you that you can only have one exit in a maze.

## Contributions (if working with a partner)
Explain each partner's specific contributions. Both partners should understand the complete application.

Did not work with a partner

## Sources / citations
List all permitted outside resources used. Do not use AI-generated code or previously completed projects.

Just the textbook, and copilot helped to debug and find inefficiencies. (Don't worry, I asked it specifically not to edit code or write any, and whenever it did write code anyways I ignored it.)