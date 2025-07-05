# Action (Action)

Performs logic grouped as a singular unit.

Grouping logic in software development, let alone game development, is a non-trivial task. A lot of logic is also shared between different elements that otherwise are nothing alike. The Action allows for code to be separated into individual tasks for simplicity, reusability, and flexibility in game logic, UI logic, and more.

# Action Factory (ActionFactory)

Interface for creating actions with editor-controlled parameters.

This resource decouples the actual Actions processed by Action Lists from the data that is used to create them. This allows for hot-reloadable game logic that can be shared between objects that use Actions, as well as for use cases where logic is agnostic of the Action created by an instance of this resource.

# Action List (ActionList)

A general-purpose command pattern system.

The command pattern is extremely important to game development. Many actions in games are done in discrete sequences, which is painful to define manually in code. AnimationPlayers and Tweens serves this purpose somewhat, but are not flexible enough for complex behaviors. The Action List is a solution for executing any game logic in any order desired, with methods for manipulating and organizing game logic in separable Actions in ways that are not possible with AnimationPlayers or Tweens alone.

# Action Processor (ActionProcessor)

Manages the collection and processing of Action Lists in update loops.

Manually creating, executing, organizing, and intertwining discrete and continuous logic in a game object's update loops (ex. Godot's Node and Node._process / Node._physics_process) is always cumbersome. The ActionProcessor simplifies this by abstracting out the update loops using Action Lists and allows for complex logic to be manipulated in the aforementioned ways by adding Actions of any kind to them.

One can think of this as an "actor" class, similar to other game engines, but unlike the actors in other engines, an "action processor" is more generic and can be applied to objects not necessarily part of the visible or audible game world (e.g. game systems, game UI, etc.).

# Bitset (Bitset)

A vector of an arbitrary number of bits.

# Box (Box)

A reference-counted wrapper around a value by itself or inside an object.

This class serves to act like a "reference" in GDScript. Primitive values are not passed by reference, and you cannot pass a reference to a member variable (except in certain situations, like with the Tween). This would mean duplicating code to pass around values of particular objects to other places, so the Box lets one do this, and adds additional functionality to access specific parts of complex objects.

# Box Filler (BoxFiller)

Interface for initializing Boxes in the editor.

This class provides an extension interface for the Box class, since it is difficult to accommodate for all kinds of data to initialize in the editor. Inherit from this class to create designer-controlled values for Resources that use Boxes.

# Color Box Filler (ColorBoxFiller)

Fills the associated Box with a Color.
