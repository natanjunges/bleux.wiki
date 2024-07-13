The customizations made to bleUX are abstracted as features, which can be independently enabled/disabled at users' need. The `bleux-features` package contains all scripts to enable/disable them. At install, the system comes with a set of features enabled by default, and the rest are disabled by default.

## Replace

### Core technologies

#### Package manager frontend
The standard `libapt-pkg` frontend experience provided by `apt` can be too low-level and hard to understand. `nala` provides a more user-friendly alternative, as well as more advanced features that make package managing both powerful and easy.

| Feature | Enabled by default       | Command to enable         | Command to disable         |
|:--------|:------------------------:|:--------------------------|:---------------------------|
| `apt`   | <ul><li>- [ ] </li></ul> | `sudo feature enable apt` | `sudo feature disable apt` |
| `nala`  | <ul><li>- [x] </li></ul> | `sudo feature add nala`   | `sudo feature remove nala` |

#### Sandboxed package format
As much as `snap` works really well in embedded environments, its support in desktop environments is average at best. `flatpak`, on the other hand, is focused on providing the best experience in desktop environments, being supported by the Freedesktop project.

| Feature   | Enabled by default       | Command to enable          | Command to disable            |
|:----------|:------------------------:|:---------------------------|:------------------------------|
| `flatpak` | <ul><li>- [x] </li></ul> | `sudo feature add flatpak` | `sudo feature remove flatpak` |
| `snap`    | <ul><li>- [ ] </li></ul> | `sudo feature add snap`    | `sudo feature remove snap`    |

#### Audio/media server
`pulseaudio` is the general purpose audio server developed by the Freedesktop project. Even though, its support is limited in more demanding use cases, such as professional sound producing, where a real-time, low-latency system is required. `pipewire` not only provides better support for those use cases, but it also handles other types of media streams and aims at being more compatible with `flatpak` and `wayland`.

| Feature      | Enabled by default       | Command to enable             | Command to disable               |
|:-------------|:------------------------:|:------------------------------|:---------------------------------|
| `pipewire`   | <ul><li>- [x] </li></ul> | `sudo feature add pipewire`   | `sudo feature remove pipewire`   |
| `pulseaudio` | <ul><li>- [ ] </li></ul> | `sudo feature add pulseaudio` | `sudo feature remove pulseaudio` |

### Old GNOME apps with new ones

#### Music player

| Feature       | Enabled by default       | Command to enable              | Command to disable                |
|:--------------|:------------------------:|:-------------------------------|:----------------------------------|
| `gnome-music` | <ul><li>- [x] </li></ul> | `sudo feature add gnome-music` | `sudo feature remove gnome-music` |
| `rhythmbox`   | <ul><li>- [ ] </li></ul> | `sudo feature add rhythmbox`   | `sudo feature remove rhythmbox`   |

#### Terminal emulator

| Feature          | Enabled by default       | Command to enable                 | Command to disable                   |
|:-----------------|:------------------------:|:----------------------------------|:-------------------------------------|
| `gnome-console`  | <ul><li>- [x] </li></ul> | `sudo feature add gnome-console`  | `sudo feature remove gnome-console`  |
| `gnome-terminal` | <ul><li>- [ ] </li></ul> | `sudo feature add gnome-terminal` | `sudo feature remove gnome-terminal` |

#### Text editor

| Feature             | Enabled by default       | Command to enable                    | Command to disable                      |
|:--------------------|:------------------------:|:-------------------------------------|:----------------------------------------|
| `gedit`             | <ul><li>- [ ] </li></ul> | `sudo feature add gedit`             | `sudo feature remove gedit`             |
| `gnome-text-editor` | <ul><li>- [x] </li></ul> | `sudo feature add gnome-text-editor` | `sudo feature remove gnome-text-editor` |

#### Image viewer

