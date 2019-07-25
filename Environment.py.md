# Environment.py

## `class Environment`
The *environment* is the container for everything that exists in a agent-oriented system. The `Environment` class that represents this container and consists of the following:

### Fields
- `physics`

  An instance of a `Physics` object.

- `ambient`

  An instance of an `Ambient` object.

- `processes`

  A list / tuple of `Process` objects.

### Methods
- `Environment(physics, ambient, processes)`

  The initializer for the `Environment` class. Each parameter is described in the above `Fields` section.

- `simulate(cycles)`

  Performs `cycles` number of cycles. The `Physics` changing the state of the `Environment` during each cycle through event processing.


## `class Ambient`
The *ambient* acts as a container for things that exist within the environment, such as *agents* and *objects*. The `Ambient` class represents this and consists of the following:

### Fields
- `agents`
  A list / tuple of `Agent` objects.

- `objects`
  A list / tuple of objects. Conceptually, these objects are inanimate and are meant for agents to interact with (e.g. coloured blocks, different sized discs, etc).

### Methods
- `Ambient(agents, objects)`
  The initializer for the `Ambient` class. Each parameter is described in the above `Fields` section.


## `class Physics`
The *physics* of an environment are the actions that can be performed in said environment. Because, conceptually, they're responsible for actions, our `Physics` class is also responsible for the execution of `Action` objects and for notifying every `Agent` about said action. It consists of the following:

### Fields
- `subscriptions`
  A dictionary with `Event` types mapped to instances that wish to perceive said event. PyStarWorld uses  a combination of the content based and type based [publish and subscribe patterns](https://en.wikipedia.org/wiki/Publish%E2%80%93subscribe_pattern) to figure out which objects can perceive which events.

- `actions`
  A list / tuple of `Action` objects possible in the environment.

- `preconditions`
  A dictionary with preconditions mapped to their corresponding actions. If an action doesn't have a defined precondition, then the `default_precondition` is applied. This is described in the `Methods` section below.

- `executors`
  A dictionary of `Action` objects mapped to their corresponding executor lambdas.

### Methods
- `Physics(actions, default_precondition = lambda action, ambient: True)`
  The initializer for the `Physics` class. `actions` is described in the above `Fields` section.

  `default_precondition` is the precondition assigned to an action if it doesn't have one already. By default, its value is `lambda action, ambient: True` - a function that returns `True` - telling the `Physics` object that the action is always possible.

- `makeSubscriptionDictionary(agents)`
  Builds the `subscriptions` dictionary described in the above `Fields` section using the list / tuple of `Agent` o.

- `notify_agents(agents, event)

- `execute(env, attempts)`
