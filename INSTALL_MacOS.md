# Installing Magic on macOS (tested on macOS 15.8 / Intel, Homebrew Tcl 9.1 + self-built X11 Tk)

## 0. Read this first: Tk must be an X11 build

Magic's Tk driver is not an Aqua (Cocoa) client. It opens the Tk window and then
talks **Xlib directly** to the same `Display`:

```c
/* graphics/grTk1.c, GrTkIconUpdate() */
XSetClassHint( grXdpy, wind, &class);

/* graphics/grTCairo1.c, GrTCairoCreate() */
tcairodata->surface = cairo_xlib_surface_create(grXdpy, ...);
```

On macOS, `Tk_Display()` only returns a real X connection when Tk itself was
built with `--with-x` (i.e. against XQuartz). Homebrew's `tcl-tk` is an **Aqua**
build (`tkConfig.sh` has `TK_XINCLUDES=''`, `TK_XLIBSW=''`, the dylib links
Cocoa/AppKit and no libX11), so `Tk_Display()` hands back a dummy `Display` and
the first Xlib call that needs a socket dies:

```
EXC_BAD_ACCESS / SIGSEGV in libxcb: xcb_take_socket
  <- _XFlush <- XChangeProperty <- XSetClassHint
  <- GrTkIconUpdate <- WindCaption <- DBWloadWindow <- windOpenCmd
```

There is no flag that makes the Aqua build work, and switching the renderer
(`-d CAIRO`) does not help: Tk, CAIRO/TOGL share the same `grXdpy`. **You must
provide a Tk that was built for X11.** Homebrew's *Tcl* is fine and is reused as
is; only Tk has to be compiled.

## 1. Prerequisites

```sh
brew install tcl-tk                   # Tcl 9.1 + tclConfig.sh; its Tk is Aqua and unused
brew install python3                  # scripts/preproc.py, used by the build
brew install --cask xquartz           # X server + the X11 libs/headers
```

`cairo` (and `fontconfig`/`freetype`) do not have to be installed separately:
XQuartz ships its own copies in `/opt/X11/lib`, which is what magic links
against when `--x-libraries=/opt/X11/lib` is given.

Optional: `brew install gnu-sed coreutils` (nicer `sed`/`gdate`; neither is
required — `configure` auto-detects BSD tools).

## 2. Build Tk for X11 (XQuartz)

Reuse Homebrew's Tcl, compile only Tk. `TKVER` must be the version of the
installed `tcl-tk` (`brew info tcl-tk`, and `grep TCL_VERSION
$(brew --prefix tcl-tk)/lib/tclConfig.sh` → e.g. `9.1`).

```sh
TCLPREFIX=$(brew --prefix tcl-tk)          # .../Cellar/tcl-tk/9.1.0
TCLINC=$TCLPREFIX/include/tcl-tk
TKPREFIX=$HOME/.local/opt/tk91-x11         # any writable prefix; do not reuse brew's
TKVER=9.1.0                                # tarball version: must match $TCLPREFIX

mkdir -p ~/src && cd ~/src
curl -L -O https://prdownloads.sourceforge.net/tcl/tk$TKVER-src.tar.gz
tar xzf tk$TKVER-src.tar.gz && cd tk$TKVER/unix
```

> If `curl` fails with http 000, your shell exported `http_proxy`/`https_proxy`
> pointing at a proxy that is not running. Unset them or use
> `curl --noproxy '*'`.

### 2a. Work around a broken path in Homebrew's `tclConfig.sh`

Homebrew builds Tcl in a throw-away directory and leaves
`TCL_SRC_DIR`/`TCL_BUILD_LIB_SPEC` pointing into `/private/tmp/...`, which no
longer exists. Tk's `configure` uses `TCL_SRC_DIR` for its `-I` flags, so the
compiler falls back to the **Tcl 8.5 `tcl.h` bundled in the macOS SDK** and stops
with:

```
tk.h:21:3: error: Tk 9.1 must be compiled with tcl.h from Tcl 9.0 or better
tk.h:198:5: error: unknown type name 'Tcl_Size'
```

Give it a shim directory shaped the way Tk expects:

```sh
SHIM=$HOME/src/tclshim
mkdir -p $SHIM
ln -sfn $TCLINC            $SHIM/generic
ln -sfn $TCLINC            $SHIM/unix
ln -sfn $TCLPREFIX/lib/tcl9.1 $SHIM/library     # Tcl script library (init.tcl)
```

### 2b. Configure

