
# Country Route Planner | Java Graph Algorithms & Testing

A Java-based command-line application that explores graph traversal, route optimization, and automated software testing through a country-to-country routing system.

**Tech Stack:** Java 21 · Maven · JUnit 4 · Visual Studio Code · Git · GitHub

## Project Overview

Country Route Planner is a Java application developed to explore and strengthen practical programming skills in graph algorithms, object-oriented design, data structures, and software testing.

The application represents countries as interconnected nodes in a graph, allowing users to calculate routes between destinations using Breadth-First Search (BFS). It also analyzes fuel consumption along the selected route and provides a breakdown of costs across continents.

Originally developed within an academic programming environment, this project also serves as a practical exercise in algorithm implementation, debugging, automated testing, and applying software engineering principles to structured data.

The primary focus is on understanding how graph-based algorithms operate, designing maintainable Java applications, and validating functionality through repeatable test cases.

## Languages, Tools & Technologies

| Category | Technologies |
|----------|-------------|
| Programming Language | Java 21 |
| Development Environment | Visual Studio Code |
| Build Management | Apache Maven, Maven Wrapper |
| Testing Framework | JUnit 4 |
| Data Handling | CSV Files, Java Collections Framework |
| Version Control | Git, GitHub |
| Application Interface | Command-Line Interface (CLI) |

### Core Programming Concepts

- Graph Theory and Graph Traversal
- Breadth-First Search (BFS)
- Object-Oriented Programming (OOP)
- Data Structures and Algorithms
- Queue-Based Processing
- Hash Maps and Sets
- Exception Handling
- File Parsing and Data Management
- Unit Testing and Assertions

## Key Features

### Country Information Retrieval

- Retrieve country information from CSV-based datasets.
- Display associated continents, fuel costs, and neighbouring countries.
- Validate user input and handle unrecognized countries.
- Support interactive country lookups through the command-line interface.

### Shortest Route Calculation

- Find routes between selected countries using Breadth-First Search.
- Determine the shortest route based on the number of border crossings.
- Traverse country connections represented by a graph.
- Reconstruct the final route using parent-node tracking.

### Fuel Cost Analysis

- Calculate estimated fuel costs associated with the selected route.
- Analyze fuel consumption across intermediate countries.
- Group fuel costs by continent.
- Identify the continent contributing the highest fuel cost.

Fuel analysis is performed on the shortest route found by BFS rather than independently finding the cheapest weighted route.

### Interactive Command-Line Interface

The application supports commands for:

- `INFO_COUNTRY` — Retrieve information about a country.
- `ROUTE` — Calculate and analyze a route between countries.
- `HELP` — Display available commands.
- `EXIT` — Terminate the application.

### Input Validation and Error Handling

- Validate source and destination countries.
- Handle invalid country names using custom exceptions.
- Normalize common input formatting.
- Prevent unnecessary route calculations when the source and destination are identical.

## Algorithm Implementation

### Breadth-First Search (BFS)

The route-finding functionality is implemented using Breadth-First Search, a graph traversal algorithm that systematically explores neighbouring nodes.

The algorithm uses:

1. A queue to process countries in traversal order.
2. A visited set to prevent repeated exploration.
3. A parent map to record how each country was reached.
4. Path reconstruction to produce the final route.

### Algorithm Workflow

```text
Start Country
     |
     v
Initialize Queue and Visited Set
     |
     v
Remove Next Country from Queue
     |
     v
Explore Neighbouring Countries
     |
     v
Has Destination Been Found?
     |
     +-- No --> Add Unvisited Neighbours
     |                  |
     |                  +--> Continue BFS
     |
     +-- Yes --> Reconstruct Shortest Path
                         |
                         v
                 Calculate Fuel Costs
                         |
                         v
                 Display Route Analysis
```

### Time Complexity

Using an adjacency-list graph representation, BFS has a time complexity of:

`O(V + E)`

Where:

- `V` represents the number of countries (vertices).
- `E` represents the connections between countries (edges).

This makes BFS suitable for finding minimum-edge paths in an unweighted graph.

## Software Architecture

The application separates routing logic, data models, input handling, and command-line functionality into dedicated Java classes.

```text
src/
├── main/
│   ├── java/nz/ac/auckland/se281/
│   │   ├── Main.java
│   │   ├── MapEngine.java
│   │   ├── BreadthFirstSearch.java
│   │   ├── Country.java
│   │   ├── CountryNotFoundException.java
│   │   ├── MessageCli.java
│   │   └── Utils.java
│   │
│   └── resources/
│       ├── countries.csv
│       └── adjacencies.csv
│
└── test/
    └── java/nz/ac/auckland/se281/
        ├── MainTest.java
        └── SysCliTest.java
```

