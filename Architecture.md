> I built DAWG from scratch having little idea what the architecture would look like. Although the code became somewhat of a monster, patterns prevailed and the ideas that you are about to read were developed. The only thing I'm 100% sure about is that the architecture can always be improved.

# Pillars

The following list contains the most important, as my professor would call them, quality factors.

1. It must be easy to add new functionality to the DAW (extendability).
2. It must be easy to modify the functionality of the DAW (modifiability).
3. The state of the project must be able to be serialized and unserialized (serializability).
4. The software must be easy af to use (usability).
5. The software must look fantastic (desirability).

# Core Components
## Audio API
This element of the architecture is the audio API layer which, as the name suggests, deals with lots of the core audio functionality of the DAW. I good introduction to audio processing can be found in the Mozilla web docs.

[Web Audio API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API)

DAWG enhances the Web Audio API to add scheduling capabilities, along with some useful abstractions and other functionality.

TODO add information from other documents.

## Extensions
# Overview

The extension pattern exists to improve the modularity of the codebase. New functionality can be added on top of an API without having to modify the core code. The functionality that extensions can add is entirely dependent on the API upon which they are built. This design pattern also enables third party developers to easily add functionality to the application; however, this requires the development of some sort of extension marketplace.

In addition to an API (system facade), extensions also require hooks. For example, each extension should be able to run code when activated and deactivated. Extensions should also be given some sort of context from which they can retrieve/store data. This data should be serialized to the filesystem when the application quits and deserialized during application startup. Finally, extensions should be able to return an API that other extensions can use.

# Definition

DAWG maintains a very loose definition of an extension. Each extension has a startup sequence, 

# **Core Extensions**

Core extensions provide the core features of the API that is used by other extensions. For example, the `palette`, `busy`, and `theme` extensions are core to Vusic and are thus found in the `core` package. Unlike typical extensions, these are the first extensions activated during startup (ie. during import) and are exported in the system facade. Each of these extensions provides some sort of API to their aspect of the system. For example, the `theme` extension returns a function that can be called to change the theme of Vusic.

# **Other Extensions**

These consist of extensions found within the Vusic codebase that do not return an API (ie. `backup`, `record`) and all third-party extensions. Instead of being activated on import, these extensions export an `Extension` object that can be activated when necessary. Because third party

# **Startup Sequence**
The startup sequence is one of the most important aspects to understand. The first thing that we must do is identify which project we are currently opening. This is important as some of data that we load and then use within our project is dependant upon the project that is currently opened. For example, the `backup` extension stores a `boolean` for each project that says if a project should be backed up or not. Before we can initialize any extension, the project must be identified and the appropriate data must be loaded from the file system.

## Application Framework
TODO