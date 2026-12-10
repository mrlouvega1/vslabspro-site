<!-- sparkle-sign-warning:
IMPORTANT: This file was signed by Sparkle. Any modifications to this file requires updating signatures in appcasts that reference this file! This will involve re-running generate_appcast or sign_update.
-->
# Vega Sound Labs Pro 0.6.4

## Fixed
- The sound could stop for good in the middle of a mix (headphones or speakers silent while both decks kept playing). The app now blocks the invalid audio that caused it, and if the sound is ever cut this way, it resets its audio within about 2 seconds so the music comes back by itself.
