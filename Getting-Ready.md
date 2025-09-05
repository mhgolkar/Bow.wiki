
[Bow] (Software/Game Development Kit) can be seen as a feature-rich yet very short open demo game.
In other words Bow is a very light sample game wrapping the Bow runtime and multiple other extensions bundled with it as addons.
It is a short/unfinished *cinematic visual novel* game with most of infrastructures and/or boilerplates needed to create a complete game already in place.

Now, one can replace the demo assets with new story and artworks, probably in a larger scale, to create a new game of the same kind;
or rearrange/reuse the core parts, add their own components to the collection, and have a story driven game with a different gameplay or in another genre.

> We explain components of the demo game / sdk in the chapter [Anatomy of a Bow](./components-overview).


## Software

### Godot Engine

Bow as a game (in the sense mentioned above) is developed using a very capable, free and open‑source game engine called [Godot] (v4).
The most recent (stable) release which you can [download][godot-download] from their official site is expected to work smoothly.

The earliest version of Bow released in compatibility with Godot v4.4-stable.
We hope for the project to keep up with newer *stable releases* of v4.x as well
with no or very little modification (in case of Godot breaking changes).
So feel free to try newer releases if you prefer.
Everything likely works out of the box.

> We try to inform you about the latest compatible/tested version of Godot, on every major [release][bow-releases] of Bow.

### Arrow (Narrative Editor)

Bow runtime is developed to play `.arrow` documents; so to tell your story with Bow
the narrative needs to be designed using [Arrow] free and open source editor.

Of course you only need Arrow if you want to edit the narrative, revise the story, add animation hooks, etc.
If you have dot-arrow files already made, you don't need this, as Bow itself is independent from Arrow editor.

> You can download a released version of Arrow from its repository. But setting it up [rolling][arrow-rolling]
> would give you the most recent features and updates. Its main branch may be considered stable for most uses.

### Bow

You need the the game/SDK of course. Download or clone Bow from the [repository][Bow].
The main branch should work nice and smooth.


## Open & Run

Setting up and running Bow, which is technically a game made with [Godot] engine,
would be as easy as opening any other [Godot project][godot-project-manager].
If you've changed nothing in the forked project, you should be able to run the project with no hassle
(e.g. by simply pressing `F5`), and experience a feature-rich but short demo game, called "The Adventure".

> Tip!  
> For best accessibility, the game tries to run with Screen Reader [(TTS)][godot-tts] enabled by default.
> You can toggle this feature from in-game *Preferences* menu (gear button) or using `F10` (or `Alt+0`) shortcut.
> Also helpful may be `F12` shortcut which can reset your preferences to the defaults at any time during the game.


<p style="display: inline-block; margin-top: 2em; padding: 1em; border: 0.1em solid gray;">
Next suggested read:<br/>
<a href="./project-overview">Anatomy of a Bow</a>
🡢 An overview of components, file tree, UI, UX and project settings
</p>


<!-- References -->
[Bow]: https://github.com/mhgolkar/Bow
[Godot]: https://godotengine.org/
[godot-download]: https://godotengine.org/download
[bow-releases]: https://github.com/mhgolkar/Bow/releases
[Arrow]: https://github.com/mhgolkar/Arrow
[arrow-rolling]: https://github.com/mhgolkar/Arrow/wiki/build-from-source#rolling-release
[godot-project-manager]: https://docs.godotengine.org/en/stable/tutorials/editor/project_manager.html
[godot-tts]: https://docs.godotengine.org/en/stable/tutorials/audio/text_to_speech.html#requirements-for-functionality
