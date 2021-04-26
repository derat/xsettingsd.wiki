The following table lists some of things that can be configured in GTK+ applications using XSETTINGS.  The **Details** column lists the corresponding properties in the [GtkSettings class](http://library.gnome.org/devel/gtk/unstable/GtkSettings.html).

| **Name** | **Type** | **Description** | **Values** | **Details** |
|:---------|:---------|:----------------|:-----------|:------------|
| `Gtk/CursorThemeName` | string | cursor theme (see also [#23](https://github.com/derat/xsettingsd/issues/23)) | e.g. subdirectories of `/usr/share/icons` | `gtk-cursor-theme-name` |
| `Net/EnableEventSounds` | integer | whether to play event sounds | `0`=no, `1`=yes | `gtk-enable-event-sounds` |
| `Net/EnableInputFeedbackSounds` | integer  | if event sounds are enabled, should they be played in response to input? | `0`=no, `1`=yes | `gtk-enable-input-feedback-sounds` |
| `Net/IconThemeName` | string | icon theme | e.g. subdirectories of `/usr/share/icons` | `gtk-icon-theme-name` |
| `Net/SoundThemeName` | string | sound theme | ? | `gtk-sound-theme-name` |
| `Net/ThemeName` | string | widget theme | e.g. subdirectories of `/usr/share/themes` | `gtk-theme-name` |
| `Xft/Antialias` | integer | text antialiasing | `0`=no, `1`=yes, `-1`=default | `gtk-xft-antialias` |
| `Xft/DPI` | integer  | display DPI | `1024*dots/inch`, `-1`=default | `gtk-xft-dpi` |
| `Xft/HintStyle` | string | text hinting style | `hintnone`, `hintslight`, `hintmedium`, `hintfull` | `gtk-xft-hintstyle` |
| `Xft/Hinting` | integer | text hinting | `0`=no, `1`=yes, `-1`=default | `gtk-xft-hinting` |
| `Xft/RGBA` | string | text subpixel rendering | `none`, `rgb`, `bgr`, `vrgb`, `vbgr` | `gtk-xft-rgba` |