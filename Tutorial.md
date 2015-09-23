# Flint Tutorial (version 1.0)

**This article is a still work-in-progress and subject to change.**

This is the official tutorial for developing minigames with the Flint engine. Please note that while extensive, this tutorial is not exhaustive, and should be used alongside [the official documentation] [doc] of the API.

## Table of Contents
- [Intro] [secIntro]
- [Doctrine] [secDoctrine]
- [Objects] [secObjects]
- [Using Flint] [secUsingFlint]
  - [Creating a `Minigame`] [secUFMinigame]
  - [Configuring Your Minigame] [secUFConfig]
  - [Creating Arenas] [secUFArenas]
  - [Creating Rounds] [secUFRounds]
  - [Managing Players] [secUFPlayers]
  - [Creating and Managing Teams] [secUFTeams]
  - [Metadata] [secUFMetadata]
    - [Persistence] [secUFPersistence]
  - [Lobby Signs] [secUFLobbySigns]
  - [Events] [secUFEvents]
  - [Mind the Orphans] [secUFOrphans]
- [Conclusion] [secConclusion]

## Intro
Flint is a high-level, platform-agnostic engine designed to ease the task of developing minigames for *Minecraft*. It assumes responsibility for several generic minigame systems, such as arena, round, and player management, greatly reducing code redundancy by removing the need for inclusion of this generic code in every minigame plugin written.

## Doctrine
The basic doctrine of Flint is that it should provide as much flexibility as possible to projects utilizing it without compromising functionality. Therefore, non-configurable components or features should be avoided at all costs. Branching off from this is an avoidance of over-abstraction: the API is designed to be cleaner and more pleasant to use than the moving parts inside, but it is not meant to be a black box, and therefore does not fix in place the finer details of its functionality. Furthermore, it distinguishes itself as an engine as opposed to a framework by serving more as a collection of utilities than a plugin within itself.

## Objects
Flint is highly object-oriented, and contains object representations of most elements found within a minigame. This section will enumerate these various objects.

#### [`Minigame`] [objMinigame]
The `Minigame` object is the core of a minigame's functionality: it provides central control of all aspects of the game, and all other objects are obtained through it. It represents a single minigame plugin.

#### [`Arena`] [objArena]
The `Arena` object represents a physical arena managed by the engine. It contains mostly location information, but may also store arbitrary metadata assigned by its owning plugin.

#### [`Round`] [objRound]
The `Round` object represents an ongoing round within an `Arena`. It contains primarily state information, such as currently contained players, timer information, and team information. An `Arena` may only ever contain a single `Round`.

#### [`LifecycleStage`] [objLifecycleStage]
A `LifecycleStage` is an immutable object relating to the timing system. Each `Round` is created with an ordered set of `LifecycleStage`s, and will initially be set to the first value within it. Each stage defines an ID (used for reference) and an integer representing the duration it lasts for before progressing to the next stage (although stages may be infinite by defining a duration of `-1`). Upon the duration being reached or being so instructed by its owning plugin, a `Round` will progress to the next defined stage. If the current stage is the last defined, the `Round` will be ended by the engine.

#### [`Challenger`] [objChallenger]
The `Challenger` object represents a player who is currently entered into a `Round`. It is associated with a player on the server via a unique identifier (`UUID`) and username. It contains state information such as its owning `Round`, and its current `Team` (discussed below).

#### [`Team`] [objTeam]
A `Team` represents a collection of `Challengers` associated with each other. This object is primarily intended as a convenient way of tracking teams within a `Round`, although it is utilized by the engine for features such as friendly fire toggling and team chat.

#### [`ConfigNode`] [objConfigNode]
A `ConfigNode` represents a key for a config value which may be set for a `Minigame`. It contains information regarding its ID, value type, and default value.

#### [`RoundConfigNode`] [objRoundConfigNode]
The `RoundConfigNode` object is a child of `ConfigNode`. It represents a node which may be set both globally for a `Minigame`, and locally for a single `Round`.

#### [`Metadata`] [objMetadata]
The `Metadata` object contains metadata information. This information is either associated with an object which implements the `Metadatable` interface, or a key within a parent `Metadata` object (allowing for a data hierarchy). It may be assigned arbitrary key-value pairs.

