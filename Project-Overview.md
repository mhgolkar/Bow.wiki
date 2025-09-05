
Let's take a quick look at the parts creating Bow the SDK.

When we talk about Bow as the SDK (i.e. Software/Game Development Kit), we are referring to the topmost level of the project [repository](Bow),
which is the sample game wrapping all the Bow components, including Bow runtime, and showcasing a common scenario to use them.
In other words, instead of creating multiple individual parts and publishing them as a collection, we've made the kit
as a coherent little game that bundles/wraps all the parts and demonstrate a practical way to use them together.

This document is a brief overview about such parts, and how they are connected.
Some of the components and internal procedures that need more explanations,
are discussed with details in other pages of the wiki.


## Project Structure & Infrastructures

Let's start with the most fundamental parts of Bow SDK's files tree.

### Addons

The first directory is `addons`.
This directory includes few [Godot plugins][godot-plugins], developed specially for Bow.

```
  .
  ├─ addons
  │ ├── bow
  │ ├── extensions
  │ └── jukebox
```

Each of these plugins adds one or multiple custom nodes to the Godot engine for your project.

The [extensions][bow-extensions] addon provides a collection of enhanced UI/Control nodes such as
`ButtonExt`, `ItemListExt`, `LineEditExt`, and more, designed first and foremost to provide a clean and dry way
to add advance UI functionalities to the Bow-SDK (parent project), specially for better accessibility.

A custom [`Jukebox`][bow-jukebox] node extending Godot's `AudioStreamPlayer` is also provided by the other plugin
to help developers add adaptive music or layered soundscapes to their games easily.

These custom nodes are documented and accessible like any built-in Godot nodes.
So make sure to check them out in the Godot editor's documentation facilities.

> Tip!  
> Although designed and developed specially for Bow, all these nodes are pretty much independent from the project.
> For example you can copy the [jukebox][bow-jukebox] addon to any other project and have a nice vertical sound mixer in your game.

Here the most essential plugin is [`Bow`][bow-runtime] custom node, which provides the *core runtime* or the player of the narrative.
Let's discuss this part a little further.

### Runtime

Probably the most important part of this project, the core of the reactor,
[bow-runtime], is bundled with the wrapping demo game (SDK) as an independent addon.

In a short description, it is an interpreter for [Arrow] narrative projects, written in [Godot]'s native language GDScript.

Bow runtime is like Arrow's console core enhanced and isolated in an independent class.
It tracks the state of narrative (including current values for the variables and character tags),
handles chapter data loading on demand, maneuvering and jumping through scenes and different chapters,
and creates playable views, or interactive Godot control nodes, from your narrative's Arrow nodes.

Bow accept a `documents_directory` (by default `res://chapters/arrow`) where `.arrow` narrative documents are stored,
a `listing_file` (by default `res://chapters/arrow/.arrow.project`) which includes some mapping and meta data about those documents,
and of course a bunch of configurations such as the `entry_...` chapter, node and slot of the story,
to be able to load content on demand, when your player is moving around the game's narrative.

