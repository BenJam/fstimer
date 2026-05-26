fstimer
=======

Free, open source software for race timing. See fstimer.org for more information.

fsTimer is written in Python 3 and uses GTK 3 via PyGObject.

## Setup

GTK is a native library, so install it through your system package manager first, then use `uv` for the Python side.

macOS:

    brew install gtk+3 pygobject3 adwaita-icon-theme
    uv sync
    uv run python fstimer.py

Debian/Ubuntu:

    sudo apt install libgtk-3-dev libgirepository1.0-dev libcairo2-dev
    uv sync
    uv run python fstimer.py

If PyGObject fails to build on macOS, point pkg-config at homebrew:

    PKG_CONFIG_PATH="/opt/homebrew/lib/pkgconfig:/opt/homebrew/opt/libffi/lib/pkgconfig" uv sync

Contact admin@fstimer.org if you would like to become a collaborator.
