
<blockquote style="--disclaimer-color: var(--borderColor-attention-emphasis, var(--borderColor-danger-emphasis, orange)); padding: 0 1em; text-align: justify; border-left: .25em solid var(--disclaimer-color);">
<b style="color: var(--disclaimer-color); display:block; margin-bottom: 0.5em; font-weight: bold;">⚠ Disclaimer!</b>
<p>
The provided legal information and templates on this project, including documentations, comments, this file, etc.
are for informational purposes only and do not constitute legal advice.
All information available on this project, Bow SDK, and its family of products, are provided without any warranty,
express or implied, including as but not limited to their legal effect and completeness.
The information should be used at your own risk, for example as a guide to draft what meets your own individual needs
and the laws of your jurisdiction (including for a derivative project, etc.).
Authors and contributors of Bow expressly disclaim any warranty:
they are not creating or entering into any Attorney-Client relationship by providing information to you nor are providing any legal advice.
</p>
</blockquote>

A license is a legal requirement for users of a specific software or asset
to use and distribute it, and its derivative projects including games made with it.
Your project, application, game, etc. can have a different license,
but it still needs to *comply with all the licenses of its components*.

[Bow] is a Free and Open-Source project developed mainly using [Godot] engine (v4).

Unless otherwise specified, Bow SDK including all its bundled addons are under **MIT/Expat** license.
That is quite the same license under which Godot engine is distributed.

In the case of the MIT/Expat license, the only requirement is to include the license text in your derivative project,
somewhere that your users can find it even if it's not that glamorously displayed.

You can find the full [`license`][bow-license] file at the root of the Bow SDK.
Similar files should exist for components if you are using them separately.

In case of Godot, things are a little trickier.
First Godot is released under a MIT/Expat-like [license][godot-license] which requires a notice.
Second the engine itself is using many libraries and components with *compatible but different licenses*.

The tricky part is that when you export your game, you are actually bundling your game
with a copy of Godot engine executable that contains all (or most of) those components with their own licenses!
Naturally you need to comply with all the (third-party) dependencies and components of your product,
regardless of how deep they are hidden in your software.

> Godot has documented how you can [complying with licenses][godot-license-compliance],
> please check that for detailed information.

Thankfully most or all of Godot third-party license simply require a copyright notice,
and the `Engine` provides methods to get license information for them in the runtime, including:
`get_license_text`, `get_version_info`, `get_copyright_info` and `get_license_info`.

You also need to comply with licenses of the assets you use,
including but not limited to the textures, models, sounds, music tracks and fonts.

For the media (audio visual) assets used in Bow (demo game), we preferred variants of **CC** *(Creative Common)* specially *CC0 (Public Domain)*.
That means all the media assets originally created for this project are likely under *CC0*,
while for the third-party assets the license may be different but compatible.

> For more information and acknowledgements, and to be safe,
> make sure to check out *readme files* under asset subdirectories for each category.

For other third-party assets you like to use in your game, make sure to pay real attention to their licenses and legal agreements.

Freely available assets often come with licenses that require attribution.
To comply with them, you may need to include notices in your project for such assets.

Where we need to display all notices and attributions, Bow SDK comes with a convenience.
One of the internal actors, Interface, has a function to `_load_copyright_and_legal_stuff` on run.
It get's two files `res://assets/copyright` and `res://assets/legal_stuff`
and displays them in two tabs adjacent to the manual in a very simple and unglamorous way!
To make our lives easier, it also fetches licenses information from the engine,
to replace few special tags with them, including: `@GODOT_VERSION`,
`@Import:GODOT_LICENSE_FROM_ENGINE`, `@Import:GODOT_THIRD_PARTY_COMPONENTS_FROM_ENGINE` and
`@Import:GODOT_LICENSES_TEXT_FROM_ENGINE`.

Considering that `copyright` boilerplate asset file includes all the above mentioned tags in its text,
most of the licenses for your dependencies would be handled for your project automatically.

To comply with other licenses where an attribution, a notice or an inclusion of license text is required,
you can edit the `copyright` asset file. For other legal matters, such as privacy policy and end user license agreement,
also known as boring legal stuff, you may modify the `legal_stuff` asset file to fit your needs.

> You are *not required* to display any notice for use of [Arrow] to create chapters;
> but if you like to, you can mention it in the optional notices section of your `copyright` asset file.

> Caution!  
> The asset files for `copyright` and `legal_stuff` are just raw incomplete drafts with many development artifacts.
> Make sure to modify them for what meets your own individual needs and the laws of your jurisdiction.
> Also note that the strategies used by Bow or mentioned in this document may not cover all your legal requirements.
> Always play safe and seek professional authentic legal advice.

> Important!  
> Your copyright and legal stuff shall *never contain misleading information*. For example,
> it shall *never* suggest or imply that your product is created or endorsed by others
> who have made the third-party softwares and/or assets you are using for your game,
> or if they are in a way affiliated with you or your company. Be careful about the language of your documents.  
> Also always use authentic reliable sources for assets, code and tools, as well as professional contracts, specially considering copyright.
> It's better safe than sorry!


<p style="display: inline-block; margin-top: 2em; padding: 1em; border: 0.1em solid gray;">
Next suggested read:<br/>
<a href="./export">Export</a>
🡢 What to export and possible release strategies
</p>


<!-- References -->
[Bow]: https://github.com/mhgolkar/Bow
[Godot]: https://godotengine.org/
[bow-license]: https://github.com/mhgolkar/Bow/blob/main/license
[godot-license]: https://godotengine.org/license/
[godot-license-compliance]: https://docs.godotengine.org/en/stable/about/complying_with_licenses.html
[Arrow]: https://github.com/mhgolkar/Arrow
