
One way to look at [Bow] is to focus on its relationship with [Arrow].
Arrow is our free open-source tool to design and develop interactive narrative.
Of course one of the most popular and wide-spread mediums of interactive narrative is video game.
Storytelling video game genres such as interactive fiction, adventures in general and visual novels are very good examples.
But even in more action oriented games, there might be moments of cinematic storytelling, conversations, etc. that need to be designed systematically.

Arrow has a handy little console to run and debug your designed stories inside its editor.
It supports quick export for single-file playable [HTML][arrow-html-js-runtime] documents as well,
which are useful for sharing, testing, and prototyping.

Bow opens a whole new horizon when it comes to narrative design and working with Arrow.
It somehow completes the environment or production chain, by introducing a game development framework.
Even one step further, it provides (or is) a demo game, showcasing how you can use that framework.

We have already had [an overview](./project-overview) to Bow and its components.
In this chapter, we focus more on the relationship between Bow and Arrow, how documents created by Arrow are played by Bow,
and how you can control the SDK's (your game's) behavior from `.arrow` documents.


## Chapters

As we've already mentioned in the overview page of this wiki ([Anatomy of a Bow](./project-overview)),
Bow requires a `documents_directory` (by default `res://chapters/arrow`) where `.arrow` narrative documents are stored,
a `listing_file` (by default `res://chapters/arrow/.arrow.project`) which includes some mapping and meta data about those documents,
and of course a bunch of configurations such as the `entry_...` chapter, node and slot of the story,
to be able to load content on demand, when your player is interacting with the narrative/game.

These parameters, including the documents/chapters directory are exported properties on the Bow runtime node (of the main scene) with preset from project settings.
The directory is identical to an Arrow working directory, and so is the listing file, making the development environment quite clean and the integration very easy.

```
  │
  ├─ chapters
  │ ├── arrow (identical to an Arrow working directory)
  │ │  ├── .arrow.config (per developer, ignore in vcs)
  │ │  ├── .arrow.project (the listing file)
  │ │  ├── home.arrow
  │ │  ├── intro.arrow
  │ │  └── ... (the rest of chapters)
  │ └── ... (complementary data such as i18n)
  │
```

> Tip!  
> You can change Arrow working directory to your Bow's chapters/documents directory, from Arrow editor's preferences menu.
> It is possible to switch between multiple configurations (each having a different work directory)
> by passing `--config-dir` CLI argument when running the editor (~ `./arrow --config-dir "{documents-directory-path}"`).
> You may also want to ignore `.arrow.config` from your VCS (e.g. git) as it is developer dependent.

If you are familiar with Arrow, you already know that the concept of chapters comes from the [distributed resource IDs][arrow-distributed-ids]
supported by Arrow, in which Arrow considers each `.arrow` document to be an independent chapter developed by one or more authors,
so it can produce unique resource IDs without collisions, when multiple developers work on the same document.
Each document has its own scenes, macros, variables and more. Of course some of these resources can be [shared globals][arrow-shared-globals] if you desire. 

For more information, refer to [Arrow] project's documentation (wiki).


## To Run

### Beginning

Bow runtime is added as a custom node (provided by an addon of the same name) to the game's scene tree.
When your game calls `begin` method on that node to start the story, the runtime reads the `listing_file` and parses it to figure out where each `.arrow` file is.
It uses `documents_dir` as their parent directory, and other properties such as `filename` and chapter-IDs from the `listing_file` to create a file map called `chapters_list`.
The chapters list is then cached for the future maneuvers of the runtime, e.g. when you send the player from a scene in a chapter, to another one in another chapter.

From the players point of view, all the process is done automatically in the background.
You just need to provide the files and basic parameters, similar to what is already done in the SDK/demo.

