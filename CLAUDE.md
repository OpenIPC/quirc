# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

OpenIPC's fork of [quirc](https://github.com/dlbeer/quirc), a dependency-free C QR-code recognition library, cut down for IP cameras: it builds only the static `libquirc.a` and `qrscan`, a command-line tool that reads QR codes from JPEG snapshots.

`README.md` is still mostly upstream's. The demos, `qrtest`, `inspect`, `libquirc.so` and PNG support it describes were removed here; its "OpenIPC build", "Library use" and "Compile-time options" sections are accurate for this fork.

`lib/` is the same as upstream's; fix library bugs there first where possible. Merge an upstream sync PR with a merge commit, never squash or rebase: the next sync needs the shared history.

## Commands

```sh
make                  # libquirc.a and qrscan (qrscan needs the libjpeg headers)
make libquirc.a       # library only, no libjpeg needed
make overflow_test && ./overflow_test   # the only test: image size arithmetic, silent on success
make clean
make DESTDIR=... install   # run `make` first: install depends only on libquirc.a, but also copies qrscan
```

- Cross-compile by setting `CC`, `AR`, `CFLAGS` and `LDFLAGS`. The Makefile calls plain `ranlib`, not a configurable one.
- The Makefile does not track header dependencies: run `make clean` after changing a `.h` file or `CFLAGS`.
- Setting `CFLAGS` replaces the default `-O1 -Wall -fPIC`; repeat those flags when adding a `-D` option.
- There is no linter, and `overflow_test` does not cover recognition or decoding. Check a change by running `qrscan` on JPEGs that contain QR codes:

```sh
./qrscan a.jpg b.jpg  # codes found / decoded per file, plus a total
./qrscan -v a.jpg     # decoded data and metadata
./qrscan -d a.jpg     # dump the sampled cell grid, to tell recognition problems from decoding ones
./qrscan -p a.jpg     # payload only, for scripts
```

`qrscan` silently skips anything that is not a regular file named `.jpg`/`.jpeg` (symlinks included), and `-p` prints decode errors to stdout too (`  ERROR: ...`).

## Architecture

Decoding has two independent stages, joined by the flat `struct quirc_code` (a cell bitmap plus corners):

1. **Identification** (`lib/identify.c`), which works on `struct quirc`. The caller writes grayscale pixels into the buffer from `quirc_begin`; `quirc_end` then runs the whole pipeline: Otsu threshold → per-row scan for finder patterns ("capstones"), confirmed by flood-filling regions → grouping capstones in threes into grids → alignment pattern search and perspective fitting. `quirc_extract` samples one grid into a `quirc_code`.
2. **Decoding** (`lib/decode.c`), which needs no `struct quirc`: format info → unmask and read bits → Reed-Solomon correction per block → payload segments, into `struct quirc_data`. `lib/version_db.c` holds the per-version block and alignment tables.

On `QUIRC_ERROR_DATA_ECC`, callers retry after `quirc_flip` to handle mirrored codes; `qrscan` does this in two places in `scan_file`.

`bin/qrscan.c` is the CLI; `bin/dbgutil.c` holds the JPEG loader and the dump helpers.

### Memory constraints

The targets are boards with as little as 64 MB of RAM, so peak memory matters:

- With the default `QUIRC_MAX_REGIONS` (254), pixel labels are one byte and `q->pixels` aliases `q->image`: `quirc_end` overwrites the input picture, and the buffer must not be freed twice. Values of 255 and up (max 65534, meant for large images) switch to a separate 16-bit buffer, tripling per-pixel memory. Code touching `pixels` must work in both modes (`QUIRC_PIXEL_ALIAS_IMAGE`).
- `load_jpeg` has libjpeg downscale while decoding, so that a picture never exceeds `MAX_PIXELS` (1920x1080 worth, any shape). Full-size sensor snapshots got `qrscan` OOM-killed on a camera. The scaling loop must also work with libjpeg 6b, which only scales by 1/2, 1/4 and 1/8.
- Only `quirc_new` and `quirc_resize` allocate memory in the library.