The runtime is independent and pretty much isolated from the rest of the game.
It communicates with the outside world through Godot signals.
The module that prints the content is actually our [Console](#console), a listener to the runtime's whispers.

### Chapters & Assets

Chapters directory includes our narrative design assets (story text files)
and their supplementary data such as translations and project metadata.

```
  │
  ├─ chapters
  │ ├── arrow
  │ │  └── ... (an Arrow working directory)
  │ └── i18n
  │    └── ... (dot csv files exported from Arrow editor)
  │
```

> Tip!  
> You might have already figured out that structure of the runtime's `documents_directory` (`res://chapters/arrow`)
> is identical to an [Arrow] working directory, dedicated to one individual project.
> This means you can change Arrow preferences to use that directory, and have your narrative updated on both sides with no hassle.
> Refer to [Arrow]'s documentation for more information.

Another sub-directory of the `res://chapters`, `i18n`, includes translation assets, that are also exported using Arrow editor.
These are *Tab-separated* CSV files that map content of any particular Arrow node known with a unique key (of `UID-NodeKind-Parameter[Index]` format)
to its original (or enhanced original) value as the first column next to the key and of course translation columns in the other supported languages.
Godot editor will (re-)import these files automatically on each edit. You *don't* need to add them to the translation server.
Bow does that for you on run. Just remember that they should be, and are by default, [imported][godot-importing-translations] with `Tab` as the `Delimiter`.

Other game-play assets, are placed in their own branch of directories under `res:://assets`.
Those are mainly audio-visual assets and some other embedded data (such as boring legal stuff).

```
  │
  ├─ assets
  │ ├── audio
  │ │  ├── musics
  │ │  │  └── (track)
  │ │  │     └── ... (music layers/segments files)
  │ │  ├── sound_effects
  │ │  │  └── (category)
  │ │  │     └── ... (sfx files)
  │ │  └── voices
  │ │     └── (language)
  │ │        └── (scene)
  │ │           └── ... (voice files)
  │ ├── visual
  │ │  ├── (scene)
  │ │  │  └── (sequence > plan)
  │ │  │     └── ... (visual files)
  │ │  └── ... (project-wide visuals)
  │ └── ... (embedded info files)
  │
```

Assets directory's structure is pretty much self-explanatory.
Files are there placed under their purpose or category, and their position in the game (i.e. which scene).

Unlike `chapters` that are handled by Bow runtime almost automatically, `assets` are what you use in the game-play `scenes` directly.
These are sprites, sound-effects, musics, and more. The only exceptions are `voices` which will be loaded and handled again quite automatically by the [Console](#console).

### Scenes

If you open Bow SDK in Godot editor, you'll see the project's Main scene (`res://main.tscn`) hosting a quite large tree of nodes.
This scene includes the core UI parts, without being divided into sub-scenes. Every infrastructure node is there as well.
You probably don't want to edit this scene, if you're happy with the genre and how the game looks and behaves.
On the other hand, if you want to create a different game with different mechanics and only need the core parts,
this tree is going to be an important playground to your dev team.

> We discuss about the main scene and internals hosted by it later.

If you are planing to create another cinematic visual novel, you probably only need to focus on the game's narrative and audio-visual assets
mostly located inside `chapters` and `assets` directories, and of course `scenes` directory hosting Godot dot-tscn files for the cinematic part!

```
  │
  ├─ scenes
  │ ├── scripts
  │ ├── shaders
  │ ├── translations
  │ └── ... (dot-tscn files)
  │
```

This section of the tree categorizes the files by their type, allowing a clean structure
when you need to share files such as shaders between multiple scenes.

> Three demo scenes included in the SDK are `home`, `intro` and `inventory`.
> These [Special Scenes](./special-scenes) are discussed in their own dedicated wiki page.

Few internal components (explained bellow) work together to load scenes on demand
and in sync to the narrative chapters thanks to the runtime [bridges and hooks](./internal-communications).
But the content which is the creative artistic part is all up to you.
Note also that the scene translations are not translations for the story text (i18n) but for the texts used in the dot-tscn files
therefore unlike the i18n files mentioned above, they should be [added to the translations][godot-internationalizing] of the project via Godot editor.

### Internals

Last but not least, there are `internals`!
Internals handle a lot of what will consist your game's code.
These parts are the ones printing interactive elements of the narrative story signalled by the runtime,
loading cinematic scenes when needed, managing user preferences, saving and restoring games, and more.

Contents of the internals directory, categorized by type/purpose in the following scheme,
are the main assets that build and control the lower-level parts of your game, from user interface to the console.
These are independent mostly from the artistic side of the game-play, so are separated from assets, chapters and scenes.

```
  │
  ├─ internals
  │ ├── fonts
  │ ├── media
  │ ├── scripts
  │ ├── themes
  │ └── translations
  │
```

These resources live in a world between core essential (somehow abstract) components such as [runtime](#runtime),
and the body of your game which would be [chapters & assets](#chapters--assets), as well as (game-play) [scenes](#scenes).

If you take a look at the `internals/scripts/` subdirectory for example,
you'll find the main scripts handling essential functionalities of the game.
Here are a brief look at each script:

+ `autoload`  
  This script provides autoload global functionalities, mainly patch loading procedures.
  It will be enabled via a Node automatically created and appended as the first child of the root.
  > This and any other autoload global resource are appended before the main scene nodes,
  > naturally pushing the Main node of the main scene tree to be the second (index 1) child or further.

+ `console`  
  Console is probably the most interesting script of the internals.
  It is users' terminal to the stroy world! It prints story bits signalled from the Bow runtime,
  which in turn can feed back user interactions to the runtime. A process that pushes story forward interactively.
  > Console does a lot, from playing voices on demand (e.g. voice-acted dialogs), to inspecting game-state in development/debug mode.
  > We will talk about console and its role in more details as we go further and deeper in this wiki.

+ `interface`  
  Interface is where we keep functionalities regarding the UI physical behavior, such as the menu toggles, sidebar drawer and more.
  It may not seem interesting, but you will need to manipulate it if you plan to change the way your game's UI works.

+ `memory`  
  Game save and restore mechanisms are distributed here and there in the code.
  Thats a nice way of handling such a complex task by delegating each part of the job to the most relevant actor.
  For example, the scene loader knows what game-play scene is currently loaded,
  and the scene itself knows what are the game-play states (of sounds, animations, etc.).
  Meanwhile the runtime has the lower-level state (such as the Arrow variables and character tags).
  Each core component would play its role to track what it knows best and restore them when required.
  The actor that collects, saves, lists, previews, restores, and redistributes information from or to other components is this Memory script.
  It mostly communicates with them through `pack` and `unpack` methods or those methods named alike.

+ `play`  
  The most fundamental role of Play script is to load game-play [scenes](#scenes) on demand and to keep track of them.
  It takes care of that, when you jump from a scene to another by the demands of your story/narrative (defined in Arrow chapters),
  and when you are saving or restoring a game moment.

+ `preferences`  
  Most of the parameters that control how a Bow game would look, feel and behave,
  from accessibility settings to the audio visual ones, such as color correction factors, voice clarity and loudness, and even UI font-size,
  can be configured by the end user/player. All user preferences effect the game immediately, when user applies a change.
  Preferences script keeps track of all such parameters, also saving and restoring them, while communicating with other components concerning those parameters.
  It signals and propagates every change to all other nodes in the game. These are nodes that should know what to do with those preferences.
  For example Bow (runtime) passes content moderation flags to the Arrow chapters as tags of a character called `_restricted` on each preference change,
  which can be used there to conditionally filter out some unorthodox story parts or what users may prefer not to experience by their own choice.
  There are also methods allowing nodes to fetch or change preferences in communication with the central holder.

+ `utilities`  
  Here we collect those facilities that every game-play scene may use.
  For example `Utilities.Memory.pack_bunch` static method and its `unpack_bunch` counterpart (used by `scenes/intro`)
  help facilitate the process of tracking and rearranging many dynamic nodes in a cinematic scene when saving and restoring a game moment.

These are the most essentials components of a narrative game, infrastructure and foundation on which you'll build your own creative work.
Keep reading this wiki to know how your game can communicate with this underlying world, and how you can make the most out of Bow SDK.


## Project Settings

Before finishing this quite long chapter, let's take a look at how developer-level settings of the game are managed.

By developer-level settings, we mean both the preset/default user preferences,
and the configurations that are set fixed at development time for lower level behaviors.

Many scripts consisting Bow, including [`scenes/scripts`](#scenes) (game-play boilerplate) and [`internals/scripts`](#internals),
are designed to be attached to their respective game-play Godot nodes (e.g. their UI/control side in the `main.tscn` scene tree),
and expose their important factors effecting their behaviors as [exported properties][godot-exported-properties],
which can naturally be edited in the Godot [node inspector][godot-node-inspector].
Many of these would allow their underlying parameters to be set/overridden by user preferences.
There are some other parameters as well, which are not exported, but bound directly to the user preferences.

Anyway, most of these parameters (excluding very low-level constants) have their preset values read from [Project Settings][godot-project-settings] singleton.
Those presets can be changed via Godot editor's Project Settings manager tool.

> Tip!  
> You can access Godot editor's *Project Settings* manager from *`[Menubar] Project > Project Settings...`*.
> Next enable the `Advance Settings` (toggle button) from the `General` tab (first one) and scroll the preferences tree to find `Bow` section.
> All the Bow preferences (presets and low-level settings) are there.

> Note!  
> User preferences (saved on each exit by default in `user://bow.preferences` file) would override your presets on a game run.
> To apply new presets, you may reset user preferences (using `F12` or from in-game Preferences side-menu)
> or delete that particular preferences file.

---

In this chapter we skimmed over main components of Bow SDK, chiefly to know where things are and what are their roles.
There are still a lot to talk about when it comes to how the things work and communicate with each other.
Make sure to continue reading the wiki for more information and hands-on guides.


<p style="display: inline-block; margin-top: 2em; padding: 1em; border: 0.1em solid gray;">
Next suggested read:<br/>
<a href="./bow-arrow-interactions">Bow & Arrow</a>
🡢 Arrow files handling, hooks and interactions
</p>


<!-- References -->
[Bow]: https://github.com/mhgolkar/Bow
[Arrow]: https://github.com/mhgolkar/Arrow
[Godot]: https://godotengine.org/
[godot-plugins]: https://docs.godotengine.org/en/stable/tutorials/plugins/editor/making_plugins.html
[bow-extensions]: https://github.com/mhgolkar/Bow/tree/main/addons/extensions
[bow-jukebox]: https://github.com/mhgolkar/Bow/tree/main/addons/jukebox
[bow-runtime]: https://github.com/mhgolkar/Bow/tree/main/addons/bow
[godot-importing-translations]: https://docs.godotengine.org/en/stable/tutorials/assets_pipeline/importing_translations.html
[godot-internationalizing]: https://docs.godotengine.org/en/stable/tutorials/i18n/internationalizing_games.html
[godot-node-inspector]: https://docs.godotengine.org/en/stable/tutorials/editor/inspector_dock.html
[godot-exported-properties]: https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/gdscript_exports.html
[godot-project-settings]: https://docs.godotengine.org/en/stable/classes/class_projectsettings.html