#### [`PersistentMetadata`] [objPersistentMetadata]
The `PersistentMetadata` object is an object-oriented child of `Metadata`. It holds some important differences from its parent, however. First, it may be associated with objects which implement the `PersistentMetadatable` interface (as opposed to the base `Metadatable` interface). Second, values may not be of an arbitrary type; rather, they must be a primitive type, a `String`, or a child `PersistableMetadata`. Lastly, information stored within a `PersistableMetadata` object will be permanently persisted, even across server restarts.

#### [Events] [objEvents]
Flint defines several event classes, each representing a certain event which may occur within the engine. Events are posted via Guava's event bus (note that this will be a separate bus from the base server's).

#### [`Location3D`] [objLocation3D]

The `Location3D` object represents a 3-dimensional point, optionally with an associated world name. This will generally be an analog to the platform-native location object.

#### [`Boundary`] [objBoundary]
The `Boundary` object represents a cuboid and consists of two `Location3D` objects situated at the extreme corners of the region on all three axes. Boundaries are an essential part of an `Arena`, and are used both to contain players and to track actions which will be rolled back upon a `Round` within it ending.

#### [`LobbySign`] [objLobbySign]
The `LobbySign` object represents a registered lobby sign in the world. Lobby signs are used to display information about arenas and optionally allow plugins to provide a physical way to interact with the round.

## Getting Started

### Creating a `Minigame`

Now that you're familiar with the objects defined by the framework, it's time to get started making a minigame. The first thing you'll need to do is create your core `Minigame` object. This may be done through the `FlintCore` class, which serves to provide methods relevant to the engine as a whole rather than a single minigame.

```
Minigame minigame = FlintCore.registerPlugin(myPluginName);
```

This will provide you with a central `Minigame` object for controlling your minigame, which will be used throughout the tutorial. (Note: `myPluginName` should represent the name of your plugin as registered with the server.)

### Configuring Your Minigame

As described in the [Objects] [secObjects] section, minigames may be configured through the use of `ConfigNodes`. To assign a value to a node, call `minigame.setConfigValue(ConfigNode.SOME_NODE, someValue)` (where `SOME_NODE` is the name of the node and `someValue` is an object or primitive you wish to assign). A full enumeration of available config nodes with their respective descriptions may be found [in the documentation] [docConfigNode].

As of Flint 1.0, the only required node is `DEFAULT_LIFECYCLE_STAGES`. This will define the default `LifecycleStages` to assign to a round upon creation and will later allow you to create a `Round` in an `Arena` without providing any additional parameters. To set this value, model your code off the following:

```
// create the stages
// note: it is recommended you store your LifecycleStages as global variables so they may be referenced later
final LifecycleStage stage1 = new LifecycleStage("first", 60); // called first with a length of 60 seconds
final LifecycleStage stage2 = new LifecycleStage("second", 120); // called second with a length of 120 seconds

// build the ImmutableSet
ImmutableSet<LifecycleStage> stages = ImmutableSet.<LifecycleStage>builder().add(stage1).add(stage2).build();

// assign the config value (assuming minigame has been defined previously)
minigame.setConfigValue(ConfigNode.DEFAULT_LIFECYCLE_STAGES, stages);
```

### Creating Arenas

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

### Creating Rounds

Once you have an `Arena` object, you can use it to create a round. To do this, simply call `arena.createRound()`. (Optionally, you may provide an `ImmutableSet` of `LifecycleStages` to use for this particular `Round`, but without this parameter, the new round will default to the config value set previously.) This call will return a new `Round` object containing state information, which you may use to manipulate the activity of the arena. 

The round's timer will be active by default; however, you may stop it if you wish by calling `round.setTimerTicking(false)`. It will also default to the first defined `LifecycleStage`. You may set it to a particular stage by calling `round.setLifecycleStage(someStage)` (where `someStage` is a `LifecycleStage`), or advance it to the next defined stage by calling `round.nextLifecycleStage()`. When you want the round to end and be deinitialized, you may call `round.end()` (optionally, calling `round.end(false)` will disable the rollback feature on this particular round).

### Managing Players

Now that you've got your `Round` object, it's time to add some players to it. Let's say you have a player `UUID` called `playerUuid`, obtained through a command or world event. You can add this player to the round by calling `round.addChallenger(playerUuid)`. (Please note that this method will only accept `UUIDs`, as this is currently the standard mode of identification for players in Minecraft.) The method will return a `Challenger` object (named as such to avoid conflict with general modding APIs), which may be used to observe and control the player within the round. Additionally, the player will have their inventory stored to disk and cleared ("pushed") and be teleported into the arena.

