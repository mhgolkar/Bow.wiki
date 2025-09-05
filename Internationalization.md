
Normally you want to make your game accessible to as many users as possible; so specially in genres focused on storytelling,
with probably a lot of talk and text, internationalization, could be an important part of production.

Bow is developed with i18n support as a priority.
Thankfully, [Godot] has built-in infrastructures for [internationalizing][godot-internationalizing] games which Bow can depend on.

Translating your game for international audience is probably the first thing that comes to mind.
Translation process touches different parts of your game; but we can generalize it in two categories:
1. **Text translation**, in the sense that all texts in your game, from UI to story text should be available in your game's different supported languages.
2. **Asset remapping**, to use different media, artwork, etc. depending on the player's preferred locale.


## Text Translation

From one point of view, there are two main categories of text in Bow.
One is of course UI text, i.e. text content of buttons, labels and other controls.
The other is story text, text content defined in Arrow documents, which is also converted to UI text at the end.
Although depending on the same set of systems and infrastructures of Godot including Translation Server, they are treated quite differently.

### UI

Normal UI text translation is easy.
Godot control nodes are set by default, to internationalize their text content!
You just need to [import][godot-importing-translations] your translation files and done.

Bow SDK (demo game) has its UI translation files already imported and used. The resource files are in following places:

```
  │
  ├─ internals
  │ ├── translations
  │ └── ...
  ├─ scenes
  │ ├── translations
  │ └── ...
  │
```

Internals directory keeps translation files for infrastructural UI elements such as manual text, menu buttons, tooltips, etc.
while scenes translations directory keeps the globally used data (such as character names)
as well as local UI texts for labels, buttons, and other controls used in game-play scenes.

> Translations provided by Bow are quite minimal and only in few languages to demonstrate the process.
> You may need to extend the existing CSV files to support more languages.

### Story

Although at the end, story texts are also displayed within UI controls therefore translated by the same systems,
the data goes through a quite different path! Let's overview the process step by step.

To state the obvious: first you need the translation files.
These files could be in any format that Godot supports, including [Gettext][wikipedia-gettext], or [Comma-separated-value][wikipedia-csv].
Gettext is a more powerful format and a much more complex one. On the other hand CSV is very simple, minimal and intuitive.
You can create and edit CSV files using any standard code, text or spreadsheet editor.
We decided to go with CSV, because we didn't need any of the advance features of Gettext.

> Important Note:  
> Comma separated values can have different separator and/or delimiter characters!
> All the Bow translation resources are actually **tab-separated** CSV files with **double-quote string delimiter**.
> This is our recommended CSV file import preset for its brevity, as a tab is much less common character in story text than comma,
> naturally eliminating lots of escape characters from the files, making them lighter and more human-readable.

We put story text (Arrow chapter) translation files in the `res://chapters/i18n/` directory, identically named after their respective chapter files.
Remember that unlike UI translations, you **shall not** add them to the translation server.
Importing them as resources (which Godot does automatically) is enough.
Bow loads them with the chapters when necessary.

```
  │
  ├─ chapters
  │ ├── arrow (documents)
  │ └── i18n (dot csv translations, identically named)
  │
```

> Note:  
> Godot needs to compile translation (e.g. CSV) files into `.translation` resource.
> This process happens by Godot editor, automatically, when (re-)loading resources
> (manually added to translation server or not), which means you should have Godot
> editor open at least once after a translation source (CSV) file is edited.

CSV translation files are very simple. They are text files representing a table with
a *key* column identifying each piece of content with a unique name,
and one other column for every translated language,
all separated by a character, here a tab.

Bow supports two kind of keys, which is configurable on the runtime node as `ctx` property:
+ **TEXT** where the key is original content in the Arrow document
+ **ID** where the key would be a string address looking like `NodeUID-NodeType-Parameter[-Index]` pointing to the original content,
e.g. `1234-entry-plaque` (for plaque of an entry node with 1234 UID) or `5678-dialog-line-0` (the first line of a dialog node with 5678 UID).

Recommended default key format is **ID**, as they keys are concise, decoupled from content, and reducing file bloat.
There is no advantage in using *TEXT* unless you don't want to provide any translation files at all!
That is due to the way Bow passes/queues content.

