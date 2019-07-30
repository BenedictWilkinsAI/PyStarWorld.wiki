# Environment.py

## `class Environment`
The *environment* is the container for everything that exists in a agent-oriented system. The `Environment` class that represents this container.

## `class Ambient`
The *ambient* acts as a container for things that exist within the environment, such as *agents* and *objects*. The `Ambient` class represents this

## `class Physics`
The *physics* of an environment are responsible for the actions that can be performed in said environment. Our `Physics` class is also responsible for the execution of `Action` objects and for notifying the correct `Agent` about said action.