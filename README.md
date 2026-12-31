# cdsl: design, looks

**The shared visual base as data.**

| | |
|---|---|
| Family | design (`cds`, content design system): what is made to last and what generators draw from |
| Letter | `l`, looks |
| Belongs here | colour roles, typefaces and scales, spacing rhythm, corners and borders, and elevation depth that other visual designs build on |
| Serves | everything seen |
| Does not belong here | brand character and marks (`cdsb`); page grids and margins (`cdsp`); UI components and states (`cdsu`); charts and diagrams (`cdsg`); pictures (`cdsi`); motion (`cdsm`); web design layouts (`cdsw`); studies (`cdse`); anything made per request (`cgs`) |

## Layout

| Path | Holds |
|---|---|
| [form.toml](form.toml) | what can be decided |
| [guide.md](guide.md) | how to describe one well |
| [entries/](entries/README.md) | one folder per look (`entry.toml`, `words.md`, `examples/`; nested folders are sublevels). None yet: names and content are the project owner's |
| [shared/](shared/README.md) | shared modifiers combined with any entry. None yet |
| [fonts/](fonts) | the shelf: the files of the fonts that looks and brands name, one folder per family, free fonts only |

`cds check .` checks this repository; `cds` comes from <https://git.corbet.ch/corbet-design/cln-cds>.

The layout is the same in every category (`cds/docs/LAYOUT.md`); the idea behind it is in `cds/docs/CONCEPT.md`, and how descriptions improve is in `cds/docs/LOOP.md`.
