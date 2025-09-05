
[Godot], has a very interesting approach towards animation. Almost everything there can be animated.
It lets you animate visuals (such as sprites, atlases, etc.), audio-players, and even class parameters and method calls.
It has support for different animation techniques, blending and management systems and intuitive UI for editors.
[Bow] completely relies on that standard toolbox of its engine, which is a pretty capable wheel not to be re-invented.

The engine has well-written guide to its [animation][godot-animation] toolbox. It would be redundant to repeat all that here.
Instead we discuss how Bow works as an interactive integration between chapters of [Arrow] story, and Godot's animated audio/visual world.


## Visual World

We have briefly talked about [Bow & Arrow](./bow-arrow-interactions) interactions to load and play text side of the story,
how to make that story accessible with [Voices & Screen Reader](./voice-and-tts), and
how to enrich the user experience with a [A Lively Soundscape](./music-and-sfx).
It is time to talk about visual aspects of a Bow game's cinematic experience.

Just like soundscape of your game or its audible world, the visual world of your game needs to be designed and developed
as or within [game-play scenes](./project-overview#scenes). The work starts with getting your visuals ready
and setting them up in a coherent Godot [scene][godot-scene] to later be animated.

### Asset Management

Managing visual assets, that is the conventions and protocols you put in place to save and track every asset's source file and exported/used resource file,
as well as your version control strategy (for sometimes very large source files, etc.), depends highly on formats of your files and scale of your project.
Bow SDK is a small scale game, serving as a wrapper and a minimal demo; so everything is kept light,
under the same file tree (regardless of being source or exported) and in a simple git repository.

For the demo game, we keep game-play visual asset files under `res://assets/visual` directory.
Visual assets that are considered project-wide files, i.e. files used here and there, shared between multiple scenes,
or low-level yet not internal graphics such as boot-splash image, are kept in the root of the directory.
Assets that are scene-specific are though grouped in their own sub-directories.
Files for the simple (single-level) scenes such as Home and Inventory, are kept at the root of the scene sub-directories;
but for more complex scenes, we may have more nested directories to keep the files organized and easier to find.

```
  │
  ├─ assets
  │ ├── visual
  │    ├── [.source]
  │    ├── (scene)
  │    │  └── (sequence > plan)
  │    │     └── ... (visual files)
  │    └── ... (project-wide visuals)
  │
```

These are exported assets or resources imported into the game-play scenes.
Most of the times, there are source files such as open-layer drawings, vector graphics, etc.
We keep them under `res://assets/visual/.source` directory with a `.gdignore` file to hide them from Godot editor
(so to not to be imported needlessly) while being tracked by our version control system (~ git).

This structure suits our demo game well enough.
You go with any strategy that works for your project best.
While it works with Godot, it works with Bow.

### Responsive Design

For some game developers, responsive design may not be a concept to care about that much. It is mostly considered a UI, app or web thing!
Most of 2D games are designed for one common screen size, then scaled to fit into other sizes probably with letterboxes or cropping to a safe area.
3D games are different, multiple screen resolutions are handled generally by their camera(s) adding more or less to the field of view within a safe limit.
There are other strategies as well. Godot has an article on [handling different screen sizes][godot-screen-size-handling].
You can go with any strategy that suits your game best.

Bow SDK/demo game, goes with a curious responsive design strategy, if we could call it that!
If you open the game in windowed mode you see that bow tries to scale the game-play scene to be contained and centered in the window,
while keeping the aspect ratio. Now if you open the `.tscn` scenes, you find another weird thing! The scenes are bigger than project viewport/window size!
The default viewport size is *2560:1440* which is highest common quality (WQHD) for the most popular display ratio *16:9*.
But the scenes are developed to be able to cover taller or wider common ratios as well, including *17:9*, *16:10*, *21:9*, *3:2*, and everything in between.
These decisions together creates an unorthodoxly responsive game, where the center rectangle of your game, a safe area, is always displayed
regardless of the display ratio a player has. It does not need letterboxes, you see more or less of the content depending on the display ratio, as if there was a camera.
You can also see the effect, the responsiveness, when you change width of the side-panel in fullscreen mode. The center of action stays at the center.
Add auto-hide option to it, and things get even more interesting!

> Tip!  
> If you set the side-panel to be in floating/hovering mode, it becomes transparent and goes over the game-play scene instead of pushing it aside.
> This allows users to see more on less wide screens if they prefer.

That decision is made, because it works best for kind of the cinematic visual novel that the Bow demo game is.
In this kind of games, you see a cinematic piece, then the rest of narrative as interactive text, then again some more animation.
It fundamentally differs from other games where you constantly control avatars and objects in the scene directly.

It comes with a caveat though! You need to design content that may never even be seen by some of your audience.
Is it worth the hassle? Is it a good decision? You know better what suits your game.
You can change the behavior by editing the Main scene's `./Screen/Play` node,
or simply not designing your scenes that big. because letterboxes would
cover any empty space for you even with the same configs
when there is no more content coverage by the scene.

> Caution!  
> If you decided to go with this somehow responsive design, remember that your animations should be ready for that too.
> You don't want a character standing in the air or with their feet on the letterbox, when the field of view is going to change.

### Assembling Scenes

Responsive or not, next is to put everything together.
Nothing really special is here about how Bow behaves. Everything that goes Godot here, goes Bow!

Our convention in Bow SDK (demo game) is to keep nodes organized first by their purpose/type, and then by their cinematic sequence/plan or sub-scene.

For example in the Intro scene, you can find all the audio-players under the same top-level `Audio` node,
and then grouped in nodes `Music`, `Ambience` and `SFx`. Deeper for music, there are tracks composed
of a parent loop and its nested layers of [Jukeboxes](./music-and-sfx#vertical-mixing-jukebox).

In a way, they structure reflects or follows the same logic that is used to organize respective resource files in the `res://assets/...` directories.

The visual layers are organized with a similar logic, as sequences, under grouping nodes such as `WandererInTheWind` and `CampfireInRuins`.

### Animations

As previously mentioned, animations in Bow are standard Godot animations. You may follow a few conventions here though
to take advantage of the [integration](#integration) capabilities of Bow (discussed below) easier.
This can be the case specially if you are going to make another cinematic visual novel,
which means you can re-use almost every script and boilerplate of the demo game.

Bow SDK/demo game supports two kinds of animation: **cinematic** and **mood**.

Cinematic animations are those played between sequences of events.
For example, a person enters the room meeting another character, that's a cinematic animation changing the setup of the scene.
Next we interact with the story through console and text (while almost nothing changes in the setup);
then in another animation the person leaves or we see an intermediate action or shot
before continuing with our interactive text again.

In our Bow demo game, cinematic animations are developed using normal `AnimationPlayer` nodes.
Godot animation player nodes can have a library of animations where each can be played over/after the other.
We use this feature to create sequences of animations for each sub-scene or setup.
For example, `WandererInTheWind` node-group of visuals (from Intro scene) hosts an animation player with the same name,
containing multiple animations creating a cinematic sequence for that setup:
`opening` where we have the (pseudo-) camera traveling and framing the characters in a long-shot,
`traveler` that cuts to the full-shot of the character *Traveler*,
`traveler_closer` that cuts to a medium-shot, and finally
`traveler_face_reveal` including the travelers head movement to reveal his face.

Mood animations are different. Arrow nodes that imply a character's expression, namely Dialog and Monolog
are capable of changing the respective character's representation in a Bow game scene.
In the example above, while we are interacting with console, a dialog line/choice that is expected to be expressed angrily by one of the characters,
can change face or pose of that character, without really changing the setup of the shot or scene or playing another animation sequence.

This feature makes scenes much more alive.
In the demo game mood animations are handled using very simple `AnimationTree` nodes named after their characters. 
You could have characters encapsulating their different poses as different animation trees with more complex state machines
to be able to re-use them in your setups whenever a mood hook pops up during the game.
Bow goes with a much more minimal approach, because we only used moods in one setup and didn't need to make them re-usable.

If you take a look again to the Intro scene, both characters `Hero` and `Traveler` under the `CampfireInRuins` setup,
have animation-tree nodes with their respective names, defining simple animations for their moods
such as `Idle`, `Confused`, `Sad`, `Excited`, `Hopeful` and more.

> You may have detected a naming convention here as well, where
> cinematic animations have descriptive (namespace looking) titles in lower_snake_case,
> and moods have simple short PascalCase names. This is just an arbitrary convention for Bow.

But how and when each animation is played?
That is a matter of [integrating](#integration) three worlds: audio, visual and interactive/story text.

### Integration

Three aspects of a Bow game, audio, visual and interactive/story text, should work together to create a coherent experience.

When it comes to audio, we have already discussed the processes from different points of view.
[Voices & Screen Reader](./voice-and-tts) represent your story text displayed in the console, automatically synced and almost for free.
Audio stream players, including Jukeboxes, can also be meticulously timed, synced and controlled using [audio playback tracks][godot-animation-audio-playback]
as part of Godot's standard [animation][godot-animation] toolbox, therefor being in complete harmony with your game's visual world while
creating a [A Lively Soundscape](./music-and-sfx). In fact this is how we keep our music in sync with story text and visual events in our demo game.

At the end of the day, everything comes down to the matter of syncing story/interactive text with animation tracks,
considering that each side of this formula syncs with an aspect of audio world in its own way.

Bow allows playing animations from Arrow chapters using *Marker Hooks*,
and another totally different kind of hooks automatically detected from *Mood Snippets/Tags*.

We have briefly talked about *Marker Hooks* under [Bow & Arrow](./bow-arrow-interactions#hooking-into-the-game-world) interactions wiki page.
They are Arrow *[Marker][arrow-wiki-marker]* nodes with specially formatted labels that are interpreted by Bow as being procedural/control calls.
Their labels resemble `method[parameters|...]` serialization of a function. Bow supports few shorthands including `*[animation_name]` as well.

When a `*[...]` marker hook is met, while playing an Arrow chapter, Bow converts it to a `_hook_animate` call
with the parameters inside the brackets and the color of the marker as the last of the arguments to be passed to the call,
and then propagates it to all the nodes in your scene tree from the Main (~ app root) node down to the game-play scene's children.

Next is your turn to grab that call and handle it as a meaningful action.
The `intro.gd` script that is attached to the `intro.tscn` game-play scene, is a highly re-usable set of conveniences.
It implements a handler for that propagated call too, which searches through a set of known `animation_players` (exported property),
finds an animation (from one of their libraries) having that name, and plays it.

For example, during the sequence `WandererInTheWind`, a marker with a label of `*[traveler_face_reveal]` means to play that particular animation.

Aforementioned handler can also accept a player limiter. If few of your animation players have animations with equal names,
you can pass the player node's name as the second parameter of the hook, to pinpoint the desired animation,
e.g. `*[opening|WandererInTheWind]` to play `opening` only if `WandererInTheWind` sequence has that.

Moods are even more handsome!
As pointed above, Arrow nodes that are conveying a character's expression, namely Dialog and Monolog
can include Mood snippets to tell Bow animation system to modify a character's representation on the screen.

Mood snippets are tags looking like `[Happy,2,true]` serializing the mood's kind, level and auto-reset properties inside brackets.
They are detected from beginning of a Dialog line or Monolog text. Bow ignores similar snippets if they are not at the beginning.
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

Console also keeps track of moods in the system, so it can create a reset/idle hook when character is reappearing, after an auto-reset mood.
To reset the character's previous mood, console propagates a `_hook_mood` with all default arguments including blank mood kind.

> Note:
> As a convention, empty (or invalid) mood kinds can be and are interpreted as a call to reset to *Idle*.
> That means a simple `[]` at the beginning of a line, standardized as `[,0,true]` would be handled as `[idle,0,true]`.

Again an implementation of the handler in the game-play scene's script would capture and animate for a mood.
Intro scene's `intro.gd`, our very handy generic scene script, has a handler similar to the cinematic animations' one for the moods too.
It goes through a bunch of known `mood_trees`, finds the one named after the target character,
then finds the animation state/node named after the mood from those of the detected tree's and travels to it.
Moods are handled a little more smartly though. For example `mood_level_naming` template (by default `{mood}_{level}`) can be set by developers,
where the level value of the mood animation name is optional and the closest level is always played.

That's about the essentials you can use to sync your game's three words,
as simple, straightforward, flexible and easy as it could probably get!

At the end, we highly encourage you to study Bow demo game's Intro scene (`intro.tscn`) and its respective script (`intro.gd`)
for two main reasons. One is to see how everything discussed in this wiki page might look like in action.
And the other is to check out generic aspects of `intro.gd`, making it a reusable solution
to be attached to a normal scene and turn it to an integrated part of the game.
Wiki page on [Special Scenes](./special-scenes) which takes us to a tour around Intro
and other demo/boilerplate Bow scenes, can be a good starting point for such a study.


<p style="display: inline-block; margin-top: 2em; padding: 1em; border: 0.1em solid gray;">
Next suggested read:<br/>
<a href="./special-scenes">Special Scenes</a>
🡢 Home, intro and inventory
</p>


<!-- References -->
[Bow]: https://github.com/mhgolkar/Bow
[Godot]: https://godotengine.org/
[godot-animation]: https://docs.godotengine.org/en/stable/tutorials/animation/index.html
[Arrow]: https://github.com/mhgolkar/Arrow
[godot-scene]: https://docs.godotengine.org/en/stable/getting_started/introduction/key_concepts_overview.html#scenes
[godot-screen-size-handling]: https://docs.godotengine.org/en/stable/tutorials/rendering/multiple_resolutions.html
[godot-animation-audio-playback]: https://docs.godotengine.org/en/stable/tutorials/animation/animation_track_types.html#audio-playback-track
[arrow-wiki-marker]: https://github.com/mhgolkar/Arrow/wiki/marker