```sh
./configure \
  --prefix=$TKPREFIX \
  --with-tcl=$TCLPREFIX/lib \
  --with-x \
  --x-includes=/opt/X11/include \
  --x-libraries=/opt/X11/lib \
  --enable-shared \
  --disable-aqua \
  --disable-bidi \
  --disable-xft
```

`--with-tcl` wants the directory holding `tclConfig.sh`.
`$(brew --prefix tcl-tk)/lib` and `/usr/local/lib` are the same thing on a
standard Homebrew install (the latter is a symlink into the Cellar).

* `--disable-aqua` — force the X11 backend (the whole point).
* `--disable-bidi` — avoids a HarfBuzz requirement.
* `--disable-xft` — Xft pulls freetype/fontconfig through `pkg-config`;
  mixing Homebrew's and XQuartz's copies produces link errors. Magic uses core
  X fonts, so Xft is not needed.

Replace `TCLDIR` in the generated `Makefile` with the shim (a fresh `configure`
run overwrites it, so re-apply after every re-configure):

```sh
sed -i '' -E "s|^TCLDIR *=.*|TCLDIR   = $SHIM|" Makefile
grep -n '^TCLDIR' Makefile
```

Also make sure `pkg-config` and `make` are the Homebrew/system ones, i.e. start
from a normal login shell (a `PATH` without `/usr/local/bin` makes `configure`
report `pkg-config: command not found`).

### 2c. Build and install

```sh
make -j$(sysctl -n hw.ncpu)
make install
```

If you ever re-run `configure` with different flags, run `make clean` first:
stale objects from the previous backend cause link errors such as
`Undefined symbols: _TkUnixSetXftClipRegion`.

### 2d. Verify

```sh
grep -E '^TK_XINCLUDES|^TK_LIB_SPEC' $TKPREFIX/lib/tkConfig.sh
#   TK_XINCLUDES='-I/opt/X11/include'
#   TK_LIB_SPEC='-L.../tk91-x11/lib -ltcl9tk9.1'

otool -L $TKPREFIX/lib/libtcl9tk9.1.dylib | grep -i x11
#   .../libX11.6.dylib  (must be present)
```

## 3. Configure and build magic

```sh
cd ~/Downloads/magic
TCLPREFIX=$(brew --prefix tcl-tk)

./configure \
  --prefix=$HOME/.local \
  --with-tcl=$TCLPREFIX/lib \
  --with-tk=$HOME/.local/opt/tk91-x11/lib \
  --with-tkincls=$HOME/.local/opt/tk91-x11/include \
  --with-x \
  --x-includes=/opt/X11/include \
  --x-libraries=/opt/X11/lib

make -j$(sysctl -n hw.ncpu)
make install          # installs to ~/.local, no sudo needed
```

Notes:

* `--with-tk` takes the directory that contains **`tkConfig.sh`** (i.e. `lib`),
  not the include directory.
* `scripts/configure_mac` only probes the X11 include/library paths and then
  picks whichever `tcl-tk` Homebrew has, i.e. the **Aqua** Tk. Do not use it for
  a Tk-driver build; use the command above.
* Do not add stale `CFLAGS`/`LDFLAGS` from an older recipe (e.g.
  `/usr/local/opt/icu4c@79`, `/usr/local/opt/openssl@4`); those formulas no
  longer exist and only produce `ld: warning: search path ... not found`.
* `ld: warning: ignoring duplicate libraries: '-lm', '-ltclstub', '-ltkstub'` is
  harmless (the same stub specs appear in `GR_LIBS` and `LDFLAGS`).

Verify that the selected Tk is the X11 one:

```sh
grep -E '^(CFLAGS|LIB_SPECS_NOSTUB|GR_LIBS|WISH_EXE) ' defs.mak | cut -c1-200
#   CFLAGS           ... -I/opt/X11/include ... -I<TKPREFIX>/include ...
#   LIB_SPECS_NOSTUB ... -L<TKPREFIX>/lib ... -ltcl9tk9.1 -L<brew>/lib ... -ltcl9.1
#   GR_LIBS          ... -L/opt/X11/lib -lX11 ... -lcairo ...
#   WISH_EXE         = <TKPREFIX>/bin/wish9.1

otool -L ~/.local/lib/magic/tcl/tclmagic.dylib | grep -E 'X11|tk|Tcl'
#   /opt/X11/lib/libX11.6.dylib ... (must be there)
#   <brew>/lib/libtcl9.1.dylib
#   must NOT list <brew>/lib/libtcl9tk9.1.dylib  (that is the Aqua Tk)
```

## 4. Run

