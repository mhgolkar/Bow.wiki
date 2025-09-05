
We talked about [Voices & Screen Reader](./voice-and-tts) working to provide a richer experience for users.
We also mentioned that all those conveniences are limited to voices, directly representing story text.
Another front, sounds categorized under the umbrella term **non-vocal**, are yet to be discussed.

Ambiance, Music, SFx and UI sounds make up a considerable part of user experience.
These are the sounds that should be artistically developed for and placed in your game.
In other words, unlike voices (the Arrow text/story being read) that is handled almost automatically by the console,
non-vocals should be thoughtfully designed, crafted and manually positioned in the game-play scenes.

In this document, we try to introduce the tools, helpers, and common practices
that Bow provides to help with creating a lively soundscape.


## UI Sound

Somehow the easies part of a nice sounding Bow game is UI sound.
Just like the way custom Bow controls help us with accessibility through their screen reader (TTS) conveniences,
they also provide functionalities to handle UI sound effects.

For example a Bow's `ButtonExt`, which is an extended Godot `Button`, provides you with multiple exported properties
under *Sound Effects* group (with `sfx_` prefix) such as `focus`, `activate`, `deactivate`, `ignore_on_tts`, `try_defaults`, etc.
which define audible behavior of the button in different situations.

You don't need to change their properties one by one though!
In the Bow context, thanks to `sfx_try_defaults` enabled by default,
and `sfx_default_provider_...` properties having preset values paired with the Bow demo game's conventions,
our custom UI controls like ButtonExt always try to fallback to and play UI sound effect streams that are
globally defined under the `%Audio/UI` node of the Main game scene.
This means if you want to change the way your game UI sounds, you only need to change streams of those few global audio players.
Even simpler, you can replace the stream files used for those audio players. You can find them among the internals:

```
  │
  ├─ internals
  │ ├── media
  │    └── sound_effects
  │       └── default_control_[...].wav
  │
```


## Audible World

Aside from UI sound and text-story voices already discussed, which themselves are part of the soundscape,
you as the game artists, designers and developers, have an arsenal of creative audible opportunities in your toolbox.
Ambiences, music tracks (diegetic or not) and SFx (sound effects including environmental, abstract and more), are main categories to be mentioned.

As files, they are conventionally placed under the `res://assets/audio`, just like voices.

```
  │
  ├─ assets
  │ ├── audio
  │    ├── musics
  │    │  └── (track)
  │    │     └── ... (music layers/segments files)
  │    ├── sound_effects
  │    │  └── (category)
  │    │     └── ... (sfx files)
  │    └── voices
  │       └── ...
```

But all the files should be somehow added to the [game-play scenes](./project-overview#scenes)
by your game designers or developers, so the engine knows when and how to play them properly.

To play an audio stream whether ambience, music or sfx
you can use [Godot] engine's standard [audio][godot-audio] tools,
specially [audio streams][godot-audio-streams] mainly with `AudioStreamPlayer` nodes.

> If you take a look at our demo game's Intro scene (`intro.tscn`),
> you'll find us using multiple audio stream players all collected under `Intro/Audio/` node in different groups.

Audio stream players can be set to `autoplay` their streams when a scene is loaded.
They can also be meticulously timed, synced and controlled using [audio playback tracks][godot-animation-audio-playback]
which are part of Godot's standard [animation][godot-animation] toolbox.

### Vertical Mixing (Jukebox)

To take the standard Godot audio tools to another level,
Bow provides an advance audio stream player custom node (an addon) called `Jukebox`.
This player is designed to be used to create levels of nested (multi-layer) audio tracks.
In other words, it helps with vertical mixing and creating adaptive music for your game.

Jukebox can be seen as an extended Godot `AudioStreamPlayer` with a bunch of additional features, including:

+ state serialization (through `pack` and `unpack` methods),
+ vertical tempo based loop management,
+ hierarchical synchronization (for nested tracks),
+ guarded play/pause (`orchestrate` method) with support for ensemble switching

and more.

Let's say you want to create an adaptive music track, in which the woodwind or brass instruments start playing
only after an event has occurred in the story, to emphasize the change in the plot, character or feel of the scene.
This is a very common practice in media (e.g. film music). But you can not handle it using animation tracks or normal audio players easily,
because these standard tools, at the time, do not provide a convenient way to sync the added passages/layers in, on the proper beat, bar or loop.

Jukebox to the rescue! This advance audio player knows its musical parameters all (set by you of course), including 
`tempo_bpm`, `beats_per_bar`, `bars` (length) and more. It also knows when (i.e. on which parent bar or beat or loop)
to enter to the composition base on `sync_alignment`, `sync_nth` and `sync_accumulatively` parameters, and when to finish its `loops`.

Each playing Jukebox instance, being a layer/segment of a nested structure, signals it's children on every beat, bar and loop.
The active children listen to that, waiting and tracking the right `sync_cue` to start, then count their loops,
and finish when necessary number of loops are played. They also self-fade when suddenly deactivated.

For our aforementioned adaptive music track. We need to re-structure our track as a tree of Jukebox players,
set the right musical parameters (the exported properties) for each segment,
and `activate` the desired layer(s) when our special moment/event is met.
An activated track smartly waits till the right moment and then syncs in automatically.

You can `activate` one or multiple Jukebox instances using animation tracks, bridges or propagated hooks.
Anyway you find suitable. Yet there is a recommended way trough `ensembles`.
An ensemble is a pre-defined composition/arrangement of nested Jukebox instances (layers/segments), known with a name.
The desired ensemble name can be passed with an `orchestrate` call to activate all the instances mentioned in that composition.
This way you don't need to micro-manage the tracks yourself. Just define and call which composition you want for a particular moment.

> The custom node, Jukebox, is completely documented. For more information, we encourage you to check it out
> from built-in documentation browser of Godot editor. Here we only took a quick tour.
> It is also recommended to check `Intro/Audio/Music` node (from `intro.tscn`) as a sample.

> Tip:  
> Although common use for Jukebox node is to create adaptive music,
> nothing can stop you from using that for other artistic purposes.
> For example, you can make an ambience alive by treating it as if
> it was a multi-layered music track, for example timing its parts
> relatively, or changing its feel based on different story moments
> by defining and switching different ensembles of SFx layers.
> This is actually a technique that masters of sound design use quite a lot, to
> subtly manage mood of a scene or sequence of events in a relatively long setup.


Bow is a framework for creation of interactive cinematic audio/visual experiences.
We talked about few different ways you can enrich your game audible aspect.
In the next pages, we would also discuss creating animation for Bow games and syncing them with (Arrow-) story chapters.


<p style="display: inline-block; margin-top: 2em; padding: 1em; border: 0.1em solid gray;">
Next suggested read:<br/>
<a href="./visuals-and-animation">Animating the World</a>
🡢 How to work with visuals and animation
</p>


<!-- References -->
[Godot]: https://godotengine.org/
[godot-audio]: https://docs.godotengine.org/en/stable/tutorials/audio/index.html
[godot-audio-streams]: https://docs.godotengine.org/en/stable/tutorials/audio/audio_streams.html
[godot-animation]: https://docs.godotengine.org/en/stable/tutorials/animation/index.html
[godot-animation-audio-playback]: https://docs.godotengine.org/en/stable/tutorials/animation/animation_track_types.html#audio-playback-track
