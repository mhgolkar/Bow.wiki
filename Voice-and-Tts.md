
In our sample game, Bow SDK, sounds are categorized in two main groups:
1. **Non-Vocal** including Ambiance, Music, SFx and UI sounds
2. **Voice** sounds representing the story text, presumably consisting majority of your game's vocals

These are narrative categorize not necessarily based on content, but based on purpose of each piece of sound.
For example, although an ambiance track can include people talking, human expressions or chattering,
and a musical piece or a song may contain vocal parts, they are still considered non-vocal by purpose.

What we call Voice is all the audible parts that directly represent the story text.
In other words the vocal representation of Arrow documents, mainly voice-acted content of your game,
such as dialog lines or monologs being performed by actors, contents being read for voice-over, etc.

> Advance Note:  
> Taking a look into the Default Bus Layout (from Godot editor's audio panel),
> you can see that `Voice` sends directly to the `Master` bus and other buses including
> `Ambiance`, `Music`, `SFx` and `UI` send to one collective `NonVocal` bus that in turn sends to `Master`.
> You can also see some default compressor and equalizer effects used on some of them.
> Other components of Bow, rely on this structure and the effects.
> For example user preferences such as voice clarity and of course the volume controls and audio equalizer,
> manipulate those mentioned pre-set effects to customize user experience.
> It is recommended not to change this structure unless you know what you're doing.
> Also note that to take advantage of such behaviors you should make sure that every audio-player node in the game,
> sends to the proper bus. This is the case for all the voices done already or automatically in the SDK.

In this page, we focus on **Voice** sounds or story representing vocals.
We discuss how they are handled, where are the parameters you can control and what is out of your control!


## TTS or Screen Reader

Let's say you have no voice-actor, noting recorded, just no human voice for your story.
There is still a need to somehow read the story for the users.
That is to convey (Arrow-) text content of your game through an alternative medium.
It may seem optional or something nice to have for many users,
but for others, players with special vision or accessibility needs,
it could be the only way to interact with your game.

Thanks to Godot engine's [TTS][godot-tts] (Text-to-Speech) infrastructure,
Bow is capable of handling a good deal of this quite complex task for your game.
We call this feature Screen Reader as it looks like Bow is constantly trying
to read what is displayed on the screen, or
to guide the player with helpful snippets of computer generated voice.

> Tip!  
> For best accessibility, the game tries to run with Screen Reader (TTS) enabled by default.
> You can toggle this feature from in-game *Preferences* menu (gear button) or using `F10` (or `Alt+0`) shortcut.
> Also helpful may be `F12` shortcut which can reset your preferences to the defaults at any time during the game.

Bow does the screen reading in two fronts. One is UI.

Most of the controls used in Bow, are enhanced versions of their Godot counter parts,
or custom controls developed by mixing multiple controls in advance ones with added features.
These enhanced controls are provided by the `extensions` addon, developed specially for Bow.
One of common behaviors of these advance custom controls is to provide TTS functionalities for accessibility purposes.
For example a Bow's `ButtonExt`, which is an extended Godot `Button`, provides you with multiple TTS exported properties
such as `tts_focus`, `tts_activate`, `tts_deactivate`, `tts_even_blank`, etc. which can be and are used to help users hear
the purpose of button that is currently focused, if it is active (for toggle buttons) or what happens when they press it.

> These custom nodes are completely documented. You can learn more about them from built-in documentation browser of Godot editor.

Second front is the displayed story.
In other words the Arrow content that is queued by Bow in the form of elements then fetched and processed to view by the console.
Bow tries to read these as well. Actually when a piece of content is going to be displayed, our console first tries to find a
pre-recorded voice file for it (discussed later); then if no such resource/file is found, and the user has the screen reader
enabled, the console passes the element content through the TTS infrastructure.

Some elements like dialog lines are displayed as extended buttons, therefore play their natural role and are read as UI.
Other elements such as article and prompts have mixed implementations or their own dedicated ones.

> Note:  
> All screen reader text sources go through internationalization by default,
> to make sure that user's get the message in their preferred language.

Compared to pre-recorded voice, TTS comes with few downsides. One is obviously the artistic limitations of it.
But there are technical limitations as well. Text-to-speech is actually handled in operating system level.
Godot provides an abstraction level or an interface to the OS's infrastructure; therefore many factors such as how a piece is timed,
or available reader voices are under very limited or no control. Some users may not even have TTS available on their systems.
What is controllable though, including reader voice selection, pitch, volume, etc. are all customizable through user preferences menu.


## Pre-Recorded Voices

A more dedicated, and probably more artistic way of enhancing your game's user experience, is to provide pre-recorded voices.

As quickly mentioned above, before falling back to the screen reader,
Bow console tries to find a voice file representing each element (or a block of them) that it's going to display.
It fetches resource from paths resembling `res://assets/audio/voices/{lang}/{chapter}/NodeUID[-SubResIdx].{ext}`.
The pattern is created from the console's `voice_default_dir` and `voice_default_ext` properties.
The `{lang}` placeholder will be replaced with ISO code of the user's preferred language, on demand,
which means the voices being played are always fetched for current user language.
You just need to put voice files in the right directory.

```
  │
  ├─ assets
  │ ├── audio
  │    └── voices
  │       └── (language)
  │          └── (scene)
  │             └── ... (voice files)
```

For elements created from Arrow nodes with one integrated piece of text such as Monolog or Content,
the file is named after the numeric UID of the node. For nodes with an array of options such as
Dialog and Action, there would be multiple files named by their node UID and index of the respective option (in kebab-case).

If the resource or file is not found, depending on the user preferences, TTS may be used to fall back.

> Important Note:  
> The console checks for each voice as both an imported resource and a file to be read from storage/disk.
> This allows Bow to fetch files with or without Godot `.import` metadata. We can actually put a `.gdignore` file
> in the `res://assets/audio/voices/` to keep the files tree much cleaner in the production, thanks to this feature.
> The rational behind this is to avoid endless number of metadata files
> when the quantity of voice files are going to be very large, for long games.  
> But you should be careful about it, because when you pack all your resources, for example in an android `.apk` export,
> the files that are not imported as resources would not be available.
> The trick is to remove the `.gdignore` file before such exports and let Godot import the voices all!

We used Mp3 files for Bow's demo game, as the format is mostly optimized for human voice, and generally produces smaller files
in most common scenarios; but you can use any of the formats supported by Godot here as well, namely *Mp3*, *OggVorbis*, and *Wave* streams.

The console gets a target voice file or loaded resource as an `AudioStream`,
then uses that in an `AudioStreamPlayer` addressed `$VoicePlayer`, one of its direct children.
You can find that player node in the main scene. It plays on the `Voice` bus, and to the `Center` mix target.

> The default parameters should work fine for common use cases.
> The volume and effects are controlled on the bus respecting to the user settings.

A game may come with all the story voice-acted and pre-recorded.
Some other may prefer to only record important or pivotal parts of their chapters.
One strategy may be to only provide NPC and non-interactive parts such as voice overs and monologs,
while letting the dialog or action choices be read by the users or TTS.
You know better what works for your game.

The audible adventure does not end here. Non-vocal sounds are a huge part of a game's experience.
Make sure to continue reading this wiki for an introduction on [A Lively Soundscape](./music-and-sfx).


<p style="display: inline-block; margin-top: 2em; padding: 1em; border: 0.1em solid gray;">
Next suggested read:<br/>
<a href="./music-and-sfx">A Lively Soundscape</a>
🡢 Mixing, adaptive music and sfx
</p>


<!-- References -->
[godot-tts]: https://docs.godotengine.org/en/stable/tutorials/audio/text_to_speech.html
