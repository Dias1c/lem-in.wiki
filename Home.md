# lem-in
### Chapters
- [What the lem-in](##What-the-lem-in)
- [Algorihm](##Algorihm)
## What the lem-in
### Objectives

This project is meant to make you code a digital version of an ant farm.

Create a program `lem-in` that will read from a file (describing the ants and the colony) given in the arguments.

Upon successfully finding the quickest path, `lem-in` will display the content of the file passed as argument and each move the ants make from room to room.

How does it work?

- You make an ant farm with tunnels and rooms.
- You place the ants on one side and look at how they find the exit.

You need to find the quickest way to get `n` ants across a colony (composed of rooms and tunnels).

- At the beginning of the game, all the ants are in the room `##start`. The goal is to bring them to the room `##end` with as few moves as possible.
- The shortest path is not necessarily the simplest.
- Some colonies will have many rooms and many links, but no path between `##start` and `##end`.
- Some will have rooms that link to themselves, sending your path-search spinning in circles. Some will have too many/too few ants, no `##start` or `##end`, duplicated rooms, links to unknown rooms, rooms with invalid coordinates and a variety of other invalid or poorly-formatted input. In those cases the program will return an error message `ERROR: invalid data format`. If you wish, you can elaborate a more specific error message (example: `ERROR: invalid data format, invalid number of Ants` or `ERROR: invalid data format, no start room found`).

You must display your results on the standard output in the following format :

```console
number_of_ants
the_rooms
the_links

Lx-y Lz-w Lr-o ...
```

- x, z, r represents the ants numbers (going from 1 to number_of_ants) and y, w, o represents the rooms names.

- A room is defined by `"name coord_x coord_y"`, and will usually look like `"Room 1 2", "nameoftheroom 1 6", "4 6 7"`.

- The links are defined by `"name1-name2"` and will usually look like `"1-2", "2-5"`.

Here is an example of this in practice :

```
##start
1 23 3
2 16 7
#comment
3 16 3
4 16 5
5 9 3
6 1 5
7 4 8
##end
0 9 5
0-4
0-6
1-3
4-3
5-2
3-5
#another comment
4-2
2-1
7-6
7-2
7-4
6-5
```

### Instructions

- You need to create tunnels and rooms.
- A room will never start with the letter `L` or with `#` and must have no spaces.
- You join the rooms together with as many tunnels as you need.
- A tunnel joins only two rooms together never more than that.
- A room can be linked to an infinite number of rooms and by as many tunnels as deemed necessary.
- Each room can only contain one ant at a time (except at `##start` and `##end` which can contain as many ants as necessary).
- To be the first to arrive, ants will need to take the shortest path or paths. They will also need to avoid traffic jams as well as walking all over their fellow ants.
- You will only display the ants that moved at each turn, and you can move each ant only once and through a tunnel (the room at the receiving end must be empty).
- The rooms names will not necessarily be numbers, and in order.
- Any unknown command will be ignored.
- The program must handle errors carefully. In no way can it quit in an unexpected manner.
- The coordinates of the rooms will always be `int`.
- Your project must be wriStructurestten in **Go**.

## Algorihm
In the lem in we using Suurballe's algorithm 
> If you do not know about the Suurballe algorithm, there is no point in reading further. Read about this algorithm, links below.
Suurballe's algorithm Links:
- [Detailed explanation](https://en.wikipedia.org/wiki/Suurballe%27s_algorithm)
- [Briefly in pictures](http://www.macfreek.nl/memory/Disjoint_Path_Finding)
### Structures
`anthill` - Stores information about the graph, the data being read, and the result.
```go
// Graph
type anthill struct {
	FieldInfo  *fieldInfo

	AntsCount  int
	Start, End string
	Rooms      map[string]*room

	StepsCount int
	Result     *Result
}
```
`room` - Stores information about room.
In the suurballe algorithm, the vertices used for the path are doubled. And so that we don't create more vertices after finding the path, we use markers that simulate 2 graphs. (Some kind of optimization).

By default, all relationships are written to `PathOut`
```go
// Node
type room struct {
	Name                string           // Name
    X, Y                int              // Coordinates
    
	PathsIn, PathsOut   map[string]*room // Using For Surballe algo
	MarkedIn, MarkedOut bool             // For know using rooms
	ParentIn, ParentOut *room            // Using For Surballe algo
	UsingOnPath         bool             // Means - Is Using On Finded Paths
}
```
The `Result` records the results of the `Paths` found and the `number of ants`. These two parameters are needed to count the number of `steps` for the current result.
```go
// The found paths are saved in Result. Using for save write result to writer
type Result struct {
	AntsCount int
	Paths     []*list
}
```

With the help of `FieldInfo` we understand what data we fill in for the `anthill`, and check the validity of the data. It was created because we read data on 1 line and use it to understand what data we are filling in.
```go
// Modes for FieldInfo
const (
	FIELD_ANTS  = iota // On Reading Ants
	FIELD_ROOMS        // On Reading Rooms
	FIELD_PATHS        // On Reading Paths | Relations
)

// with fieldInfo, we understand What data we fill in for the anthill
type fieldInfo struct {
	MODE             byte                 // FIELD_ANTS | FIELD_ROOMS | FIELD_PATHS
	Start, End       bool                 // Should Be True
	IsStart, IsEnd   bool                 // For Know Which Room is Reading
	UsingCoordinates map[int]map[int]bool // Chekking for unique Coordinates on Rooms
}
```
### Algorihm in diagrams
![Main Func](https://raw.githubusercontent.com/Dias1c/wiki/0d6d9b8ee728e4fb1c27e1b82fcfd8b6af6ad420/lem-in/images/main.svg)
![Build Graph](https://raw.githubusercontent.com/Dias1c/wiki/0d6d9b8ee728e4fb1c27e1b82fcfd8b6af6ad420/lem-in/images/BuildGraphFromData.svg)
![Find Optimal Path](https://raw.githubusercontent.com/Dias1c/wiki/0d6d9b8ee728e4fb1c27e1b82fcfd8b6af6ad420/lem-in/images/FindOptimalPath.svg)

On `Finding Optimal Path` to evaluate the optimality of the path, we count the number of steps on the currently found paths. To do this, use the `fastClacSteps` function. 

How does it work? 
We can find out by the formula how many moves ants can take in one path.
Formula: KolvoMuravyev + Kolvomuravnykhkomnat On The Way<br>
Example:
```go
Number of Ants: 4
Start -> r1 -> r2 -> r3 -> End
```
`r1`, `r2`, `r3` are intermediate rooms. And there are 3 of them
And it turns out according to the formula [4 + 3 = 7] all the ants will reach the End in 7 steps.

To calculate the number of steps on several paths, we do this:
We imagine that we send exactly 1 ant to each path. And according to the formula above, we get how many steps each ant takes. We save the result in a hashtable summing up the number of one-step steps.<br>
Example:
```go
L1 in 3 steps, L2 in 3 steps and L3 in 5 steps
And 3:2, 5:1 will be saved in the hashtable (in 3 steps 2 ants, in 5 steps 1 ant)
```

Now finally, in order to get a number of steps for e.g. 5 ants, we start a cycle where each step receiving data from the hashtable for each step increases the loss for the ants until the ants stop.

Example of the loop:
```go
step = 1, lossAntPerStep = 0, CountAnts = 5
step = 2, lossAntPerStep = 0, CountAnts = 5
step = 3, lossAntPerStep = 2, CountAnts = 3
step = 4, lossAntPerStep = 2, CountAnts = 1
step = 5, lossAntPerStep = 3, CountAnts = 0

Result: 5 steps.
```
![Find New Path](https://raw.githubusercontent.com/Dias1c/wiki/0d6d9b8ee728e4fb1c27e1b82fcfd8b6af6ad420/lem-in/images/FindNewPath.svg)
![AddNext](https://raw.githubusercontent.com/Dias1c/wiki/0d6d9b8ee728e4fb1c27e1b82fcfd8b6af6ad420/lem-in/images/AddNext.svg)

On writing result we using any `calcSteps` function
```go
// calcSteps LOGIC
func calcSteps(antsCount int, sortedPaths []*list) (int, []int) {}
// Example: PathsLens: [2, 5, 5, 6] | ants: 12
// -=-=-= Start =-=-=-
Steps = 6 = slice[slice.len-1] | (lastElem + 1) - eachElem -> [5, 2, 2, 1]
ants = ants - sumElems
   DEL: [5, 2, 2, 1] | ants/slice.Len = 2/slice.len = 0.5 | ants = 2		| steps: 6+0 = 6
   MOD: [6, 3, 2, 1] | ants%slice.Len = 2%4 = 2, 2-2 = 0	| ants = 0		| steps: 6+1 = 7
// On Sending Ants. x = ant
[ 1, 1, 1, 1 ] len = 0 | 12    | on st 7 = 0 | will not
[ x, 1, 1, 1 ] len = 1 | 11    | on st 6
[ x, 1, 1, 1 ] len = 1 | 10    | on st 5
[ x, 1, 1, 1 ] len = 1 | 9     | on st 4
[ x, x, x, 1 ] len = 3 | 6     | on st 3
[ x, x, x, x ] len = 4 | 2     | on st 2
[ x, x, -, - ] len = 2 | 0     | on st 1
```