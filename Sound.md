# sound
## Constructors

sound.new([notes]) - Returns a new sound object with the specified notes.

sound.load(data) - Loads a song from a string in .nlf format and returns the result.

sound.loadFile(path) - Loads a song from a .nlf file and returns the result.

## Methods
sound:addBreak() - Pushes an empty note to the song.

sound:addNote(note, instrument) - Pushes a note to the song.

## Static Methods

sound.connect(side) - Connect to a command block at the specified side. Use this if not running through a command computer.

sound.playNote(note) - Plays specified note in the format {note = (number), instrument = string}.

sound.playSound(sound) - Plays specified sound.

# Notes

List of available notes, for use with sound:addNote and sound.playNote. Use as notes["F#"]. sound:addNote will also accept strings.

# .nlf format

NLF stands for Note List File. It follows this format:
(In bytes)

First byte: Notes per second

The rest: Notes

Notes are in number format * 100 (maximum \200). If number is from 201 and 206, will instead set the current instrument to that.

First note MUST be an instrument, else the song won't play at all.

Instruments, in order:
- bass (guitar)
- bd (bass drum)
- harp (piano)
- hat (click)
- pling (more flushed piano)
- snare (snare drum)