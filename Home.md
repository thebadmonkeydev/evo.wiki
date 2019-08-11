This wiki is where I'll be documenting all of the design/implementation decisions I make along the way.  I'll create high-level sections on this main page with links to more detailed pages under each section.

# Active Projects
- [Engine Foundations]

# Engine Architecture
_The design of our architecture will be inspired primarily by this [Intel article]._

## Framework
> The framework is responsible for tying in all the different pieces of the engine together. Engine initialization occurs within the framework, with the exception of the managers which are globally instantiated. The information about the scene is also stored in the framework.

[[Read more...|Framework namespace]]

## Managers

## Systems


[Engine Foundations]:https://github.com/badmonkeys/engine/projects/2
[Intel article]:https://software.intel.com/en-us/articles/designing-the-framework-of-a-parallel-game-engine/