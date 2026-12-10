<!-- sparkle-sign-warning:
IMPORTANT: This file was signed by Sparkle. Any modifications to this file requires updating signatures in appcasts that reference this file! This will involve re-running generate_appcast or sign_update.
-->
# Vega Sound Labs Pro 0.6.3

## New
- **Track Aware**: the app finds each song's sections (intro, verse, chorus, bridge, outro), where the vocals are, and key or tempo changes. Phrase sync lines mixes up on phrase boundaries, and SECTION pads jump straight to a part of the song.
- **Live recordings** get a beat grid that follows the band, so SYNC works with them too.
- **My Tags**: make your own categories and tags, filter by them and use them in smart crates.
- **Playlists**: export a playlist, or copy it with its music to a USB stick.
- **Automix**: a track list beside the queue, Endless mode, Vocal Swap and Drums First stem transitions, Sort Queue by BPM, and a warning before adding a song that's already queued or played tonight.
- **Missing files**: find moved or renamed tracks in a folder; eject a stopped deck with E.
- New look for the jog wheels: a detailed tonearm and a BPM readout in the middle of each platter.

## Fixed
- **DDJ-SB2**: connecting the controller could set both channel faders to zero, so the decks played in the headphones but not through the speakers.
- When a controller is plugged in but the music is going to another output, the app now offers to switch to it (it never switches on its own).
- The app checks that the music really reaches the output and repairs it if the sound drops after a device change.
- Automix no longer uses the abrupt Power Cut; big tempo jumps without a bridge get a smoother 4-bar Echo Out.
