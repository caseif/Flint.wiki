# Flint Tutorial

**This article is a work-in-progress and highly subject to change.**

This is the official tutorial for developing minigames with the Flint engine.

## Table of Contents
- [Intro](#intro)
- [Doctrine](#doctrine)
- [Objects](#objects)

## Intro
Flint is a high-level, platform-agnostic engine designed to ease the task of developing minigames for *Minecraft*. It assumes responsibility for several generic minigame systems, such as arena, round, and player management, greatly reducing code redundancy by removing the need for inclusion of this generic code in every minigame plugin written.

## Doctrine
The basic doctrine of Flint is that it should provide as much flexibility as possible to projects utilizing it without compromising functionality. Therefore, non-configurable components or features should be avoided at all costs. Branching off from this is an avoidance of over-abstraction: the API is designed to be cleaner and more pleasant to use than the moving parts inside, but it is not meant to be a black box, and therefore does not fix in place the finer details of its functionality. Furthermore, it distinguishes itself as an engine as opposed to a framework by serving more as a collection of utilities than a plugin within itself and deferring flow of control primarily to software built upon it.

## Objects
Flint is highly object-oriented, and contains object representations of most elements found within a minigame. This section will enumerate these various objects.

#### [`Minigame`](https://github.com/caseif/Flint/blob/master/src/main/java/net/caseif/flint/minigame/Minigame.java)
The `Minigame` object is the core of a minigame's functionality: it provides central control of all aspects of the game, and all other objects are obtained through it. It represents a single minigame plugin.

#### [`Arena`](https://github.com/caseif/Flint/blob/master/src/main/java/net/caseif/flint/arena/Arena.java)
The `Arena` object represents a physical arena managed by the engine. It contains mostly location information, but may also store arbitrary metadata assigned by its owning plugin.

#### [`Round`](https://github.com/caseif/Flint/blob/master/src/main/java/net/caseif/flint/round/Round.java)
The `Round` object represents an ongoing round within an `Arena`. It contains primarily state information, such as currently contained players, timer information, and team information. An `Arena` may only ever contain a single `Round`.

#### [`LifecycleStage`](https://github.com/caseif/Flint/blob/master/src/main/java/net/caseif/flint/round/LifecycleStage.java)
A `LifecycleStage` is an immutable object relating to the timing system. Each `Round` is created with an ordered set of `LifecycleStage`s, and will initially be set to the first value within it. Each stage defines an ID (used for reference) and an integer representing the duration it lasts for before progressing to the next stage (although stages may be infinite by defining a duration of `-1`). Upon the duration being reached or being so instructed by its owning plugin, a `Round` will progress to the next defined stage. If the current stage is the last defined, the `Round` will be ended by the engine.

#### [`Challenger`](https://github.com/caseif/Flint/blob/master/src/main/java/net/caseif/flint/round/challenger/Challenger.java)
The `Challenger` object represents a player who is currently entered into a `Round`. It is associated with a player on the server via a unique identifier (`UUID`) and username. It contains state information such as its owning `Round`, and its current `Team` (discussed below).

#### [`Team`](https://github.com/caseif/Flint/blob/master/src/main/java/net/caseif/flint/round/challenger/Team.java)
A `Team` represents a collection of `Challengers` associated with each other. This object is primarily intended as a convenient way of tracking teams within a `Round`, although it is utilized by the engine for features such as friendly fire toggling and team chat.

#### [`ConfigNode`](https://github.com/caseif/Flint/blob/master/src/main/java/net/caseif/flint/config/ConfigNode.java)
A `ConfigNode` represents a key for a config value which may be set for a `Minigame`. It contains information regarding its ID, value type, and default value.

#### [`RoundConfigNode`](https://github.com/caseif/Flint/blob/master/src/main/java/net/caseif/flint/config/RoundConfigNode.java)
The `RoundConfigNode` object is a child of `ConfigNode`. It represents a node which may be set both globally for a `Minigame`, and locally for a single `Round`.

#### [`Metadata`](https://github.com/caseif/Flint/blob/master/src/main/java/net/caseif/flint/metadata/Metadata.java)
The `Metadata` object contains metadata information. This information is either associated with an object which implements the `Metadatable` interface, or a key within a parent `Metadata` object (allowing for a data hierarchy). It may be assigned arbitrary key-value pairs.

#### [`PersistableMetadata`](https://github.com/caseif/Flint/blob/master/src/main/java/net/caseif/flint/metadata/persist/PersistableMetadata.java)
The `PersistableMetadata` object is an object-oriented child of `Metadata`. It holds some important differences from its parent, however. First, it may be associated with objects which implement the `PersistentMetadatable` interface (as opposed to the base `Metadatable` interface). Second, values may not be of an arbitrary type; rather, they must be a primitive type, a `String`, or a child `PersistableMetadata`. Lastly, information stored within a `PersistableMetadata` object will be permanently persisted, even across server restarts.

#### [Events](https://github.com/caseif/Flint/blob/master/src/main/java/net/caseif/flint/event)
Flint defines several event classes, each representing a certain event which may occur within the engine. Events are posted via Guava's event bus (note that this will be a separate bus from the base server's).

#### [`Location3D`](https://github.com/caseif/Flint/blob/master/src/main/java/net/caseif/flint/util/physical/Location3D.java)

The `Location3D` object represents a 3-dimensional point, optionally with an associated world name. This will generally be an analog to the platform-native location object.

#### [`Boundary`](https://github.com/caseif/Flint/blob/master/src/main/java/net/caseif/flint/util/physical/Boundary.java)
The `Boundary` object represents a cuboid and consists of two `Location3D` objects situated at the extreme corners of the region on all three axes. Boundaries are an essential part of an `Arena`, and are used both to contain players and to track actions which will be rolled back upon a `Round` within it ending.

#### [`LobbySign`](https://github.com/caseif/Flint/blob/master/src/main/java/net/caseif/flint/lobby/LobbySign.java)
The `LobbySign` object represents a registered lobby sign in the world. Lobby signs are used to display information about arenas and optionally allow plugins to provide a physical way to interact with the round.

## Getting Started

Now that you're familiar with the objects defined by the framework, it's time to get started making a minigame. The first thing you'll need to do is create your core `Minigame` object. This may be done through the `FlintCore` class, which serves to provide methods relevant to the engine as a whole rather than a single minigame.

```
Minigame minigame = FlintCore.registerPlugin(myPluginName);
```

This will provide you with a central `Minigame` object for controlling your minigame, which will be used throughout the tutorial. (Note: `myPluginName` should represent the name of your plugin as registered with the server.)

Next, let's focus on creating arenas. Arenas are necessary for minigames to function, as every `Round` is contained by one. To create an arena, consider the following code:

```
String id = "my-first-arena";
String displayName = "My First Arena";
Location3D initialSpawn = ...; // initialized elsewhere
Boundary boundary = ...; // also initialized elsewhere
Arena arena = minigame.createArena(id, displayName, initialSpawn, boundary);
```

This will create a new arena for use with the plugin with the given parameters. Let's run through them:

`id` — The internal ID of the new arena. Used within the library and with the lobby sign wizard. Note that this will be converted to lowercase by the engine.  
`displayName` — The "friendly" name of the arena as displayed to players.  
`initialSpawn` — The initial spawn point of the arena. This would presumably be defined through player input or location. It serves as the first and only spawn point in the new arena (until you add more, that is).  
`boundary` — The boundary of the arena. The boundary is used both in containing players (who will be teleported back inside by default upon breaching it), and by the rollback engine to determine which actions to log for rollback.

Optionally, the `displayName` parameter may be omitted — in this case, the ID will be used as the display name in its original case (i.e. if the `id` parameter is "Something" (mixed-case), the internal ID will be stored as "something" (lowercase) while the display name will be stored as "Something" (original case)).