| Feature         | Enabled by default       | Command to enable                | Command to disable                  |
|:----------------|:------------------------:|:---------------------------------|:------------------------------------|
| `eog`           | <ul><li>- [ ] </li></ul> | `sudo feature add eog`           | `sudo feature remove eog`           |
| `flatpak loupe` | <ul><li>- [x] </li></ul> | `sudo feature add flatpak loupe` | `sudo feature remove flatpak loupe` |

#### Camera

| Feature            | Enabled by default       | Command to enable                   | Command to disable                     |
|:-------------------|:------------------------:|:------------------------------------|:---------------------------------------|
| `cheese`           | <ul><li>- [ ] </li></ul> | `sudo feature add cheese`           | `sudo feature remove cheese`           |
| `flatpak snapshot` | <ul><li>- [x] </li></ul> | `sudo feature add flatpak snapshot` | `sudo feature remove flatpak snapshot` |

### Non-GNOME apps with GNOME ones

#### Remote desktop viewer

| Feature             | Enabled by default       | Command to enable                    | Command to disable                      |
|:--------------------|:------------------------:|:-------------------------------------|:----------------------------------------|
| `gnome-connections` | <ul><li>- [x] </li></ul> | `sudo feature add gnome-connections` | `sudo feature remove gnome-connections` |
| `remmina`           | <ul><li>- [ ] </li></ul> | `sudo feature add remmina`           | `sudo feature remove remmina`           |

#### Software store

| Feature           | Enabled by default       | Command to enable                  | Command to disable                    |
|:------------------|:------------------------:|:-----------------------------------|:--------------------------------------|
| `gnome-software`  | <ul><li>- [x] </li></ul> | `sudo feature add gnome-software`  | `sudo feature remove gnome-software`  |
| `snap snap-store` | <ul><li>- [ ] </li></ul> | `sudo feature add snap snap-store` | `sudo feature remove snap snap-store` |

### Non-GNOME apps with flatpaks

#### Firefox

| Feature           | Enabled by default       | Command to enable                  | Command to disable                    |
|:------------------|:------------------------:|:-----------------------------------|:--------------------------------------|
| `flatpak firefox` | <ul><li>- [x] </li></ul> | `sudo feature add flatpak firefox` | `sudo feature remove flatpak firefox` |
| `snap firefox`    | <ul><li>- [ ] </li></ul> | `sudo feature add snap firefox`    | `sudo feature remove snap firefox`    |

#### LibreOffice

| Feature               | Enabled by default       | Command to enable                      | Command to disable                        |
|:----------------------|:------------------------:|:---------------------------------------|:------------------------------------------|
| `flatpak libreoffice` | <ul><li>- [x] </li></ul> | `sudo feature add flatpak libreoffice` | `sudo feature remove flatpak libreoffice` |
| `libreoffice`         | <ul><li>- [ ] </li></ul> | `sudo feature add libreoffice`         | `sudo feature remove libreoffice`         |

#### Thunderbird

| Feature               | Enabled by default       | Command to enable                      | Command to disable                        |
|:----------------------|:------------------------:|:---------------------------------------|:------------------------------------------|
| `flatpak thunderbird` | <ul><li>- [x] </li></ul> | `sudo feature add flatpak thunderbird` | `sudo feature remove flatpak thunderbird` |
| `thunderbird`         | <ul><li>- [ ] </li></ul> | `sudo feature add thunderbird`         | `sudo feature remove thunderbird`         |

#### Transmission

| Feature                | Enabled by default       | Command to enable                       | Command to disable                         |
|:-----------------------|:------------------------:|:----------------------------------------|:-------------------------------------------|
| `flatpak transmission` | <ul><li>- [x] </li></ul> | `sudo feature add flatpak transmission` | `sudo feature remove flatpak transmission` |
| `transmission`         | <ul><li>- [ ] </li></ul> | `sudo feature add transmission`         | `sudo feature remove transmission`         |

## Remove

### GNOME Shell extensions

### GNOME recommended apps

### GNOME suggested apps