# Overview
In order to speed up the performance of computing intensive SPOT tasks, the mapping and traversal functions are all developed in Rust.
This code is built using Maturin and PY03 in order for it to be used as native code.

This portion of the documentation includes the public model and function definitions. 
Implementation details can be found in the technical design portion of the documentation. 

# Models

## EuclideanGrid
### Description
This class represents a Euclidean grid map and its metadata. 
For reference, a Euclidean Grid is a grid that stores the real life distance to the nearest object. 
The concept of the Euclidean Grid is derived from the Gaussian Grid, except we don't take the time to normalize the distances. 

### Attributes
`grid_map: list[float][float]` - The 2D vector representation of the Euclidean Grid Map.
`scanner_pos: (int, int)` - A tuple representing the position of the scanner in the grid map.
`width: int` - The width of the grid map.
`length: int` - The length of the grid map.

# Methods

## scan_to_grid
### Description
Converts LIDAR scan to Euclidean Grid

### Arguments
`angles: list[float]` - A vector of angles in radians
`distances: list[float]` - A vector of distances in meters
`resolution: float` - Desired resolution of the grid map
`danger_rad: float` - Maximum distance to consider as dangerous.


### Returns
EuclideanGrid type from given lidar scan.

**Example:**
```py
from spot_rs import scan_to_grid

# Note: these angles and distances are not representative of actual data
angles = [.00845, .0456, 1.0641]  
distances = [.5335, .538, .4323]

xy_resolution = .1   # 1 grid = .1 m^2 of real life distance
danger_rad = 2    # we only consider obstacles within 2 meters as "dangerous"

grid = scan_to_grid(angles, distances, xy_resolution, danger_rad)

print(grid.grid_map)    # prints euclidean map
print(grid.scanner_pos) # prints position coordinates of scanner
print(grid.length)      # prints length of grid
print(grid.width)       # prints width of grid
```

## traverse_grid
### Description
Traverses given Euclidean grid using modified A* algorithm with goal of reaching the end of the grid and the reward / heuristic function $$s(node) = min(dist) - \frac{.5 \cdot turns}{len(path)}$$
where `min(dist)` is the closest it gets to an obstacle in its path and `turns` is non-straight turns (change of direction that's not straight).

Thus, it returns the farthest path that minimizes turns and the distance to an obstacle. 

### Arguments
`grid: list[list[float]]` - Grid to be traversed
`start: (int, int)` - Starting position 
`end_y: int` - Goal Position
`moves: list[(int, int)]` - list of possible moves robot can take

### Returns
list of coordinates of the path
