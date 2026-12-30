# DXF Cleaner

Windows tool that cleans "polluted" DXF exports (e.g. Adobe Illustrator) so cutting
software gets continuous straight lines and **true arcs** instead of splines that it
breaks into point-to-point moves.

Source: [vashz/dxf-cleaner](https://github.com/vashz/dxf-cleaner) (formerly
`vashz/nhl-dxf-converter`; GitHub redirects the old name, and an existing clone can switch
with `git remote set-url origin https://github.com/vashz/dxf-cleaner.git`).

## See it in action

An Illustrator profile exported as two splines comes out as four lines, four arcs and one
circle, within 0.0055 mm of the original, ready to export as an R12 DXF.

![A cutting head follows a drawing made of two splines and stops at every point. After Clean Up the same drawing is four lines, four arcs and one circle, measured within 0.01 mm, and the head cuts it in one smooth move.](assets/dxf-cleaner-promo.webp)

## Workflow

1. **Open DXF** (or drag & drop a file onto the window)
2. **Clean Up**
3. Compare **Before** (left) and **After** (right). Pan/zoom is shared between both views.
4. **Export DXF** (saves `<name>_clean.dxf` next to the original by default). If the result
   still has open paths, it first warns that nesting software will reject them unless they
   are marking lines, and asks whether to export anyway. `dxf-clean` prints the same warning
   to stderr and still writes the file. If you change a Clean Up setting, run **Clean Up**
   again to re-enable **Export DXF**.

## What Clean Up does

| Input | Result |
|---|---|
| SPLINE (Bezier/NURBS, incl. rational) | straight segments → LINE, curved → true ARCs (biarc fitting, tangent-continuous) |
| Densely tessellated LWPOLYLINE / POLYLINE | collinear points merged into lines, point runs on a circle fitted as arcs |
| Illustrator circles (4 Bezier quarters) / tessellated circles | one CIRCLE |
| LINE / ARC / CIRCLE / ELLIPSE / bulged polylines | kept; collinear lines and co-circular arcs merged |
| Pieces whose ends touch (within *Join gap*) | joined into one continuous (closed) path: the ends meet halfway, or, if that would move the shape more than the *Tolerance*, a short straight bridge fills the gap |
| Duplicate geometry | removed |
| HATCH fills, TEXT, dimensions, points… | ignored (listed under "Ignored") |
| Paper space (title blocks, borders), invisible entities, layers that are off or frozen | left out of the cut (listed under "Ignored", e.g. `LINE (paper space)`, `CIRCLE (layer off)`) |
| Blocks (INSERT) | exploded with their transform |

Every result is checked against samples of the original geometry: no point moves more than
the **Tolerance** (default 0.05 mm). The achieved max deviation is shown, in mm.

The Tolerance and Join gap are always mm, whatever units the drawing is in: Clean Up converts them
from the drawing's `$INSUNITS`, and the cleaned file keeps the drawing's own units. A drawing that
names no units is treated as mm, and staff are told (a note next to the file name in the window, a
`warning:` line from `dxf-clean`). See `docs/adr/0001-tolerance-is-in-mm.md`.

Output is an R12 (AC1009) DXF, the format nearly every CAM/cutting package reads, with either
continuous `POLYLINE`s carrying arc bulges (recommended) or separate `LINE`/`ARC` entities.
Full circles are always written as `CIRCLE`.

## Build

```powershell
cargo build --release
```

Produces `target\release\dxf-cleaner.exe` (GUI) and `target\release\dxf-clean.exe` (command line):

```powershell
dxf-clean input.dxf [-o output.dxf] [--tol <mm, default 0.05>] [--join <mm, default 0.05>] [--no-join] [--lines-arcs] [--origin] [--keep-duplicates] [--layer0]
```

Without `-o` it writes `<name>_clean.dxf` beside the input. The switches match the window's settings: `--no-join` turns off "Join touching paths", `--lines-arcs` exports separate LINE / ARC entities, `--origin` moves the drawing to 0,0, `--keep-duplicates` turns off "Remove duplicate geometry", and `--layer0` puts everything on layer 0. `dxf-clean --help` prints the same list.

A mistake on the command line stops the run before anything is read or written: no input file, an unknown switch, a second input file, `-o` without a file name, or `--tol` / `--join` without a number. So does a `--tol` of 0 or less, or a negative `--join`. `dxf-clean` prints `error: …` naming the argument, then the usage line, and exits with code 2. Read or write failures exit with code 1.

## Packaging

```powershell
powershell -ExecutionPolicy Bypass -File .\package.ps1
```

Runs the tests, builds everything and writes to `dist\`:

- `nhl-dxf-cleaner-setup-<version>.exe`: one-file installer. Installs for the current
  Windows user only (no admin rights) to `%LOCALAPPDATA%\Programs\DXF Cleaner`, adds
  Desktop and Start-menu shortcuts and an "Apps & features" entry for uninstalling.
  Running a newer setup updates in place, including an install from before 0.2.0 under the
  old name "DXF Converter" (its folder and shortcuts are removed); an older setup asks
  before downgrading (and refuses in quiet mode). Setup and uninstall refuse to run while the app is open.
  `/quiet` installs silently; `uninstall.exe /uninstall [/quiet]` (in the install folder)
  removes it.
- `nhl-dxf-cleaner-<version>-portable.zip`: unzip and run, nothing installed. Holds both
  exes, a short `READ ME.txt` and the licence as `LICENSE.txt`.

The executables are not code-signed, so Windows SmartScreen may show "Windows protected
your PC" the first time: click **More info → Run anyway**.

The icon is generated by `assets/build_icon.py` (needs Inkscape) into `assets/icon.ico`
(embedded in the exes) and `assets/icon-256.png` (window icon).
### Releasing a new version

1. Bump `version` in the root `Cargo.toml`; the setup exe and the "Apps & features" entry take
   their version from it. Run `cargo build --release` and commit the updated `Cargo.lock` too:
   `package.ps1` builds with `--locked` and stops when a lock file is out of date.
2. Merge that to `main`. CI builds it and puts a draft on the
   [releases page](https://github.com/vashz/dxf-cleaner/releases) with the setup exe, the
   portable zip and starter notes. Later merges update the draft's files and keep your notes.
3. Try the setup from the draft, edit the notes and click **Publish release**.

## Tests

```powershell
cargo test
```

`tests/fixtures/illustrator_polluted.dxf` is a real Illustrator export (2 splines + 2 hatches);
the test checks it becomes two closed 8-segment outlines like `tests/fixtures/manual_fix.dxf`.

## License

MIT, see [LICENSE](LICENSE).
