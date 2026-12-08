# st

st is a simple terminal emulator for X which sucks less.

## Status

Maintained.

## Requirements

In order to build st you need the Xlib header files, pkg-config, fontconfig, and freetype2.

This is a fork of http://git.suckless.org/dwm patched for my needs.

## Patches

* `st-drag-n-drop-0.9.2.diff`
* `st-expected-anysize-0.9.diff`
* `st-scrollback-0.9.2.diff`

## Build

Edit `config.mk` to match your local setup (st is installed into the /usr/local namespace by default).

Afterwards enter the following command to build and install st (if necessary as root):

    make clean install

## Run

If you did not install st with make clean install, you must compile the st terminfo entry with the following command:

    tic -sx st.info

See the man page for additional details.

## Layout

* `st.c`, `st.h`: Core terminal logic
* `x.c`, `win.h`: X11 and window management logic
* `Makefile`, `config.mk`: Build configuration
* `st.1`: Manual page

## License

MIT/X Consortium License.

## Credits

Based on Aurélien APTEL <aurelien dot aptel at gmail dot com> bt source code.
