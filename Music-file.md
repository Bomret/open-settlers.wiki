# Music file

The install holds one music file, `snd/music_1.midi`. The original program loads no other file of the `snd/` folder as
music. The repository's rule note `docs/rules/music-file.md` is the source of this page and gives the program's
addresses as evidence.

## When the program loads it

The program reads the file when the player switches the music option on, and stops the music when the option is
switched off. It hands the whole file to its MIDI loader and then applies a second stored option, inferred to be the
volume.

## The file format

The file is a Standard MIDI File. A header chunk tagged `MThd` holds a length of 6, then the format, the track count,
and the time division, each in two big-endian bytes. A track chunk tagged `MTrk` follows for each track, with a
four-byte length and then the events. The program refuses the file when the header tag is wrong, when the header length
is not 6, or when an announced track lacks its tag. The install's file is format 0 with one track.

An event is a delta time of up to four bytes and a status byte. A status byte below `0x80` reuses the previous status.
A tempo event (meta type `0x51`) sets the microseconds per quarter note, 500000 until one occurs.

## In the engine

The asset browser's music entry shows the tracks with their event counts and the length in seconds. It does not play
the file. These inputs are unreadable, and the browser names the reason:

- a bad header tag, a header length other than 6, or a bad track tag;
- a chunk past the end of the file, or a missing track;
- an event cut short by the end of its chunk;
- a tempo event whose length is not 3, named with its track and its length. A tempo holds 3 bytes, so another length
  is malformed. This is the engine's choice: the program's own event checks are not read.

A division of 0 gives a length of 0, which is also the engine's choice. The install's file holds one tempo event, of
length 3, so it reads with its length.
