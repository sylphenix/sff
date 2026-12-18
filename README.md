# sff

sff (simple file finder) is a simple, fast, and feature-rich terminal
file manager inspired by nnn and guided by the suckless philosophy.
It aims to provide a reliable, efficient, and user-friendly
file management experience with high extensibility.


## Screenshots

![sff screenshot](https://codeberg.org/repo-avatars/9c74fc462315eba8b4aa5c83e711f69120a8e4e0601dfc45ee557e2fdde8fcdb)


## Features

- Fast startup and low memory footprint
- Extensible with shell scripts
- Customizable detail columns
- Type-to-navigate
- Advanced search via 'find'
- Fast file search via 'fzf'
- Convenient temporary sudo mode
- Undo/redo for the last file operation
- Batch file and directory creation
- Batch rename
- Multi-tab support, cross-directory selection
- Archive extraction and creation
- ... and more!


## Dependencies

Required:

- C standard library
- POSIX shell and standard Unix utilities
- Text editor (`vi` used as fallback when `$EDITOR` is unset)

*Required dependencies are included in most base systems and rarely need
manual installation.*

Optional:

- sudo/doas: for the built-in sudo mode
- xdg-utils: for opening files with the default application
- 7-zip: for additional archive formats ('archive' plugin)
- fzf: for fast file search ('fzf-find' plugin)

You can install dependencies using the following commands:

- Debian & Ubuntu:

```sh
apt install xdg-utils 7zip fzf
```

- Arch Linux:

```sh
pacman -S xdg-utils 7zip fzf
```

- Fedora:

```sh
dnf install xdg-utils 7zip fzf
```

- FreeBSD:

```sh
pkg install xdg-utils 7-zip fzf
```

- macOS:

```sh
brew install sevenzip fzf
```


## Installation

### Packages and prebuilt binaries

[![Packaging status](https://repology.org/badge/vertical-allrepos/sff.svg)](https://repology.org/project/sff/versions)

Official packages are available from [OpenBuildService][1].

Precompiled static binaries are available on the [releases page][3].
You can run `./sff` directly from the extracted directory without installation.

### Build and install from source

Ensure that a C compiler and the make utility are installed
(typically `gcc` and `make` on Linux).

1. [Download][3] and extract the latest release,
   or clone the repository to get the development version.

2. `cd` into the source directory.

3. Build:

```sh
make
```

4. Install (requires root privileges):

```sh
make install
```

To uninstall (requires root privileges):

```sh
make uninstall
```

[1]: https://software.opensuse.org/download.html?project=home%3Asylphenix%3Asff&package=sff
[3]: https://codeberg.org/sylphenix/sff/releases


## Usage

Run `sff` to start the program in the current directory.

While sff is running:

- Press `?` or `F1` to see the list of key bindings for built-in functions.
- Press `Alt`+`/` or `u`-`/` to see the list of key bindings for
  extension functions and plugins.
- Press `Q` to quit sff.

For more details, run `man sff` to see the documentation,
or visit the [wiki][4] for useful tips and tricks.

[4]: https://codeberg.org/sylphenix/sff/wiki/Home


## Philosophy

sff is built on the belief that simplicity ensures reliability.
It follows a minimalist design, divided into two parts:
the core program and the extension script.
The core program is a lightweight file browser and selector,
sticking to features that are simple, necessary, and side-effect free.
The extension script, a POSIX-compliant shell script,
handles file operations such as copying, moving, and deleting.
This modular design allows users to easily customize or extend functionality
while keeping the core simple and efficient.


## License

sff is released under the 2-Clause BSD License.
See the LICENSE file for more details.


## Acknowledgements

Special thanks to [nnn][5] and [suckless.org][6].

[5]: https://github.com/jarun/nnn
[6]: https://suckless.org
