# Environment.py

## `class Environment`
<!-- Encompasses the entire system -->
The *environment* is the container for everything that exists in a agent-oriented system. The `Environment` class that represents this container and consists of the following:

### Fields
- `physics`

  An instance of a `Physics` object.

- `ambient`

  An instance of an `Ambient` object.

- `processes`

  A list / tuple of `Process` objects.

### Methods
- `__init__(physics, ambient, processes)`
- `simulate(cycles)`

## `class Ambient`
<!-- Describes Entities in Environment (Agents + Objects) --> 

## `class Physics`
<!--  -->