Now, let's say you have a player `UUID`, but you're not sure if the player is in a round or not. If you have a `Minigame` object, you can use it to obtain a `Challenger` object from a `UUID`. Calling `minigame.getChallenger(uuid)` will return an `Optional<Challenger>` object. If calling `isPresent()` on this object returns true, the player with the `UUID` is in a round, and you can obtain the respective `Challenger` object by calling `get()` on the `Optional`.

### Creating and Managing Teams

Flint includes a team API in its specification. `Team` objects are associated with rounds and may contain a number of challengers within their respective rounds. This API is designed primarily for the convenience of those using Flint; however, implementations do include a mechanism for blocking combat among team members (i.e. "friendly fire"), which may be toggled via a `ConfigNode` (it is enabled by default).

The `Round` interface contains several methods for creating and getting teams. The `Challenger` interface contains the `getTeam()` method, used to get its current `Team`. The `Team` interface contains methods for adding and removing challengers from it. Please see the official API documentation for more information.

### Metadata

Flint contains a metadata API, used to attach arbitrary data to Flint objects. If an object extends the `MetadataHolder` interface, it may be used to obtain `Metadata` object, which may then be used to assign data. Consider the following code:

```
Round round = ...; // assuming this is initialized previously

Metadata metadata = round.getMetadata(); // get the Metadata object attached to the Round

if (metadata.has("someKey")) { // check whether a certain key is defined
    // do something
}

String stringData = metadata.<String>get("stringData"); // get a String attached with the key "stringData"

metadata.set("newKey", "someValue"); // attach new data with the key "newKey"

Metadata someStructure = metadata.createStructure("aStructure"); // create a child Metadata object
someStructure.set("someSubValue", "aValue"); // attach data to the child Metadata
```

#### Persistence

Certain Flint objects (as of version 1.0, `Arenas`) may be assigned persistent metadata which it will retain across server reloads or restarts. Consider the following code:
```
Arena arena = ...; // assuming this is initialized previously

PersistentMetadata metadata = arena.getPersistableMetadata(); // get the persistent metadata

MyObject.Serializer serializer = MyObject.getSerializer();

metadata.<MyObject>get("someKey", serializer); // get a value and deserialize it with serializer

metadata.set("someOtherKey", myObject, serializer); // set a value and serialize it with serializer
```

Because `PersistentMetadata` only support primitive and string values, `Serializers` must be used to serialize arbitrary objects to `Strings`. `MyObject` might look like this:
```
public class MyObject {
    private static final Serializer SERIALIZER = new Serializer();

    private String someString;
    private int someInt;

    public MyObject(String str, int i) {
        this.someString = str;
        this.someInt = i;
    }

    // some getters and setters

    public Serializer getSerializer() {
        return SERIALIZER;
    }

    static class Serializer implements net.caseif.flint.serialization.Serializer<MyObject> {
        private Serializer() {}

        @Override
        public String serialize(MyObject obj) {
            return obj.someString + ";" + obj.someInt;
        }

        @Override
        public MyObject deserializer(String serial) {
            // serial should be validated first
            String str = serial.split(";")[0];
            int i = Integer.parseInt(serial.split(";")[1]);
            return new MyObject(str, i);
        }
    }
}
```

### Lobby Signs

Flint includes an API for lobby signs. Lobby signs are physical signs in the world which display select information about an arena. They may be created automatically by players via the lobby wizard, initiated by creating a sign with a certain sequence for the first line. This sequence is equal to the title of the minigame they wish to create a lobby sign for in square brackets. For instance, if the minigame is called "Spleef", the wizard would be initiated by the line "[Spleef]".

However, they may also be created manually by minigame plugins via methods in `Arena`. These methods are well-documented and may be viewed in the [official API documentation] [docArena] for the `Arena` interface. Additionally, `LobbySign` and its subinterfaces may be viewed [in the documentation] [docLobbySign] as well.

### Events

Flint includes an event system for the purpose of granting minigame plugins control over actions which take place within them. Consider the following listener:

```
@Subscribe
public void onChallengerJoinRoundEvent(ChallengerJoinRoundEvent event) {
    Challenger challenger = event.getChallenger();
    // do something with the challenger
}
```

This listener would be registered when the minigame is initialized. If it is contained by a class called `MinigameListener`, it would be registered via this code:

```
minigame.getEventBus().register(new MinigameListener());
```