Next step of a beginning call, that is also taken by Bow under the hood, is to start playing the narrative from `entry_...` chapter, node and slot.
Just like the Arrow's console, Bow initializes all the variables and characters in a state object (known by their UID), and starts from an entry point in the Arrow node tree.
You can change the `entry_...` point using the Bow runtime node's exported properties. Default values suggest that Bow should start playing the narrative
from the first chapter (with `0` UID` in the listing file) and of course from its main *Entry* node.

All the next steps are defined by the Arrow document. That is the narrative of course!
If the next Arrow node is a *Content* node, a content node will be played, if its a *Dialog* node, a dialog node and so on.

### Moving Forward

There are different kinds of resources in Arrow. Most of them, including nodes (such as dialogs, contents, conditionals and more),
also scenes and macros, are static. They never change during the game, but instruct how the game should change from a point to another.
From these resources aspect, the runtime should only know what is or should be the next node to play and each node instructs the possible future(s).

An *Interaction* node for example, tells the runtime that few possible future actions (as different lines of choices) should be displayed to the player,
and when player decides on one of them, the story should branch accordingly to another next node (defined by each choice), to fullfil interactivity and non-linearity of the narrative.

Another group of resources including variables and character(-tags) are dynamic. These resources can change at any moment during the play.
Value of the variables can get updated. Characters can have new tags or their tags getting updated or removed.
Bow handles these resources by tracking them in its `state` object/property.

> Note!  
> Dynamic resources of an Arrow document are initialized the first time the chapter is loaded. They are not reset (or re-initialized) when a chapter redefines them.
> They are known to Bow by their unique ID. This means if you want to [shared][arrow-shared-globals] them between your chapters as globals,
> they are better to be defined within all the chapters with the same IDs. This would need manually tinkering with the `.arrow` files.
> Our demo game has the first scene of `home.arrow` document initializing the globals (e.g. `hero_stamina` variable and `Hero` character).
> The other chapters (namely `intro.arrow`) simply need to have them redefined with the same IDs to access them.
> Always remember that the values are global, initialized only once and possibly edited at any time during the game.

Playing Arrow nodes in their instructed branching order, as well as keeping state of dynamic resources, is exactly what Bow runtime is designed to do.
It meets an Arrow node (starting with an entry node), interprets it as an `Instruction` set, and behaves according to it to go the next one and/or show a certain behavior.
An instruction may be a command to `OPEN` another chapter, `FORWARD` to another node, `MANAGE` state (e.g. add, remove or update state of dynamic resources), and more.

All of these interactions defined within Arrow documents are handled under the hood. You don't need to worry about them.
One tricky instruction that you should care about though, is `PRINT`, which is handled by collaboration of different parts of the SDK for you.

A print command includes corresponding view `Element`s such as *`Article`*, *`Line`* or *`Prompt`*.
These element encapsulate what you need, to render and display content, or feed back new instruction to the runtime in order to push the story and state forward.

For example, when an Arrow node like *Dialog* is met by the interpreter/runtime, it creates an advance multi-level instruction set.
The set includes a command to *print* a bunch of *lines*, where each line carries an embedded instruction set, to change the view,
and *forward* to another next node, hence creating a branching instruction.

Again the good news is that every thing happens under the hood.

Bow first converts such nodes to branching instructions and then keeps them as elements in a `queue`.
Next signals the wrapping world that something's up. Here the *Console* part of the SDK (demo game) plays its role.
Console takes elements from the queue, converts them to Godot control elements (with help of each element's `to_view` method)
and appends the result as the interactive controls to its display node.
Now players can see them and choose the right dialog line (represented as a button).
Those controls have embedded functionalities that feed the users' decisions back to the Bow instance, which in turn pushes story to another node.
That another node again means another instruction set and the cycle goes on.

> Console also fetches voices for each content (known to it thanks to the element's metadata and default structure of game assets),
> or tries to play them using text-to-speech (screen reader) if no voice file is provider for a piece of content (e.g. a dialog line)
> and if the respective accessibility preference is enabled.
> > We talk about how voices are handled with more details in [Voices & Screen Reader](./voice-and-tts) page of this wiki.

If you're happy with what you get by default, you don't need to care about any of these procedures.
Let's say you're developing another cinematic visual novel, that is in the same genre as the Bow demo/wrapping game.
Just develop your narrative with Arrow and your game-play scenes (animations) with Godot making sure to place your assets in the right directories.
The stuff under the hood are expected to do their job with little to no modification.
But if you like to change anything in this process, it is highly recommended to study the source code,
specially the files `res:://addons/bow/bow.gd` and `res://internals/scripts/console.gd` as well as the`main.tscn` for a deeper insight.
The code is well documented with details far out of the scope of this wiki.


## Hooking into the Game World

Checking out the Bow's sample chapters, you'll find some *Marker* nodes with specially formatted labels looking like
`![intro]` (in `initializer` scene of `home.arrow` document) or `*[transition]` (in `01. Wanderer in the Wind` scene of `intro.arrow`).
These special markers are called ***Hook Markers***.

Unlike normal markers that are designed simply to log or label something on an Arrow document's grid and have no real narrative effect during play;
Hook Markers' labels are interpreted by Bow as procedural/behavioral control calls with `method[parameters|...]` format.

When a Marker node with specially formatted label is met by the runtime/interpreter, it is converted to an element called *`Hook`*
and is queued to be picked up by the Console. When console is reading the queue, it processes each Hook as a possible method call to be propagated.

Any node in your scene can react to these propagated calls. Some built-in nodes actually do that by default.

In the examples mentioned above, asterisk (`*`) is a shorthand for `animate` and exclamation mark (`!`) stands for `load`,
therefore `![intro]` is equal to `load[intro]` and `*[transition]` is the same as `animate[transition]`.
These are captured by console as calls to `Play.load_scene(filename)` and propagated `_hook_animate` calls
which can be captured by game-play scenes such as the `intro.gd` script attached to `intro.tscn`.
Another internally handled shorthand is `&` standing for `chapter` mapped to `Console.chapter(id_or_title, entry:int=-1)`.

Entry and Jump Arrow nodes also create `_hook_entry|jump` with their data passed as parameters,
which target quite niche customization cases (e.g. fancy popup to notify a user on a jump).
You don't need to be worried about them as the entries and jumps are handled by the runtime automatically.

> Study console's `_process_block` function and related code if you're looking for more technical information.

Marker Hooks are very important, because they allow developers to tell Bow runtime or SDK (the game) to activate certain behaviors,
without going to all the headaches of creating, parsing and handling new custom Arrow nodes.
You only need to implement the functionality you want as a handler somewhere inside your game code,
and then hook to it from your Arrow narrative. Call propagation does the rest.
In fact, all the chapter switches and cinematic event triggers are handled in the demo game using such hooks.

We explore practical uses of hooks and other related concepts (bridges, tc.) in the other pages of this wiki,
including [Animating the World](./visuals-and-animation) and [Bridges, Hooks, and more](./internal-communications).


<p style="display: inline-block; margin-top: 2em; padding: 1em; border: 0.1em solid gray;">
Next suggested read:<br/>
<a href="./internationalization">Internationalization</a>
🡢 How to develop for international audience
</p>


<!-- References -->
[Bow]: https://github.com/mhgolkar/Bow
[Arrow]: https://github.com/mhgolkar/Arrow
[arrow-html-js-runtime]: https://github.com/mhgolkar/Arrow/tree/main/runtimes/html-js
[arrow-distributed-ids]: https://github.com/mhgolkar/Arrow/wiki/project-organization#distributed-unique-resource-identifiers
[arrow-shared-globals]: https://github.com/mhgolkar/Arrow/wiki/project-organization#sharing-resources
