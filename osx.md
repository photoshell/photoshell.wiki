## About

These instructions were compiled using OS X Yosmite (10.10.2) and making heavy use of [Homebrew][homebrew] and using Python 2 (it's generally recommended to use Python 3 with PhotoShell). Your mileage may vary.

## Dependencies

  - [XQuartz][xq] (`brew install Caskroom/cask/xquartz`)
  - [GTK+][gtk+] (`brew install gtk+`)
  - [PyGObject][pygi] (`brew install pygobject`)

## Installation

Once you have all the dependencies installed, try a `make run`. If you get errors complaining about `gi.repository` missing, you'll want to make sure PyGObject is installed correctly (brew doesn't put it in your python lib path by default). Either add it to your lib path, or stick it in one of the directories listed under:

```python
import sys
echo(sys.path)
```

If you get something complaining about Pixbuf, try setting the environment variable:

```sh
export GDK_PIXBUF_MODULEDIR="/usr/local/lib/gdk-pixbuf-2.0/2.10.0/loaders"
```

[homebrew]: http://brew.sh/
[xq]: https://xquartz.macosforge.org
[gtk+]: http://www.gtk.org/download/macos.php
[pygi]: https://wiki.gnome.org/action/show/Projects/PyGObject


... More to come.