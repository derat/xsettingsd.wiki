---


## Getting a precompiled binary

If you don't want to compile xsettingsd yourself, you may be able to use a binary package from [from the project's Downloads page](http://code.google.com/p/xsettingsd/downloads/list).  After downloading the appropriate file for your system, install it by running:

```
sudo dpkg -i [filename]
```

If there are missing dependencies, you can install them with:
```
sudo apt-get install [package1] [package2] ...
```

Then, skip to the **Configuration** section.

## Getting the source code

xsettingsd's source code is located [at GitHub](http://github.com/derat/xsettingsd) and can be fetched by running:

```
git clone git://github.com/derat/xsettingsd.git·
```

On Debian and Ubuntu systems, [git](http://git-scm.com/) can be installed by running:

```
sudo apt-get update
sudo apt-get install git-core
```

If you don't want to use git to fetch the most recent version of the source, snapshots can be downloaded [from the project's Downloads page](http://code.google.com/p/xsettingsd/downloads/list).

## Building the program

Compiling xsettingsd requires [SCons](http://www.scons.org/), [g++](http://gcc.gnu.org/), and Xlib.  You should be able to install this software on a Debian or Ubuntu system by running:

```
sudo apt-get install scons g++ libstdc++-dev libx11-dev
```

To compile the `xsettingsd` and `dump_xsettings` binaries, move to the directory where the source is located and run:
```
scons xsettingsd dump_xsettings
```

## Configuration

You may wish to dump your existing settings to use as a starting point.  To do this, check that `gnome-settings-daemon` (or another program that implements XSETTINGS) is running and run the `dump_xsettings` program.  Your current settings should be printed to `stdout` in `xsettingsd`'s configuration format.  To use this as your initial configuration, redirect the output of the program:

```
./dump_xsettings >~/.xsettingsd
```

At startup, xsettingsd reads its configuration from `$HOME/.xsettingsd` by default.  If it encounters any errors, it exits; otherwise it becomes the XSETTINGS manager on all screens.  After modifying the `.xsettingsd` file, you can trigger a configuration reload by sending a `HUP` signal to xsettingsd, e.g.

```
killall -HUP xsettingsd
```

If there in a problem with the new configuration, xsettingsd will continue using the previous version.

The format for the configuration file is simple.  Setting names and their corresponding values are whitespace-separated, with at most one setting per line.

  * Integer values appear as bare decimal numbers.
  * String values are double-quoted.
  * Color values are `(R, G, B, A)` or `(R, G, B)` tuples, where each value ranges between 0 and 65535 (omitting the alpha value results in full opacity).
  * Full-line comments can be started with a `#` character.

Here is an example `.xsettingsd` file:
```
# Configure our fonts.
Xft/Antialias 1
Xft/HintStyle "hintfull"
Xft/Hinting 1
Xft/RGBA "none"
Xft/lcdfilter "none"

# Create a color setting (haven't seen these used anywhere, though).
MyFavoriteColor (33667, 48059, 38036, 32768)  # not really my favorite!

EscapedQuote "here's how to put a \" in a string!"
```

For a list of some common settings, see the [Settings](Settings.md) page.
## Running

If you are using a `~/.xsession` file to control which programs are executed when you start an X session, you can add the following near the top of it:

```
/path/to/xsettingsd &
```

## Other Notes

Some applications (e.g. Firefox 3) don't seem to use XSETTINGS to control text rendering.  You can try additionally putting something like the following in `~/.fonts.conf`:

```
<?xml version="1.0"?>
<!DOCTYPE fontconfig SYSTEM "fonts.dtd">
<fontconfig>
  <match target="font" >
    <edit mode="assign" name="rgba">
      <const>none</const>
    </edit>
  </match>
  <match target="font" >
    <edit mode="assign" name="hinting">
      <bool>true</bool>
    </edit>
  </match>
  <match target="font" >
    <edit mode="assign" name="hintstyle">
      <const>hintfull</const>
    </edit>
  </match>
  <match target="font" >
    <edit mode="assign" name="antialias">
      <bool>true</bool>
    </edit>
  </match>
</fontconfig>
```

and in `~/.Xresources` or `~/.Xdefaults`:

```
Xft.antialias:          1
Xft.hinting:            1
Xft.rgba:               none
Xft.hintstyle:          hintfull
```

(Tweak the values to your own preferences, of course.)