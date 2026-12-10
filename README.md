# PLEDIT — a code editor for the HP Prime

A PPL code editor that runs on the calculator itself, made for its keyboard and touch screen.

- Syntax highlighting and line numbers
- Completion while typing (keywords, instructions, names declared in your file)
- **Toolbox**: every instruction, by category, with arguments and a description; digits insert, Alpha searches
- **Template**: `IF`, `FOR`, `WHILE`, `REPEAT`, `CASE`, `IFERR`, function and `LOCAL` blocks
- **Vars**: names declared in the file
- **Menu**: action menu driven by digits (copy, cut, paste, undo, redo, find, go to, save, file)
- Undo / redo, find, jump to the other end of a block, comment a line
- Touch: tap to place the cursor, drag or flick to scroll, scrollbar, long press for a line menu
- Help screen with sections (press **Help** in the editor)

No vim modes: it always types, and every command is on a calculator key.

## Install

**With [PrimeLink](https://github.com/AnCarsenat/PrimeLink):** open *Community*, search **PLEDIT** and
send the app (or the plain program). From the command line, build the app file and send it:

```
python3 make_app.py
primelink push PLEDIT.hpapp
```

**As a program:** send `PLEDIT.ppl` and run `PLEDIT` from the Program catalog.

Then open **Apps → PLEDIT** and pick a program to edit. Stuck? The **On** key stops any running
program.

## Keys (short version)

| Key | Action |
|---|---|
| Alpha / Shift+Alpha | capitals / small letters (twice: lock), like the calculator |
| arrows, Shift+arrows | move; line start/end, page up/down |
| Home / Apps | first / last line |
| CAS | go to line |
| Plot | other end of the block |
| Symb / Num | find / next |
| Toolbox / Template / Vars | insert an instruction / a block / a name |
| x t θ n | undo |
| View | comment / uncomment line (cycles completions while they show) |
| Menu | actions (accepts the completion while one shows) |
| Esc | cancel; with nothing to cancel: quit (asks to save) |

## Files

- `PLEDIT.ppl` — the source
- `PLEDIT.hpappdir/` — the app in Connectivity Kit layout (app data, note, program source)
- `make_app.py` — rebuilds `PLEDIT.hpappdir/` (`--appdir .`) and a single `PLEDIT.hpapp` from the source
- `app-template.bin` — the plain app definition the app is built on

## License

GPL-3.0, see `LICENSE`.
