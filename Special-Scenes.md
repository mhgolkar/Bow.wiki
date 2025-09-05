
We have briefly talked about game-play scenes in the [project overview](./project-overview#scenes) wiki page.
Compared to an internal scene like the Main app/root scene (`res://main.tscn`) that are designed to be generic,
reusable in different games and mostly infrastructural, game-play scenes are the ones that your audience will get
as the story, game or narrative world.

Aside from the audio-visual assets (located in `res://assets`), everything about these scenes are
placed in their own dedicated (sub-)directories, to be tidily organized and easily found:

```
  │
  ├─ scenes
  │ ├── scripts
  │ ├── shaders
  │ ├── translations
  │ └── ... (dot-tscn files)
  │
```

Every scene developed for the SDK's engine [Godot] (v4) is a valid Bow scene.
Bow's play module (`res:://internals/scripts/play`) is capable of loading them into the view.
You only need to call `load_scene` method with the proper data.

> By loading into the view, we mean replacing the first and only child of the view holder node.
> The holder can be found in the Main scene tree under `Main/Screen/Play/Viewport/Center/Ratio/Holder`.

Thanks to the [internal communications](./internal-communications), specially Marker Hooks,
you can load any Godot/Bow scene into the view from Arrow docs/chapters as well.
You only need to create a Marker (Hook) labeled as `![scene_file_name]` (without extension).

> If you look at `home.arrow` chapter for example, which is our actual entry point for a fresh run,
> you'll find it using a Marker Hook labeled `![intro]`  to switch to the first story scene `res://scenes/intro.tscn`.

Of course loading a scene is not all you need for an engaging user experience.
You may [integrate](./visuals-and-animation#integration) audio, visual and text worlds of your game,
and let players interact with these worlds through UI/control interactions, that is our console, and more.

In this wiki page, we view over Bow SDK's demo game-play scenes,
studying their purpose and behavior, to see how these model scenes can help us create Bow games easier.


## The Special Three

### Home

Home scene (`res://scenes/home.tscn`) is already in the view as a pre-loaded node of the Main scene.
It is in fact a landing page composed of a main menu to allow users play from beginning or resume their run.

> For other actions and menus such as preferences, memories (saved games), etc.
> we go for an uncommon approach, which is to have them on the sidebar, and let them be accessible mid-game.

The scene's attached script (`res://scenes/script/home.gd`) is mostly a connector.
Each of main menu buttons is connected to an internal module's method that handles the real job.
Namely, it is the internal module Memory (`res://internals/scripts/memory`) that provides
infrastructural `new_game`, `resume` and `graceful_quit` functionalities.

> Resume button is only enabled if there is any saved game, checked with the internal Memory module.

On a `Memory.resume` call, just like manually restoring a saved game from the memories side panel/menu,
Memory module reads respective data from user's storage, and asks the runtime and other [internals](./project-overview#internals)
to `unpack` their share of the game, to fully re-create the moment, including audio-visuals, interactive text, runtime state, etc.

In case of `Memory.new_game`, called when main menu's New Game button is pressed, a chain of events is triggered:
+ Memory module asks Console module to clean up. It is necessary because you can start a `new_game` any time during a game.
+ Next it calls `Bow.begin` on the runtime. The runtime goes through multiple steps to (re-)initialize the chapters list,
find the first/beginning chapter and instruct itself to OPEN the chapter and FORWARD to the proper entry node.
+ Our first/beginning chapter is set to be `res://chapters/arrow/home.arrow`, with default entry point.
It is therefore loaded, played from the chapter's entry, interpreted, and queued to be displayed as view by the Console.
+ Because first content node (saying hello) is skipped, we go right to the Marker Hook labeled `![intro]`.
+ That hook is converted to a `load_scene` call on the Play module (`res://internals/scripts/play`)
which loads `res://scenes/intro.tscn`, our next special scene, into the view.

### Intro

Intro scene is by far more complex, both in terms of media (`res://scenes/intro.tscn`) and
its internal systems defined in the attached script (`res://scenes/script/intro.gd`).

From media point of view, there are sequences of animation and musical ensembles, representing, synced and
integrated with their respective Arrow scenes and events, in the chapter document (`res://chapters/arrow/intro.arrow`).
[The way things work](./home#the-way-things-work) is discussed with more details in other wiki pages,
and is better to be studied by checking out the scene itself in Godot editor;
so let's focus here mostly on the script side.

When a scene (as in Godot `.tscn`) is loaded (maybe using a `![]` hook), we still need interactive text, to continue our game.
There are many ways to tell Bow runtime where to find the rest of content or how to continue with the story;
but we have a convention to keep things much cleaner and easier:  
Generally, every Godot/Bow scene may have an Arrow chapter counterpart (probably with the same name).
When a scene file is loaded into the view, it tells Bow runtime to open and play that counterpart chapter as well.
Because this is a game-play behavior that may not be always desired,
the task should be and is handled by the scene's attached scripts not the internals.
Intro scene's script, the attached `.gd` file, does that for us.

> Note:  
> Of course it is on fresh loads only, because on the `unpack`ed saved games, we already have the state of story.

Intro scene's attached script, is much more than a simple story runner though!
It is designed with *Flexibility & Reusability* as its priorities, to be not only the scene's script,
but also potentially *any scene's script*!

Intro script is developed as an extending script where each one of the functionalities is controlled by exported properties.
For example, it does not play "intro" chapter (with hardcoded value), instead it plays a document named by `entry_chapter`
exported property, and from its `entry_node` value by default `-1` meaning the document's active entry node.

This design means not only you can duplicate the `.gd` script file as a boilerplate and change it as you want,
but you can actually *attach the very same `intro.gd` to any other `.tscn`'s root node*,
edit a few exported properties from Godot editor and get all the functionalities for free!
For almost any normal cinematic scene, you don't even need to clone the file or write a new one!
*Just re-use the intro's!*

Those behaviors we can get for free, thanks to reusability of `intro.gd`, include:

+ Packing and unpacking `persistent_properties` with defaults for convenience, on `persistent_nodes` (and their children recursively) to participate in the game save and restore process
+ Ability to lock/disable saving process (`persistent_save_prevention` by default `false`) in case the scene should be non-savable
+ Initializing narrative for an `entry_chapter` from an `entry_node` as mentioned above
+ Auto playing an `animation_warmup`
+ Automatically capturing animation hooks (`*[]`) for known `animation_players`
+ Auto-locking save process while playing any of a set of known players (`animation_player_locking`) or all `animation_players` if `animation_player_locking_all` (default `true`) is set
+ Handling mood animations for a list of known `mood_trees` with support for default `mood_neutral` (`Idle`) and custom  `mood_level_naming` convention and more
+ Helping with (auto-) focus management system by optionally suggesting a `nav_focal_point`
+ Handling `audio_persistent` data on game save and restore
+ Automatically deactivating jukeboxes when leaving the scene for smoother transitions (`audio_deactivate_on_leaving`).

and more.

We recommend to study the script (`intro.gd`) itself for more information, as it is thoroughly documented and is quite easy to read.

### Inventory

Last but not least, there are inventory scene and its script.
This scene exists in a world between home and intro. It is not designed to be re-attachable (unlike intro) as an extending script,
but allows re-use, as in to add a simple inventory to your game, by just editing its node tree and very little to no change in the script.

Inventory scene script is actually a reactive handler.
When runtime state of the game changes, including values of the variables or tags of the characters,
the script tries to reactively update view properties on its own scene tree (its child nodes)!

It listens to the running Bow runtime instance and internals of the SDK for any signal that conveys a change in the state.
When such a signal (e.g. on restoring a game or updating Bow stat) is received,
it fetches the state freshly from the runtime, and then for each variable or character tag goes through a curious routine:
+ If a child node of the inventory scene tree is named after the variable or the tag (as in `Character[Tag]`)
the visibility of the node will change respectively based on the value being not false-like (i.e. not blank, zero or false).
+ If the node has `+property` tag(s) in its name, the named properties (separated by plus signs) will be updated to the variable's current value or the parsed tag value.

With this simple reactivity system, you can define informational inventory quite easily.
If you need more custom logic, feel free to edit the `inventory.gd` script as you wish and make it work for you.
> For example one way to customize, is to use (image-) buttons as inventory items and call a special method, when one is visible and pressed.

For more information make sure to study the script file as well.

> Note:  
> Inventory is considered a game-play scene because developers are most-likely going to change it for every particular game.
> But it is not a scene to be loaded, although nothing can stop you from that!
> Instead it is embedded as a guest on top of the console side-panel, which means player's can access it all through the game.
> Feel free to go with any other approach, that works for your game best.
> Just remember that you can still keep the `inventory.gd` script with little or no change, to have a simple reactive system.


<p style="display: inline-block; margin-top: 2em; padding: 1em; border: 0.1em solid gray;">
Next suggested read:<br/>
<a href="./internal-communications">Bridges, Hooks, and more</a>
🡢 On the internal communications
</p>


<!-- References -->
[Godot]: https://godotengine.org/
