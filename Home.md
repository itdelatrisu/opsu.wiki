<!-- Link -->
[opsu forum]: https://osu.ppy.sh/forum/t/221726 "opsu! - an open-source osu! client (UNOFFICIAL)"
[opsu main]: https://itdelatrisu.github.io/opsu/ "opsu! main website"
[opsu desktop]: https://github.com/itdelatrisu/opsu/releases/ "opsu! Desktop Releases for .jar (itdelatrisu)"
[opsu android]: https://github.com/fluddokt/opsu/releases "opsu! Releases for .apk (fluddokt)"

<!-- image -->
[opsu]: https://osu.ppy.sh/help/wiki/Game_Modes/External_Ports/opsu!/img/opsu-logo.png "opsu! logo"
[MM1]: https://osu.ppy.sh/help/wiki/Game_Modes/External_Ports/opsu!/img/opsu_MM1.jpg "opsu! Main Menu (first version)"

# opsu!

![opsu! logo][opsu]

[**opsu!**][opsu forum] is an unofficial open-source port of _osu!_ created by [@itdelatrisu](https://github.com/itdelatrisu/ "itdelatrisu GitHub profile page"), a rhythm game based on popular commercial games such as Ouendan and Elite Beat Agents. It is written in _Java_ using _[Slick2D](http://slick.ninjacave.com/ "Slick2D")_ and _[LWJGL](http://lwjgl.org/ "LWJGL")_, wrappers around the _OpenGL_ and _OpenAL_ libraries.

opsu! runs on Windows, OS X, and Linux platforms. A [libGDX](https://github.com/fluddokt/opsu "opsu! fork from fluddokt") port by [@fluddokt](https://github.com/fluddokt/ "fluddokt GitHub profile page") additionally supports Android devices.

## Releases

***[Please refer to the official website release notes (itdelatrisu).][opsu desktop]***

***[Alternatively, Android's port official website release notes (fluddokt).][opsu android]***

## Installation

[[Please refer to the installation page for more information|installation]]

## Adding beatmaps

[[Please refer to the addBeatmap page for more information|addBeatmap]]

## Gameplay

### What is the difference against osu! ?

- Some slidertypes may not have support yet.
- Free access to pseudo-osu!direct service (is an osu!supporter feature in _osu!_).
- Dynamic Main Menu background based on the current song's background (can be disabled; is an osu!supporter feature in _osu!_).
- May need to change the `Music Offset` value if hit objects are out of sync.
- opsu! allows any beatmaps to forcefully use a predefined "Difficulty Settings" set in the `Options` sidebar.
- opsu! has about the same amount of Game Modifiers (in-progress) to _osu!_.

#### For Android players

- More faithful to _osu!_.
  - opsu! Desktop is almost the same as opsu! Android.
- For a small screen (4-inch and below) or having difficulty reading the user interface, the user interface can be scaled in the options screen under Extras;UI Scale.
  - In doubt, use the left side of the screen for scrolling.
    - Absolute Scrolling (right-click to _speedscroll_ the scrollbar _exactly_ to the cursor location by top-down distance) is disabled here.
- No support for video in Android port, yet.

## Interface

[[Please visit the interface page for more information|interface]]

## Options screen

[[Please visit the options page for more information|options]] ([[ZH|options zh]])

## How to install skins

[[Please visit the skin page for more information|skin]] ([[ZH|skin zh]])

## Questions

### Is there a beatmap specially made for opsu! ?

Any beatmap that is made for original _osu!_ is also made for opsu!.

There are no beatmaps created specifically for opsu!.

### I have many beatmaps in T-Aiko...

Cut and paste all the beatmaps to `opsu/Songs` manually using the device's `File Explorer` or equivalent.

Unconfirmed note: T-Aiko is unable to use `mnt/sdcard/opsu/Songs` directory for some reason (it gives unknown error \[T-Aiko\]).

### Why is the default skin different?

[All osu! graphic and other game assets are copyright ppy Pty Ltd. \[...\] You are NOT permitted to use these graphics outside of skins and/or beatmaps. This includes using them on other websites, games, products etc.](http://osu.ppy.sh/forum/t/129191/ "osu! Default Skin Template (2014-04-11) UPDATE by peppy")

### opsu! in Google Store?

A direct rip of fluddokt version as per mentioned in [itdelatrisu issue #346](https://github.com/itdelatrisu/opsu/issues/346) and [fluddokt issue #232](https://github.com/fluddokt/opsu/issues/232). itdelatrisu stated to not care as long as it does not violate the GPL license and fluddokt has not given a response as time of writing (24/12/2017, Christmas Eve).

The source of concern can be based on lack of same licensing (specifically, `GPL-3.0`), the commit history itself, the `README.md` not crediting fluddokt since it is based on fluddokt fork, and [the unprofessional response to user Turquoise2_ regarding the "Loading" error faced rather than an attempt to actually fix it](https://www.reddit.com/r/osugame/comments/7f2kay/opsu_now_on_google_play_store/).

Consider downloading from [official website releases][opsu main] for now rather than Google Play version whenever possible.

## Trivia

![opsu! Main Menu (first version)][MM1]

_opsu! Main Menu (first version)_

- Main menu image:-
  - [イア by 春アキ＠ついったー](http://www.pixiv.net/member_illust.php?mode=medium&illust_id=27065892 "IA by haru_aki pixiv source")
  - [Teddy Kelley's photo](https://unsplash.com/photos/weuWmzv7xnU "Untitled photo by Teddy Kelley in unsplash.com") [Current]
- The theme song used:-
  - [Jingle Punks: On the Bach](https://www.youtube.com/audiolibrary/music "Jingle Punks: On the Bach on Youtube")
  - [Rainbows - Kevin MacLeod](http://incompetech.com/music/royalty-free/index.html?isrc=USUAN1600063 "Rainbows by Kevin MacLeod (incompetech.com). License under CC v3.0. ISRC: USUAN1600063.") [Current]

## Links

- [opsu! - an open-source osu! client (UNOFFICIAL)][opsu forum]
- [opsu! official website][opsu main]
  - [opsu! Desktop Releases for .jar (itdelatrisu)][opsu desktop]
  - [opsu! Releases for .apk (fluddokt)][opsu android]
- [Bloodcat](http://bloodcat.com/osu/) (one of the download source)