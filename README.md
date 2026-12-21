# Shortest Path Between Cities

A JavaFX application that computes the shortest route between two cities with Dijkstra's algorithm and shows it on an interactive graph. University project (SAE) of my computer science degree.

![Graph of cities with the shortest path highlighted from the green city to the red one](Dijkstra.png)

The start is shown in green, the destination in red and the cities along the route in yellow. Each edge carries the distance between two neighbouring cities.

## How it is built

- [`CalculateurPlusCourtChemin`](src/main/java/etudiant/CalculateurPlusCourtChemin.java) implements Dijkstra's algorithm.
- The graph is drawn with JavaFX and [SmartGraph](https://github.com/brunomnsilva/JavaFXSmartGraph).
- `lib/villesJFC.jar`, supplied with the assignment, provides the cities and their neighbours.

## Run it

```bash
./mvnw clean javafx:run
```

## Team

Rayane Rousseau, Etienne Focquet and [MeijiRestored](https://github.com/MeijiRestored).
