# GolemAddons meme pack

Sounds and GIFs for GolemAddons' Meme Mode. The mod downloads this pack in the background when the game starts
and keeps it in `config/golemaddons/memes/`, checking each file against the SHA-256 in `manifest.json`.

- `manifest.json`: four categories (terrible, bad, good, great). Each sound lists the GIFs that fit it, with weights.
  A meme picks a random sound from its category, then one of that sound's GIFs (likelier the higher its weight).
- `sounds/<category>/*.ogg`: mono 44.1 kHz Ogg Vorbis, loudness-levelled.
- `gifs/<category>/*.gif`: at most 200 px and 15 fps.
- `preview.html`: every sound with its GIFs; open it locally to check the pairings.

Changing the pack needs no mod release: the mod re-reads the manifest each time the game starts.
