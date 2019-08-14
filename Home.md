This wiki is where I'll be documenting all of the design/implementation decisions I make along the way.  I'll create high-level sections on this main page with links to more detailed pages under each section.

# Motivation
The design of our engine is inspired primarily by this [Intel article].  I've always been fascinated with game engines even before there was a such thing as a packaged scene graph product.  This engine will be cross-platform, supporting Linux/MacOSX/Windows, open source (obviously), and DEEPLY multi-threaded.  I'd like to take a from-scratch look at building a multi-threaded game engine.

# Examples
I'm including an `/examples` directory at the root of the project which will be used both as a test bed as well as provide examples for client application development (hopefully built fairly organically as we build/test different engine features.

# Active Projects
- [Engine Foundations]

# Engine Architecture

## Framework
> The framework is responsible for tying in all the different pieces of the engine together. Engine initialization occurs within the framework, with the exception of the managers which are globally instantiated. The information about the scene is also stored in the framework.

[[Read more...|Framework namespace]]

## Managers
> The managers provide global functionality within the engine and are implemented as singletons, meaning there will only be one instantiation made available for each type of manager. The reason they are singletons is because their resources should not be duplicated as they will cause redundancy and potential processing performance implications. They also provide common functionality that will be useable across all the systems.

[[Read more...|Managers namespace]]

## Interfaces
> The interfaces are the means of communication between the framework, the managers, and the systems. The framework and the managers reside within the engine and therefore the framework has direct access to the managers. The systems, however, reside outside of the engine and have different functionality from each other making it necessary to have a common method for accessing them. Also, the systems do not have direct access to the managers so they also need a method for accessing the managers but not necessarily the full functionality as certain items should only be accessible to the framework.

> The interfaces provide a set functionality that needs to be implemented in order to have a common method of access. This makes it unnecessary for the framework to know the details about a specific system as it can communicate to it through a known set of calls.

[[Read more...|Interfaces]]

## Systems
> The systems are what provide the game functionality to the engine. Without them the engine would just spin endlessly without any tasks to perform. In order to keep the engine from having to know about all the different system types, systems must implement the interfaces described in section 4.3, “System Interfaces”. This makes it much simpler to add a new system to the engine since the engine won’t need to know about the details.

[[Read more...|Systems]]


[Engine Foundations]:https://github.com/badmonkeys/engine/projects/2
[Intel article]:https://software.intel.com/en-us/articles/designing-the-framework-of-a-parallel-game-engine/
