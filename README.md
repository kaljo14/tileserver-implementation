# GRID2022 Data Server

This is a simple Python FastAPI server to serve the geospatial data from `GRID2022.gdb`.

## Prerequisites

This project requires **GDAL** to be installed on your system.

### macOS (using Homebrew)
```bash
brew install gdal
```

### Linux (Ubuntu/Debian)
```bash
sudo apt-get install libgdal-dev
# Grid Service (Vector Tiles)

This service generates and serves vector tiles for the Sofia 2022 Grid Data.

## Architecture
1.  **`grid-generator`**: A Python container that runs **once**. It reads the GDB, calculates colors, and uses `tippecanoe` to generate `tiles/grid.mbtiles`.
2.  **`tileserver`**: A TileServer GL container that serves the generated `.mbtiles` file.

## How to Run

### 1. Start the Services
Run the following command to build the generator and start the server:

```bash
docker-compose up --build
```

### 2. Wait for Generation
The `grid-generator` container will start, print logs about "Generating tiles...", and then **exit** with code 0. This is normal! It means the tiles are ready.

### 3. Access the Tiles
Once the generator finishes, the `tileserver` will be active at:

-   **UI / Viewer:** [http://localhost:8080](http://localhost:8080)
-   **Tile URL:** `http://localhost:8080/data/grid/{z}/{x}/{y}.pbf`

## Development
-   **Re-generate tiles:** If you change the data or color logic, run `docker-compose up --build grid-generator`.

The server will start at `http://localhost:8000`.

## Endpoints

- `GET /`: Health check
- `GET /api/grid`: Returns the full grid data as GeoJSON
- `GET /api/grid/metadata`: Returns metadata about the dataset
