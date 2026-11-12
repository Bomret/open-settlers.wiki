
# Text files

The install holds the game's texts as one file per language in `loca/`: `eng.txt`, `ger.txt`, and `fre.txt`.
This page covers how the game reads one and which lines it accepts. It does not cover what each text says or
where the game shows it. The rule note `docs/rules/text-files.md` in the repository is the source.

## Which file the game reads

The language setting picks one row of a language table. Each row names an archive and a text file of one
language. Loading fails when the file cannot be opened. The game does not check that the file is complete: it
asks for 224 fixed keys one after another, and the three files of the reference install hold exactly those
224 keys. A file that lacks one of them most likely crashes the game when it loads (inferred from the code,
not observed). A text file for a mod therefore carries all 224 keys.

## The line format

The game reads the file one line at a time into a buffer of 256 bytes.

- **Line end.** A line ends at a line feed or at a carriage return. A carriage return followed by a line feed
  is one line end. The last line needs no line end. A Ctrl-Z byte ends the file (inferred).
- **Too long.** A line of 255 bytes or more before its line end overruns the buffer. The range-check failure
  ends the process, and the game loads no key from that file. Keep every line to 254 bytes or fewer.
- **Too short.** A line of fewer than 5 bytes is skipped. An empty line is one of these.
- **Key.** The key is everything before the first equals sign on the line, spaces included. A line without an
  equals sign is skipped.
- **Value.** The value is what lies between the first double quote after the equals sign and the next double
  quote, spaces and all, and may be empty. Anything between the equals sign and the first quote, and
  everything after the second quote, is ignored. A line without both quotes is skipped.
- **Text.** The game works on bytes. The files of the reference install hold ASCII only.
- **A zero byte** ends what the game sees of a line.

A line is skipped when it is too short or lacks the equals sign or a quote. A skipped line leaves no message
and does not stop the reading of later lines. A too-long line is not skipped: it ends the process.

## Keys and lookup

Each pair goes into an ordered map from key to value. A key that appears again replaces the earlier value, so
the last line of that key wins. The lookup compares keys byte by byte and is case-sensitive.

## In Open Settlers

The asset check reports every line the game would skip as a failure of its file, because a skipped line in a
shipped file is a defect. The browser shows one table of all keys, one value column per language, with an
empty cell where a language lacks the key. The browser goes on after a too-long line. Its table therefore shows
the keys of such a file, though the game loads none of them.
