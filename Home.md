This wiki is where I'll be documenting all of the design/implementation decisions I make along the way.  I'll create high-level sections on this main page with links to more detailed pages under each section.

_Disclaimer: This documentation assumes at least a general knowledge of game engine use.  I will not be discussing how to make a game, but rather the design, implementation, and use of some more advanced programming techniques._

# Motivation
The design of our engine is inspired primarily by this [Intel article].  I've always been fascinated with game engines even before there was a such thing as a packaged scene graph product.  This engine will be cross-platform, supporting Linux/MacOSX/Windows, open source (obviously), and DEEPLY multi-threaded.  I'd like to take a from-scratch look at building a multi-threaded game engine.

# Examples
I'm including an `/examples` directory at the root of the project which will be used both as a test bed as well as provide examples for client application development (hopefully built fairly organically as we build/test different engine features.

  - [Basic Engine inclusion/use](https://github.com/thebadmonkeydev/evo/tree/master/examples/ex01)

# Structure of this wiki
Since this wiki serves to document both the engine design/implementation process as well as it's usage in developing higher order games or simulations.  Every page on the wiki is denoted by a prefix in it's title that indicates which the page is referring to (design vs. usage).  Engine design documentation pages will have titles like `Design - Logging` and pages referring to usage will be labeled like this `Usage - Logging`.

# Engine Architecture

- [[Core|Core]]
  - Configuration
    - [[Engine Configuration|Engine Configuration]]
    - [[Game Configuration|Game Configuration]]
  - [[Memory Management|Memory]]
  - [[Logging|Logging]]

- [[Framework|Framework namespace]]

- [[Managers|Managers namespace]]

- [[System Interfaces|Interfaces]]

- [[Systems|Systems]]


[Engine Foundations]:https://github.com/badmonkeys/engine/projects/2
[Intel article]:https://software.intel.com/en-us/articles/designing-the-framework-of-a-parallel-game-engine/
