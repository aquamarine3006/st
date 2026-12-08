# st

st is a simple terminal emulator for X which sucks less.

## Status

Maintained.

## Requirements

* Xlib header files
* pkg-config
* fontconfig
* freetype2

## Build

Edit `config.mk` to match your local setup, then:

    make clean install

## Run

    st

## Layout

* `st.c`, `st.h`: Core terminal logic
* `x.c`, `win.h`: X11 and window management logic
* `Makefile`, `config.mk`: Build configuration
* `st.1`: Manual page

## License

MIT/X Consortium License.
