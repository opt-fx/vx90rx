# VX90rx

A browser patch editor and librarian for the Akai VX90 and AX73 synthesisers. It holds a bank of 100 patches, edits every parameter with knobs laid out like the panel, generates and mutates sounds, keeps a library of any number of patches, and talks to the synth over MIDI.

**Status: first release (v0.1). Please report what you find.** It has been used by its author with one VX90. The tape conversion (tape audio to patches and back) has only been checked against generated test recordings and has not yet been tried on a unit, and much of the app has been checked against its built-in Demo unit.

> **Full functionality needs the VX90rx OS firmware**, a custom firmware for the VX90 written by OPT. Without it you can still edit, organise and save banks, restore the factory bank and convert tape audio. Live control, reading and storing patches on the unit, Mono, the LFO trigger and the arpeggiator need VX90rx OS. With a third-party firmware that answers controllers, live control works for the parameters it supports.

## Offline use (a computer that never connects to the internet)

The app is one self-contained file, so it runs from a local copy. On another computer, open `index.html` in this repository and use the download button at the top right of the file view, then copy the file across (for example on a USB stick) and open it in Chrome or Edge. The installed-app route needs one visit online and cannot be moved between computers.

## Quick start

1. Open the page in **Chrome or Edge**, which have Web MIDI (needed for a real synth). It also works as an installed app (use the install button) and then opens offline.
2. Press **Demo unit** to try everything with a pretend VX90, or choose the MIDI ports and **Connect** for a real one.
3. **Open bank…** loads a 100-patch `.syx` file (5205 bytes), or edit the empty bank. **Save bank (.syx)** writes one that the synth or any SysEx librarian can load.

## What it does

- **Bank.** 100 patches with names. Open, save, copy, paste, swap by dragging, undo, and restore the factory patch or the whole factory bank (one copy of the factory patches is built into the app).
- **Editor.** Every value of a patch, grouped like the panel, with the envelopes drawn.
- **Generate and Mutate.** A new random sound in a chosen style, or a nudge of the current one. Lock any knob or section to keep it.
- **Library.** Any number of patches in the browser, with search, tags and sort, and Export and Import of the library. Drag patches between the library and the bank.
- **Tape conversion.** Turns a tape recording (WAV or MP3) of a bank into patches in the library, and writes the app's bank as tape audio, so a stock unit can load it with TAPE, LOAD.
- **Unit (MIDI).** With VX90rx OS: moving a control sends its controller, patches can be read from and stored to the unit one at a time, the whole bank can be read or restored, and the arpeggiator and Mono mode are set from the page.

## Notes

- Some USB-to-MIDI paths cut long System Exclusive messages (one sequencer's did). A Midihub or a direct interface worked for the author. If replies go missing, try a different path.
- Banks and the library are kept in your browser. Use **Save bank** and **Export** before clearing browser data.
- The unit must be in normal mode (not TAPE) to answer, and Memory Protect must be off to store.

## Credits and licence

Built by OPT. Released under the GNU General Public License v3 (see `LICENSE`). Akai, VX90 and AX73 are trademarks of their owners; this project is not affiliated with them.