When an Arrow node is processed by Bow runtime, as mentioned in [Bow & Arrow](./bow-arrow-interactions#moving-forward) wiki page,
one or few elements are created to encapsulate view and behavior that should be presented to the player.
Naturally, these elements should somehow carry or address content of the interpreted node, so the Console knows what to display.
When `ctx` is TEXT, the queued elements carry the original text, and when it's ID, they carry the address.
Console simply creates the elements with the carried data and translation server tries to replace them with existing equivalents if any.
Now if there is no translation row for a key, the carried content is going to be used directly.
In other words, if no translation is provided the key, whether ID or TEXT would be displayed to the end user.

Consequently comes the pros and cons.
In practical terms, if you support only one original source language, then use TEXT and no i18n file,
so Bow runtime uses direct untranslated values from Arrow documents and so does the console's display.
This means less files and simpler workflow.
But if you want to have any translation, it might be much wiser to use ID keys,
as Bow will ignore the original text anyway and using TEXT would only bloat your i18n files.

> Advance Note:  
> Regardless of the key type, if you use Arrow [exposure][arrow-exposure] feature in your game,
> the translation happens before creating the final view control node; because the runtime needs to
> replace the mustache placeholders with current value of the exposed dynamic resources from the state.
> This means that using exposure comes with a rare caveat, where if user changes language of the game in the midst of playing it
> the nodes already converted to the view stay in the previously used language. Without exposure all the history would switch to the new language.
> Note also that exposure works per element; so nodes and elements with no exposure would not be affected by this behavior.

You can export templates for translation files directly from [Arrow]. Arrow outputs in the recommended format.
That is tab-separated CSV files with double-quote string delimiter, and of course unique *ID* address keys.
The first column is always the key and the second one the original value.
Change the original value column's heading to the language of your original text (e.g. "En") to avoid having an extra translation file compiled by Godot.
> You may need to use main branch ([~ rolling setup][arrow-rolling]) of desktop Arrow to get the latest and most complete set of features, CSV export included.
> The feature is relatively new and experimental, so use with extra caution and always keep backup(s) of you project and/or use version control.

> Tip!  
> When using desktop (not the PWA) version of Arrow editor and overwriting a CSV export file, Arrow tries to keep your added translation columns
> intact, for all the rows for which the original value is still the same. In other words it tries to update the file instead of overwriting it.
> The removed nodes are always dropped and the result is *re-sorted* by keys in natural/alphabetical order.


## Asset Remapping

Let's say you are going to use audio-visual assets in your game-play scenes, that include translatable data (such as text or human voice),
and are not built using text rendering UI controls (e.g. labels). We are talking about media, for example a typographic logo
or a road sign (sprites) or an ambiance sound full of people talking and chattering.
In these cases, you most-likely want to internationalize by asset remapping.

The trick is to have multiple versions of each media, or its translatable parts,
for example the message part of the road sign recreated in all the supported languages,
and tell Godot to replace or remap that media wherever used, with the custom versions
depending on the translation server's active language.

Godot has proper documentation on how to take care of asset remapping or in other terms
[localizing resources][godot-asset-remapping]. Please check that out.
Here we discuss where the strategy is different.

> Bow demo game has few remapped assets. An example is typographic home screen title of the game.

### Voices Are Remapped Automatically!

Internationalization should also be considered when creating voice assets.
We discuss [Voices & Screen Reader](./voice-and-tts) with details in another page of this wiki;
but as far as it comes to asset remapping, you only need to **do no manual remapping** for voices!

For the recorded voices, the console fetches each resource from a path resembling 
`res://assets/audio/voices/{lang}/{chapter}/NodeUID[-SubResIdx].{ext}`.
The pattern is created from the console's `voice_default_dir` and `voice_default_ext` properties.
The `{lang}` placeholder will be replaced with ISO code of the user's preferred language on demand,
which means the voices being played are fetched in the current user language.

Similarly for accessibility, screen reader voice preference is paired with the player's preferred locale.
If user changes language of the game, the reader voice is automatically reset to a proper one if any available.
You can later switch to any desired reader voice, but only from a list of available readers of the preferred language.

> Note:  
> This behavior is exclusive to the story content voices for Arrow documents.
> Any other sound or human voice that you use in your game-play scenes directly, for example songs or ambiances,
> are considered normal assets and should be remapped manually.


<p style="display: inline-block; margin-top: 2em; padding: 1em; border: 0.1em solid gray;">
Next suggested read:<br/>
<a href="./voice-and-tts">Voices & Screen Reader</a>
🡢 How voices are handled
</p>


<!-- References -->
[Godot]: https://godotengine.org/
[godot-internationalizing]: https://docs.godotengine.org/en/stable/tutorials/i18n/internationalizing_games.html
[godot-importing-translations]: https://docs.godotengine.org/en/stable/tutorials/assets_pipeline/importing_translations.html
[godot-asset-remapping]: https://docs.godotengine.org/en/stable/tutorials/i18n/internationalizing_games.html#localizing-resources
[wikipedia-gettext]: https://en.wikipedia.org/wiki/Gettext
[wikipedia-csv]: https://en.wikipedia.org/wiki/Comma-separated_values
[Arrow]: https://github.com/mhgolkar/Arrow
[arrow-rolling]: https://github.com/mhgolkar/Arrow/wiki/build-from-source#rolling-release
