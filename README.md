# Lem-in

A Go implementation of the Lem-in project from the Zone01 curriculum.

Lem-in simulates an ant colony moving through a network of rooms connected by tunnels. The goal is to find efficient paths and move all ants from the starting room to the ending room in the fewest possible turns, while respecting room occupancy constraints.

## Requirements

- Go

## Installation

Clone the repository:

```bash
git clone https://github.com/thakkou/lem-in.git
cd lem-in
```

## Usage

Build the main executable:

```bash
cd lem-in/
go build .
```

And build the visualizer executable:

```bash
cd visualizer/
go build .
```

Run:

```bash
./lem-in/main lem-in/GoodExamples/test7.txt | ./visualizer/visualizer
```

## Input Format

A map describes the ant colony:

- First line: number of ants.
- Rooms: room name followed by its X and Y coordinates.
- `##start`: identifies the starting room.
- `##end`: identifies the destination room.
- Tunnels: connections between rooms, represented as `room1-room2`.

Example:

```text
4
##start
0 0 0
2 2 0
3 4 0
##end
1 6 0
0-2
2-3
3-1
```

## Output

The program prints the map followed by the ant movements, turn by turn.

Each movement follows this format:

```text
L<ant_number>-<room_name>
```

Multiple movements in the same turn are separated by spaces.

## Visualizer

The repository also includes a `visualizer/` directory for visualizing the ant colony simulation.

Check its directory for specific setup and execution instructions.

## License

This project was developed as part of the Zone01 curriculum.
