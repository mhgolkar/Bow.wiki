
Here and there in this wiki, we have talked about Hooks, propagated calls and other means of internal communications.
Some of these means are designed to allow integrate different audio, visual and text worlds of your game,
while others may communicate or propagate data or call procedures between the Bow's internal actors.


## Those Little Whisperers!

### Hooks

> Hooks are discussed in multiple different wiki pages specially when we were talking about
> [The Way Things Work](./home#the-way-things-work). This section is mostly a revisit.

Bow runs [Arrow] documents (chapters) as text content and narrative structure of your game.
There is naturally a need to communicate between the systems of Bow internals and your game scenes,
that is to call certain procedures from Arrow documents to be run in [Godot] side.
The main tools we have for such purpose are *Hooks*.

Currently, there are two main kinds of Hooks:
1. Marker Hooks
2. Mood Snippets (as semi-automatic hooks)

#### Marker Hooks

*Marker Hooks* are Arrow *[Marker][arrow-wiki-marker]* nodes with specially formatted labels
that are interpreted by Bow as being procedural/control calls.
Their labels resemble `method[parameters|...]` serialization of a function,
unlike normal markers that are designed simply to log/mark information on a grid.

> You can find them in the Arrow documents in uses such as `![intro]` (in `initializer` scene of `home.arrow` document)
> or `*[transition]` (in `01. Wanderer in the Wind` scene of `intro.arrow`).

When a Marker node with specially formatted label is met by the runtime/interpreter,
it is converted to an element called *`Hook`* and is queued to be picked up by the Console.
When console is reading the queue, it processes each Hook as a possible method call to be propagated.

Any Bow/Godot node (attached script) in your scene tree can react to these propagated calls.
That includes infrastructural Main nodes or Bow [internals](./project-overview#internals),
which means some communications are going to be handled by Bow for free and some will be up to you.

For example asterisk (`*`) is a shorthand for `animate` and exclamation mark (`!`) stands for `load`,
therefore `![intro]` is equal to `load[intro]` and `*[transition]` is the same as `animate[transition]`.
These are routed by console as calls to `Play.load_scene(filename)` and propagated `_hook_animate` calls
which can be captured by game-play scenes such as the `intro.gd` script attached to `intro.tscn`.
Another internally handled shorthand is `&` standing for `chapter` mapped to `Console.chapter(id_or_title, entry:int=-1)`.

Entry and Jump Arrow nodes also create `_hook_entry|jump` with their data passed as parameters,
which target quite niche customization cases (e.g. fancy popup to notify a user on a jump).
You don't need to be worried about them as the entries and jumps are handled by the runtime automatically.

Every other *custom marker hook*, in other words any marker label resembling `method[parameters|...]`,
will be propagated to all the nodes from the root down to the deepest nested child.

> See also console's `_process_block` function and related code if you're looking for more technical information.

Marker Hooks are very useful, because they allow developers to tell Bow runtime and SDK (the game) to activate certain behaviors,
without going to all the headaches of creating, parsing and handling new custom Arrow nodes.
You only need to implement the functionality you want as a handler somewhere inside your game code,
and then hook to it from your Arrow narrative. Call propagation does the rest.
In fact, all the chapter switches and cinematic event triggers are handled in the demo game using such hooks.

#### Mood Snippets

*Mood Snippets* or shortly Moods are semi-automatic cousins of Marker Hooks.
The mood hooks are generated and handled like marker hooks, via Hook elements,
but few of their parameters are automatically detected by the runtime itself
making them very convenient for their special purpose.

Arrow nodes that are conveying a character's expression, namely Dialog and Monolog
can include Mood Snippets in their content to hook into Bow/Godot systems.
The main usage is to manipulate animation system or to modify a character's representation on the screen.
In other words, changing the characters' moods.

From technical point of view, Mood Snippets are tags looking like `[Happy,2,true]`
serializing the mood's *kind*, *level* and *auto-reset* properties inside brackets.
They are detected from beginning of a Dialog line or Monolog text.
Bow ignores similar snippets if they are not at the beginning.
There are other rules to detect them as well:
+ Non-word characters (e.g. whitespace) from the beginning of the string (before starting-bracket) are ignored.
+ Kind can only include english alphabet (`a-zA-Z`), underscore (`_`) and hyphen (`-`).
+ A blank mood is valid and may be used to reset the view to an idle mood.

In general Bow runtime's Mood extraction function is **very eager** to find a match,
so anything between a pair of brackets in the beginning of a target string is potentially a Mood!
The extractor tries to default for each missing segment/property. Even an empty array `[]` would be interpreted as a `[,0,true]` hook.
It also accepts the sign `~` and the keyword `keep` as alternatives for `false` reset value, and every thing else for `true`.
For example, `[Excited,~]` is equal to `[Excited,false]`.

> Note:  
> Mood snippets are extracted from original Arrow data. You don't need them in i18n translations.
> Also note that Mood parameters are separated by comma, while Marker Hook arguments are pipe delimited.

> Tip!  
> Newer versions of [Arrow] have a minimal concept of *Mood* snippets as well.
> For example, during internationalization you would remove mood tags from the original text, as they are taken from the source Arrow data
> not translations, to avoid displaying them to the end user/player. Now if you overwrite/update an exported CSV with tags being removed,
> Arrow editor will understand that removing tags does not mean a change in the original value, and holds your translations valid.
> > There are different rationals why Arrow exports them in the first place. One is that Arrow does not export exclusively for Bow.
> > Other use cases or runtimes may see such data differently. The other is that having them as metadata in the exported CSV files may help
> > with quality of translations (by telegraphing that a sentence is expressed sarcastically for example) or when using these files
> > as a source in your voice recording sessions, to remind you of the feeling behind the words.

When a Dialog line or a Monolog starting with a Mood snippet is met by the Bow runtime,
the tag is going to be converted to a dedicated Hook element (not a marker one), that is standardized (for default values, etc.)
and later propagated by the console as a `_hook_mood(character, mood="", level=0, auto=false)` call.
The `character` parameter is the automatically extracted part that separates moods from normal marker hooks.

Console also keeps track of moods in the system, so it can create a reset/idle hook when character is reappearing, after an auto-reset mood.
To reset the character's previous mood, console propagates a `_hook_mood` with all default arguments including blank mood kind.

> Note:
> As a convention, empty (or invalid) mood kinds can be and are interpreted as a call to reset to *Idle*.
> That means a simple `[]` at the beginning of a line, standardized as `[,0,true]` would be handled as `[idle,0,true]`.

Mood hooks are considered a call for the game-play scenes. You should handle them yourself just like your custom marker hooks.

An implementation of a `_hook_mood` handler is available in the demo Intro scene's script (`res://scenes/scripts/intro.gd`).
That script is a very handy generic scene script, which you can attach to any common cinematic scene and get many functionalities for free.
The mentioned mood handler goes through a bunch of known `mood_trees`, finds the one named after the target character,
then finds the animation state/node named after the mood (kind) from those of the detected tree's, and travels to it.
Moods are handled a little more smartly though. For example `mood_level_naming` template (by default `{mood}_{level}`) can be set by developers,
where the level value of the mood animation name is optional and the closest level is always played.

### Internals' APIs

As mentioned above, [Hooks](#hooks) that are handled automatically such as `!` (shorthand for `load`),
are mostly re-routed to the methods (APIs) of Bow [internals](./project-overview#internals) such as `Play.load_scene`.

Bow internals provide many useful methods. You can call these methods with hooks,
or using Godot's standard (GDScript) function call facilities from your own scripts.

What we like to bring up here is that Bow have been designed and developed with artists and creative people in mind.
In other words, we have tried our best to minimize the chores of programming (in its traditional sense) as much as possible.

For example, the internal actor for Preferences, have multiple methods for reading or writing user settings;
but you would not normally need them, because all the preferences are handled for you by Bow's internal systems, and even exposed to the Arrow chapters.
We wanted you to care more about art and story than code, at least within the defined limits of Bow's open/demo Cinematic Visual Novel game/kit.

This is why you may never even use internal methods! But they are there if you want them.

### Bridges

If you study our [Special Scenes](./special-scenes) of SDK/demo game, you'll find a section of their scripts categorized as *Bridges*.

Bridges are optional methods that can be implemented for the game-play scenes, to allow Bow internals to communicate with them.
Although optional, they are critical for some tasks such as game save and restore to be properly done.

> Tip!  
> For a common cinematic/media scene, you can get all the bridges and even more,
> by simply attaching [Intro](./special-scenes#intro) scene's re-usable script
> (i.e. `res://scenes/scripts/intro.gd` without cloning it) to your scene and
> fine-tune its exported properties.

Here is a list of the main bridges you can implement in your scenes' scripts,
to integrate them with the Bow internals very easily:

+ `func _is_savable() -> bool`

  This method should be implemented in any scene that is going to be savable.
  Lower level game systems such as `Play` and `Memory` would check with this method
  in different situations, specially when user tries to save game, to see if it is allowed.
  If this method is not implemented, or returns `false`, the game will not allow saving in that certain moment.
  > Our reusable Intro script has a simple implementation that would not allow a save,
  > if the overall `persistent_save_prevention` flag is set to `true`,
  > or a particular `animation_player_locking` unit is being played,
  > to dodge hardships of packing and restoring them until they are done!
  > It will also block saving for all the `animation_players` if `animation_player_locking_all` is `true` (default).

+ `func _proceed() -> void`

  This method is called by the Play module when the scene is loaded and the shutter is closed.
  > Intro script reacts differently if the call is due to a saved game being restored or not.
	> For a fresh start, it begins an `entry_chapter` (known by the exported property) optionally from an `entry_node`.
	> For a restoration, it actually does nothing! it expects the player to continue from the console.
  > This is why it does not save when playing cinematic moments, when there is likely no further interaction is available.

+ `func _pack() -> Dictionary`

  Game save and restore are distributed procedures in Bow.
  When saving a scene, Play module would ask its currently held scene to pack and return its own data,
  that would be needed to re-create the exact current moment/state, by calling this method if existent.
  > Intro generic script packs `persistent_properties` for all the `persistent_nodes`, as well as
  > all the `audio_persistent` jukeboxes into a dictionary.

+ `func _unpack(saved: Dictionary) -> void`

  This method is called by the Play module, right when the scene is instantiated,
  to load the saved data. It is only called if this is a re-loaded/restored memory,
  not when the scene is loaded during normal flow of story.
  > It is the reverse of `_pack` in a sense.

+ `func _try_grab_focus() -> bool`

  This is called when focus is being passed to a held scene (e.g. by a shortcut for accessibility).
  The method should return if it has consumed the focus or not.
  > Intro script tries to focus on `nav_focal_point` node if it is not null.

+ `func _leaving() -> void`

  When a new scene is requested to be loaded, the Play module will notify currently held scene
  that we are about to leave this scene for another.
  This is designed chiefly for narrative and artistic purposes.
  For clean-ups, it may be better to rely on Godot built-in notifications.
  > Intro script fades out all the jukeboxes listed in `audio_deactivate_on_leaving`
  > by switching to their empty/silence ensemble if any, or else setting them inactive.


At the end, we highly encourage you to study Bow demo game's [Intro](./special-scenes#intro) scene
and its respective reusable script (`res://scenes/scripts/intro.gd`) to see how communications
discussed in this wiki page might look like in action, specially if you are
planning to create game-play scenes with different behaviors.


<p style="display: inline-block; margin-top: 2em; padding: 1em; border: 0.1em solid gray;">
Next suggested read:<br/>
<a href="./copyright-and-licenses">Copyright & Licenses</a>
🡢 To serve and protect!
</p>


<!-- References -->
[Arrow]: https://github.com/mhgolkar/Arrow
[Godot]: https://godotengine.org/
[arrow-wiki-marker]: https://github.com/mhgolkar/Arrow/wiki/marker