### Component Responsibilities

| Component | Responsibility |
|-----------|----------------|
| Main | Command-line interface and command processing |
| MapEngine | Graph construction, country lookup, and route analysis |
| BreadthFirstSearch | Graph traversal and shortest-path calculation |
| Country | Country data model and neighbouring connections |
| CountryNotFoundException | Custom input validation exception |
| Utils | Data loading and utility operations |
| MessageCli | Standardized command-line messages |
| MainTest | Automated application tests |
| SysCliTest | Command-line testing utilities |

## Testing & Validation

A major focus of this project is strengthening practical software testing skills.

The repository includes JUnit-based automated tests designed to validate application functionality and expected command-line output.

### Testing Areas

**1. Country Information**

Tests verify that country lookups return the expected continent, fuel cost, and neighbouring countries.

**2. Route Calculation**

Test scenarios validate BFS output across direct routes, multi-country routes, and journeys spanning multiple continents.

**3. Input Validation**

Tests cover invalid country names, repeated prompts, and identical source and destination selections.

**4. Fuel Cost Calculation**

Tests verify total route fuel costs, continent-level breakdowns, and identification of the highest-cost continent.

**5. Command-Line Behaviour**

Automated tests simulate user input and verify the application's console output using assertions.

### Running Tests

Execute the test suite using Maven:

```bash
./mvnw test
```

On Windows:

```powershell
.\mvnw.cmd test
```

The tests provide repeatable checks for program behaviour and support debugging after code changes.

## Learning & Development

This project provided practical experience with several fundamental software engineering concepts.

### Graph Algorithms

Developed a deeper understanding of graph representations, traversal strategies, queues, visited-node tracking, and shortest-path reconstruction.

### Data Structures

Applied Java collections, including maps, sets, lists, and queues, to manage interconnected data and implement graph traversal.

### Object-Oriented Design

Practised separating application responsibilities into dedicated classes, supporting maintainability, readability, and code reuse.

### Automated Testing

Worked with JUnit to validate program functionality, identify edge cases, and evaluate expected outputs against actual behaviour.

### Debugging and Problem-Solving

Practised tracing algorithm execution, investigating unexpected behaviour, and refining code through iterative development and testing.

### Build Tools and Version Control

Gained experience using Maven for project configuration and dependency management, alongside Git and GitHub for tracking development changes.

## Getting Started

### Prerequisites

- Java Development Kit (JDK) 21
- Git
- Visual Studio Code or another Java-compatible IDE

Maven Wrapper scripts are included, so a separate Maven installation is not normally required.

### Installation

Clone the repository:

```bash
git clone https://github.com/DrewAndC/Country-continent-calculator.git
```

Navigate into the project directory:

```bash
cd Country-continent-calculator
```

### Running the Application

**Windows**

```powershell
.\mvnw.cmd clean compile
.\mvnw.cmd exec:java
```

**macOS / Linux**

```bash
./mvnw clean compile
./mvnw exec:java
```

### Running Automated Tests

**Windows**

```powershell
.\mvnw.cmd test
```

**macOS / Linux**

```bash
./mvnw test
```

**Note:** The original Maven configuration references an external code-style dependency at `libs/codestyle.jar`. This dependency may need to be restored or removed from the Maven configuration before building on a fresh machine.

## Potential Improvements

The project provides opportunities for further experimentation with graph algorithms and automated testing.

Possible extensions include:

- Implementing Dijkstra's algorithm to calculate minimum-fuel-cost routes.
- Comparing BFS and weighted shortest-path algorithms.
- Adding unit tests directly targeting the pathfinding implementation.
- Expanding error handling for disconnected graph components.
- Supporting additional country datasets.
- Improving the command-line interface and route visualization.

## Project Information

| | |
|---|---|
| Project Type | Algorithm Development & Software Testing |
| Development Context | Academic Foundation & Practical Learning |
| Primary Language | Java 21 |
| Core Algorithm | Breadth-First Search |
| Build System | Apache Maven |
| Testing Framework | JUnit 4 |
| Interface | Command-Line |
| Data Format | CSV |

## Repository

[View Source Code](https://github.com/DrewAndC/Country-continent-calculator)

---

A practical Java programming project focused on exploring graph algorithms, strengthening object-oriented design, and developing software testing and debugging skills.
