# Pickfall

A five-fret rhythm game for phones. It is one HTML file, plus a folder of music, with no build step and an original look, name and songs.

Play it: https://marleyharris2033-ship-it.github.io/Pickfall/

## Play

- **Built-in songs:** ten recordings that are free to share, and four original tunes made in code.
- **YouTube link:** paste a link and tap the beat 12 times to start fast. Or choose **Get the real notes from this song**: the video plays once, the game listens through the microphone, and the notes then follow the music.
- **Note file:** on a song's page, add a MIDI file or a Clone Hero chart (`notes.chart` or `notes.mid`) of that song. Pick the part to play, then tap once on the first note to line it up with the video. The game corrects small speed differences as you hit notes.
- **Audio file:** add a song from your phone and the notes are written straight away.
- **Your own notes:** press the frets along with the song and what you press becomes the notes.

On a computer, keys `1` to `5` are the frets, `Enter` strums, `Shift` starts Surge and `Esc` pauses.

## Good to know

- YouTube songs play in YouTube's own embedded player. Nothing is downloaded from YouTube, and a microphone recording is only used in memory to find note times.
- Songs and scores stay in your browser. There is no server.
- Some videos do not allow playing outside YouTube. Try another upload of the song.
- `index.html#v=VIDEO_ID` opens straight on a YouTube song.

## How notes are found

The game looks for sudden rises across the sound's frequencies (spectral flux), keeps the clearest ones for the chosen difficulty, and picks each lane from how high or low the note is compared with its neighbours.

## Music credits

"Hall of the Mountain King", "Canon In D For 8 Bit Synths", "The Entertainer", "Cool Rock", "Big Rock", "Hotrock", "Bet You Can", "Take the Lead", "Burn The World Waltz" and "Chipper" by Kevin MacLeod (https://incompetech.com).
Licensed under Creative Commons: By Attribution 4.0 (https://creativecommons.org/licenses/by/4.0/). The files were re-encoded at a smaller size.
