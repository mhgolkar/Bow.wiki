
[Bow] is a Free and Open-Source project developed mainly using [Godot] engine (v4).

The official Godot documentation has a comprehensive guide on its [Export][godot-export] procedures.
We highly recommend reading that guide. The process is pretty straightforward.

There are just a few extra notes to have in mind:

+ **Voice assets** (from `res://assets/audio/voices/`) does not need to be imported while accessible,
because the console is capable of detecting them as files on disk. Therefore we use a `.gdignore` file there
which prevents Godot from importing those assets, to keep that directory clean while development.
You should be careful about this fact on export, because when you pack all your resources,
for example in an android `.apk` package, the files that are not imported as resources would not be accessible.
The trick is to remove the `.gdignore` file before such exports and let Godot import the voices all!
Of course that would create lots of `.import` metadata files.

+ **Arrow chapter files** (`res://chapters/arrow/*.arrow`) are not recognized by Godot
as common game resources to be exported. You need to include them and their listing file
`.arrow.project` (i.e. everything in the directory except the `.arrow.config` if existing)
when exporting your game (from the *Resources* tab of Export panel).

+ Similarly, few other assets such as `copyright` and `legal_stuff` text files,
which are not normal resources to be automatically imported by Godot, need to be included as well.


## Patches & DLCs!

Godot engine has a general purpose approach to extending games with mods, DLCs, patches, etc.

Imagine a scenario where you've already did [Export your Project][godot-export-project] and released it.
Now you want to extend or patch the project! If you simply export your game again
(that is using Godot's normal `.pck` plus executable approach) your users would be
forced to re-download most of the content in a huge package file!

A better way supported natively by Godot, is [Exporting Packs][godot-export-pcks]
that contain only the new and/or modified [resources][godot-export-resources].

When loading these packs in the game, their resources will be added to the game,
or will override the previously used ones in the main released pack.

The point is that you should be ready for it, beforehand.  
Bow helps you by providing built-in patch loading functionalities via the `autoload` internal script.

If you check that script from `res://internals/scripts/autoload.gd`, you'll fined a `patches_definition` property.
It is an optional path to a maybe-existent file that would include a text serialized Godot array of absolute file paths (under `res://`) for patches.
The file is by default `res://.patches` and its content may look like this:

```GDScript
[ "res://patches/day_zero.pck", "res://dlc/extended_edition.pck", ... ]
```

Bow automatically loads all the packs from the list, in the same order defined in the array.
So if you want to fix or extend your game, you only need to provide your users
with the new `.pck` files, and a new or modified definition, even if the project is already out there.

> The paths which do not point to an existent file, would be ignored.  
> This allows to have optional patches (mods or DLCs).
> You can use this behavior for other creative purposes as well.
> For example you can export voices for different languages in different packs,
> while all be listed in the definition file. In that case, users can only download the voice pack their want.

That's it, more or less!

We wish you luck, and success of your games.


<p style="display: inline-block; margin-top: 2em; padding: 1em; border: 0.1em solid gray;">
Next suggested read:<br/>
<a href="./contribution">Contribution</a>
🡢 Our plan is to keep things minimal
</p>


<!-- References -->
[Godot]: https://godotengine.org/
[godot-export]: https://docs.godotengine.org/en/stable/tutorials/export/
[godot-export-project]: https://docs.godotengine.org/en/stable/tutorials/export/exporting_projects.html
[godot-export-pcks]: https://docs.godotengine.org/en/stable/tutorials/export/exporting_pcks.html
[godot-export-resources]: https://docs.godotengine.org/en/stable/tutorials/export/exporting_projects.html#resource-options
