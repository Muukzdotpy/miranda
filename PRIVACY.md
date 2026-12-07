# Privacy

_Last updated: 7 December 2026_

Musicplus collects nothing about you. There is no Musicplus account, no analytics, no tracking and no advertising.
The developer never receives what you listen to or anything else about you.

## What stays on your computer

- **Settings** (look, DJ options, equalizer, Miranda's outfit and so on) are saved in your browser's extension storage.
  If browser sync is on, your browser syncs them to your own browser account.
- **A short listening history** (for "Recently played" and "On repeat") and saved lyrics timings stay in your browser on this computer.
  You can clear the history in Miranda's panel under Settings.
- **The desktop app** keeps its own browser profile in `%LOCALAPPDATA%\PocketDJ`. Your YouTube Music sign-in lives there, like in any browser.

## What is sent, and to whom

Musicplus runs on `music.youtube.com` and uses your own YouTube Music session there, as the website itself does.
To show lyrics and genres it looks up the **title and artist of the song that is playing** on these public services:

- [LRCLIB](https://lrclib.net) and [lyrics.ovh](https://lyrics.ovh): lyrics
- [iTunes Search](https://www.apple.com/legal/privacy/), [MusicBrainz](https://musicbrainz.org) and [Wikidata](https://www.wikidata.org): genre and style

Only the title and artist are sent, with no identifier and nothing about you. These services have their own privacy policies.

When it starts, the desktop app asks GitHub for the newest version (`version.txt`) and downloads updates from GitHub.
GitHub sees this request like any website visit (see [GitHub's privacy statement](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement)).

## The desktop app and the extension

The extension talks to the desktop app on your own computer (`127.0.0.1`) for the music bar, Miranda on the desktop and the OBS overlay.
Nothing leaves your computer this way, and web pages cannot connect to it.

## Support

If you support Musicplus through Buy Me a Coffee, that happens on their website under their privacy policy.
Musicplus never sees payment details.

## Contact

Questions: [open an issue](https://github.com/Muukzdotpy/musicplus/issues).