XQuartz must be running before magic starts (it is the X server):

```sh
open -a XQuartz            # once per session; wait a few seconds
export DISPLAY=:0
export PATH="/opt/X11/bin:$PATH"      # if "echo $DISPLAY" is empty in new shells

export TCLLIBPATH=$HOME/.local/opt/tk91-x11/lib
magic
```

The `TCLLIBPATH` line is not optional for the console flavour. `bin/magic` runs
`tkcon.tcl`, which starts a Tk slave interpreter with `package require Tk`. Tcl's
package path contains Homebrew's `lib` directory, so without the line **the Aqua
Tk gets loaded a second time**, and magic then picks up its dummy `Display`:

```
XGetDefault <- grTkLoadFont <- GrTkInit <- x11SetDisplay   (SIGSEGV, 0x1)
```

Alternative that needs no extra environment variable — the terminal becomes the
console, the layout window still opens:

```sh
magic -noconsole
```

## 5. Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `magic` exits with `zsh: segmentation fault` immediately | Aqua Tk selected (or a second copy loaded) | Section 2 + `TCLLIBPATH` above; check `otool -L` |
| `application-specific initialization failed: no display name and no $DISPLAY environment variable` | XQuartz not running / `DISPLAY` unset | `open -a XQuartz`, `export DISPLAY=:0` |
| Layout window opens but stays black | Tk window created on a non-X display | Same as first row: the whole driver needs the X11 Tk |
| `Tk_FreeCursor received unknown cursor argument` panic on startup | magic stored a `NULL` cursor (macOS Aqua cannot build bitmap cursors) and Tk 9 panics on `Tk_FreeCursor(NULL)` | Fixed in `graphics/grTkCommon.c`; on X11 Tk cursors are created normally |
| `tk.h: Tk 9.1 must be compiled with tcl.h from Tcl 9.0 or better` | Tk picked the SDK's Tcl 8.5 header | Section 2a (`TCLDIR` shim) |
| `Undefined symbols: _TkUnixSetXftClipRegion` when linking Tk | stale objects from an Xft-enabled build | `make clean` then rebuild |
| `configure: error: --enable-bidi requires HarfBuzz` | bidi forced on | `--disable-bidi` |
| `brew --prefix tcl-tk` Tk used after `configure` | `--with-tk` missing/wrong | Section 3 |

## 6. Documentation (optional)

`make` also regenerates the PostScript manual from LaTeX when `latex`+`dvips`
are found (Homebrew `tcl-tk` pulls in TeX Live as a dependency on some setups,
or install TinyTeX). If a document fails with

```
Metric (TFM) file not found ... pcrr7t / pcrb7t
```

the TeX installation is missing URW Courier:

```sh
$(brew --prefix)/bin/tlmgr install courier      # or ~/Library/TinyTeX/bin/*/tlmgr install courier
```

Failing documents are not fatal: `make install` falls back to the pre-built
PostScript in `doc/psfiles/`.

## Appendix A: no Homebrew Tcl either (Tcl + Tk 8.6.10 from source)

The same idea, but with both Tcl and Tk built from source into one prefix (this
is the xschem recipe this file used to describe, and it avoids the `TCLDIR` shim
because `tclConfig.sh` then points at a directory that still exists):

```sh
mkdir -p ~/src && cd ~/src
curl -L -O https://prdownloads.sourceforge.net/tcl/tcl8.6.10-src.tar.gz
curl -L -O https://prdownloads.sourceforge.net/tcl/tk8.6.10-src.tar.gz
tar xzf tcl8.6.10-src.tar.gz && tar xzf tk8.6.10-src.tar.gz

cd tcl8.6.10/unix
./configure --prefix=/usr/local/opt2/tcl-tk && make -j8 && make install

cd ../../tk8.6.10/unix
./configure --prefix=/usr/local/opt2/tcl-tk \
    --with-tcl=/usr/local/opt2/tcl-tk/lib \
    --with-x --x-includes=/opt/X11/include --x-libraries=/opt/X11/lib \
    --enable-aqua=no
make -j8 && make install        # check LIB_RUNTIME_DIR = $(libdir) if linking fails

cd ~/Downloads/magic
./configure \
    --with-tcl=/usr/local/opt2/tcl-tk/lib \
    --with-tk=/usr/local/opt2/tcl-tk/lib \
    --with-x --x-includes=/opt/X11/include --x-libraries=/opt/X11/lib
make -j8 && make install
```

With everything in one prefix there is only one Tk on the package path, so
`TCLLIBPATH` is not needed.
