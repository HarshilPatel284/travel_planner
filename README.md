# Dijkstra Travel Planner

A C++ command-line application that calculates the optimal travel route (either fastest or cheapest) between two cities by plane or bus using Dijkstra's shortest path graph algorithm. The program generates an interactive HTML file detailing the travel itinerary.

## Features

- **Graph-based Travel Planning**: Uses Dijkstra's algorithm to compute paths on a weighted graph of global cities and transit routes.
- **Dual Optimization Modes**:
  - **Cheapest**: Optimizes routes based on travel cost.
  - **Fastest**: Optimizes routes based on travel duration (time).
- **Flexible Inputs**: Reads city coordinates and route details from CSV files.
- **HTML Output Generation**: Automatically creates a structured HTML report showing the journey summary and step-by-step route itinerary.

## Dataset Formats

### 1. Cities Database (`cities.csv`)
CSV file format representing city geographic locations:
```csv
Country,City,Latitude,Longitude
Afghanistan,Kabul,34.4667,69.1833
Albania,Tirane,41.3,19.8167
```

### 2. Routes Database (`routes.csv`)
CSV file format representing connections (edges) between cities:
```csv
SourceCity,DestinationCity,Mode,DurationHours,Cost,Details
Abu Dhabi,London,plane,10,666,"Turkish Airlines, 1 stop, Momondo.com"
Abu Dhabi,Masqat,bus,7,30,"Oman National Transport Company, Bus #202"
```

## Getting Started

### Prerequisites

- A C++ compiler supporting C++11 or later (e.g., `g++`, `clang++`)
- `make` utility

### Building the Project

Compile the travel planner using the provided makefile:
```bash
make -f travel.make
```
This produces an executable named `travel`.

### Running the Planner

You can run the executable directly. It can be run either interactively or by passing command-line arguments.

#### Interactive Mode:
Simply run the executable and answer the prompts:
```bash
./travel
```

#### Command-Line Arguments Mode:
```bash
./travel <cities_file> <routes_file> <output_html_file> <origin> <destination> <preference>
```

**Parameters:**
- `<cities_file>`: Path to the cities CSV file.
- `<routes_file>`: Path to the routes CSV file.
- `<output_html_file>`: Target file path for the generated HTML report.
- `<origin>`: Starting city name.
- `<destination>`: Destination city name.
- `<preference>`: Optimization criteria, either `fastest` or `cheapest`.

#### Example Command:
```bash
./travel cities.csv routes.csv itinerary.html "Abu Dhabi" "London" fastest
```

## How It Works

1. **Graph Construction**: The program parses `cities.csv` to create vertices (locations) and `routes.csv` to create directed edges (routes) connecting them.
2. **Dijkstra's Search**: Depending on the user preference (`fastest` or `cheapest`), edge weights are set to duration or cost, respectively. The shortest path is computed from the origin.
3. **Report Generation**: The path is traced back from the destination to the origin using stacks, and formatted into a styled HTML output page.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