Events are considered immutable (except for `ChallengerLeaveRoundEvent`, for which the return point may be set) and are called after their respective action has taken place (with an exception again for `ChallengerLeaveRoundEvent`, which waits to teleport the player until after the event has been posted).

All event classes defined by the API may be found in the [official API documentation] [doc].

### Mind the Orphans

Flint is very hierarchical in nature, in that most objects have a parent of some sort. Because of this, it introduces the concept of logical orphans, objects which have been removed from their parents (e.g. a challenger being removed from a round) or whose parents have become obsolete (e.g. a round containing challengers ending). When an object becomes logically orphaned, a special flag is set which will cause all of its methods to throw an `OrphanedObjectException` upon invocation. The purpose of this is to safeguard against minigames storing and using references to obsolete objects, and therefore will (ideally) never be invoked in any other case.

## Conclusion

This concludes the Flint tutorial. Please note that this tutorial is not exhaustive, and does not describe every aspect of the API. For more information on how to use Flint, please visit [the official API documentation] [doc], as it contains a detailed description of every defined public class and method.

If you have suggestions for how the tutorial could be improved, please contact me at <me@caseif.net>. If you have a suggestion for how the API could be better, please create [an issue] [issue] or [a pull request] [pr] in the Github repository.

Thanks for reading! I've put a lot of time into this project, so I hope you enjoy using it as much as I did creating it.

[doc]: http://jd.caseif.net/flint/1.0/
[docArena]: http://jd.caseif.net/flint/1.0/net/caseif/flint/arena/Arena.html
[docConfigNode]: http://jd.caseif.net/flint/1.0/net/caseif/flint/config/ConfigNode.html
[docLobbySign]: http://jd.caseif.net/flint/1.0/net/caseif/flint/lobby/LobbySign.html

[secIntro]: #intro
[secDoctrine]: #doctrine
[secObjects]: #objects
[secUsingFlint]: #getting-started
[secConclusion]: #conclusion

[secUFMinigame]: #creating-a-minigame
[secUFConfig]: #configuring-your-minigame
[secUFArenas]: #creating-arenas
[secUFRounds]: #creating-rounds
[secUFPlayers]: #managing-players
[secUFTeams]: #creating-and-managing-teams
[secUFMetadata]: #metadata-1
[secUFPersistence]: #persistence
[secUFLobbySigns]: #lobby-signs
[secUFEvents]: #events-1
[secUFOrphans]: #mind-the-orphans

[objMinigame]: https://github.com/caseif/Flint/blob/master/src/main/java/net/caseif/flint/minigame/Minigame.java
[objArena]: https://github.com/caseif/Flint/blob/master/src/main/java/net/caseif/flint/arena/Arena.java
[objRound]: https://github.com/caseif/Flint/blob/master/src/main/java/net/caseif/flint/round/Round.java
[objLifecycleStage]: https://github.com/caseif/Flint/blob/master/src/main/java/net/caseif/flint/round/LifecycleStage.java
[objChallenger]: https://github.com/caseif/Flint/blob/master/src/main/java/net/caseif/flint/round/challenger/Challenger.java
[objTeam]: https://github.com/caseif/Flint/blob/master/src/main/java/net/caseif/flint/round/challenger/Team.java
[objConfigNode]: https://github.com/caseif/Flint/blob/master/src/main/java/net/caseif/flint/config/ConfigNode.java
[objRoundConfigNode]: https://github.com/caseif/Flint/blob/master/src/main/java/net/caseif/flint/config/RoundConfigNode.java
[objMetadata]: https://github.com/caseif/Flint/blob/master/src/main/java/net/caseif/flint/metadata/Metadata.java
[objPersistentMetadata]: https://github.com/caseif/Flint/blob/master/src/main/java/net/caseif/flint/metadata/persist/PersistentMetadata.java
[objEvents]: https://github.com/caseif/Flint/blob/master/src/main/java/net/caseif/flint/event
[objLocation3D]: https://github.com/caseif/Flint/blob/master/src/main/java/net/caseif/flint/util/physical/Location3D.java
[objBoundary]: https://github.com/caseif/Flint/blob/master/src/main/java/net/caseif/flint/util/physical/Boundary.java
[objLobbySign]: https://github.com/caseif/Flint/blob/master/src/main/java/net/caseif/flint/lobby/LobbySign.java

[issue]: https://github.com/caseif/Flint/issues/new
[pr]: https://github.com/caseif/Flint/pulls