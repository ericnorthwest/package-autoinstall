# Package AutoInstall

Portable Bash utility for installing a user-maintained collection of local `.deb` packages on Astra Linux 1.8. Designed to run from a USB flash drive; package paths are relative to the program folder.

## USB layout

```text
package-autoinstall/
├── package-autoinstall.sh
├── packages.conf
├── packages/       # Place your .deb files here
└── logs/           # Installation logs
```

## Quick start

1. Copy the folder to the flash drive.
2. Download trusted `.deb` files into `packages/` (subfolders are allowed).
3. Run `bash package-autoinstall.sh`.
4. Open **Конфигуратор пакетов** and add a display name plus the relative `.deb` path.
5. Run **Проверить .deb-файлы**, then **Установить все включённые программы**.

The installer requests administrator privileges through `sudo`, or can be run as root. No Python, GUI toolkit, `dialog`, or network connection is required to start the program.

## Config format

`packages.conf` uses one record per line:

```text
Название программы|packages/path/to/file.deb|yes
```

`yes` means install; `no` means keep the entry but skip it. Lines starting with `#` and empty lines are ignored. Paths must be relative, end in `.deb`, and remain inside `packages/`. Absolute paths and `..` path components are rejected. You can edit the file manually or use the built-in configurator to add, edit, enable/disable, and remove entries. Removing an entry does not delete its `.deb` file.

## Installation behavior

- Validates each enabled `.deb` and reads its package name/version.
- Skips a package if the installed version is equal to or newer than the local file.
- Uses `apt-get install` for dependency resolution from configured APT repositories.
- Continues after a failed package and prints a summary.
- Writes timestamped logs into `logs/`, falling back to a temporary directory if the USB is read-only.

Commands:

```bash
bash package-autoinstall.sh --install-all
bash package-autoinstall.sh --install-all --yes
bash package-autoinstall.sh --configure
bash package-autoinstall.sh --list
bash package-autoinstall.sh --check
bash package-autoinstall.sh --help
```

`--install-all --yes` skips the install confirmation, but `sudo` may still ask for a password.

## Dependencies and offline use

A `.deb` may depend on other packages. With network access, APT can download missing dependencies from the computer's configured repositories. The utility does not fetch application installers from external websites and does not change APT sources. For fully offline operation, all dependencies must already be installed or be available locally to APT; add local dependency `.deb` files to the config before applications that need them and test the set on a spare computer.

## Software-list notes

The commented entries in `packages.conf` are examples based on the provided Linux software table and the additional informatics/olympiad tool list. They are intentionally disabled until you choose and download the exact builds.

Some listed software may not have a native Astra/Debian `.deb`: Visual Studio Community and PascalABC.NET are Windows-oriented; CyberChef may be a web app; StegSolve may be a Java archive. `xxd` may already be supplied by `vim-common`. Code::Blocks does not guarantee a compiler is installed, so include a GCC/G++ toolchain when needed. The C# extension for VS Code is installed separately from the `.deb` editor package.

## Security and compatibility

A `.deb` can execute maintainer scripts with administrator privileges. Only install packages from sources you trust and check architecture/origin. Target system: Astra Linux 1.8 with Debian package tools (`apt-get`, `dpkg-deb`, `dpkg-query`, `dpkg`, GNU `realpath`). Other Debian-based distributions may work but are not the target.
