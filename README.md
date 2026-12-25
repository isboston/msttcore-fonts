# Microsoft Fonts for Linux

[![GitHub downloads](https://img.shields.io/github/downloads/isboston/msttcore-fonts/total?label=downloads)](https://github.com/isboston/msttcore-fonts/releases)
[![Download RPM](https://img.shields.io/badge/RPM-2.6--1-2563eb)](https://github.com/isboston/msttcore-fonts/releases/download/fonts/msttcore-fonts-installer-2.6-1.noarch.rpm)
[![Download DEB](https://img.shields.io/badge/DEB-3.8.2-a81d33)](https://github.com/isboston/msttcore-fonts/releases/download/fonts/ttf-mscorefonts-installer_3.8.2_all.deb)
[![Scripts licensed under MIT](https://img.shields.io/badge/scripts-MIT-16803c)](LICENSE)

Install **Calibri, Cambria, Consolas, Arial and Times New Roman** on Linux with a single DEB or RPM package.
If a Word document opens with different line breaks in LibreOffice or ONLYOFFICE, installing the original fonts can help preserve its layout.

## Quick install

Choose your distribution below. Both installers download the fonts from SourceForge during installation, so you need an internet connection.

| Tested distribution | Installer |
| --- | --- |
| [Fedora 45](#fedora-45) | [Download RPM 2.6-1](https://github.com/isboston/msttcore-fonts/releases/download/fonts/msttcore-fonts-installer-2.6-1.noarch.rpm) |
| [Rocky Linux 10.3](#rocky-linux-103) | [Download RPM 2.6-1](https://github.com/isboston/msttcore-fonts/releases/download/fonts/msttcore-fonts-installer-2.6-1.noarch.rpm) · Requires EPEL |
| [Ubuntu 24.04 LTS and Debian 13](#ubuntu-2404-lts-and-debian-13) | [Download DEB 3.8.2](https://github.com/isboston/msttcore-fonts/releases/download/fonts/ttf-mscorefonts-installer_3.8.2_all.deb) |

### Fedora 45

```bash
sudo dnf install https://github.com/isboston/msttcore-fonts/releases/download/fonts/msttcore-fonts-installer-2.6-1.noarch.rpm
```

### Rocky Linux 10.3

Enable EPEL for the installer dependencies.

```bash
sudo dnf install epel-release
sudo dnf install https://github.com/isboston/msttcore-fonts/releases/download/fonts/msttcore-fonts-installer-2.6-1.noarch.rpm
```

### Ubuntu 24.04 LTS and Debian 13

This DEB uses the same package name as the distribution's `ttf-mscorefonts-installer`. If you already have it installed, review the changes APT proposes before confirming.

```bash
wget https://github.com/isboston/msttcore-fonts/releases/download/fonts/ttf-mscorefonts-installer_3.8.2_all.deb
sudo apt install ./ttf-mscorefonts-installer_3.8.2_all.deb fontconfig
```

## Verify the installation

Run this command to see which of the five example font families Fontconfig can find.

```bash
fc-list : family | tr ',' '\n' | grep -Ex 'Arial|Calibri|Cambria|Consolas|Times New Roman' | sort -u
```

If all five names appear, restart LibreOffice or ONLYOFFICE Desktop Editors and reopen your document.

## Which fonts are available?

Both packages install the Microsoft Core Fonts and attempt a separate download for six additional ClearType families.
These six families are missing from the [standard Debian 13 installer](https://packages.debian.org/trixie/ttf-mscorefonts-installer).

| Collection | Font families |
| --- | --- |
| ClearType | Calibri, Cambria, Candara, Consolas, Constantia, Corbel |
| Core Fonts | Andale Mono, Arial, Arial Black, Comic Sans MS, Courier New, Georgia, Impact, Times New Roman, Trebuchet MS, Verdana, Webdings |

## Troubleshooting

**Arial appears but Calibri is missing.** The ClearType fonts come from a separate archive, `PowerPointViewer.exe`. The DEB installation can finish successfully even if that download fails. On Ubuntu or Debian, retry just the ClearType step and check its output for download or extraction errors.

```bash
sudo sh /usr/lib/msttcorefonts/cleartype-fonts.sh
```

**The fonts are installed but missing from an application.** Refresh the font cache with `fc-cache -f`, then fully close and reopen the application. If a server or Docker container renders the document, run the [verification command](#verify-the-installation) inside that environment too.

**Still having trouble?** [Open an issue](https://github.com/isboston/msttcore-fonts/issues/new) with your distribution, package version, installation errors and the output of the verification command.

## Uninstall

On Ubuntu or Debian, run

```bash
sudo apt remove ttf-mscorefonts-installer
```

On Fedora or Rocky Linux, run

```bash
sudo dnf remove msttcore-fonts-installer
```

Run `fc-cache -f` afterward. If ClearType fonts remain on Debian or Ubuntu, inspect `/usr/share/fonts/truetype/msttcorefonts/` before removing any files manually.

## Build from source

To build both packages on Ubuntu 24.04, run

```bash
sudo apt-get update
sudo apt-get install -y git build-essential debhelper cabextract fontconfig rpm curl gzip tar
git clone https://github.com/isboston/msttcore-fonts.git
cd msttcore-fonts
bash build.sh rpm deb
```

To build a single package, use the corresponding command below.

| Command | Output |
| --- | --- |
| `bash build.sh rpm` | `dist/rpmbuild/RPMS/noarch/msttcore-fonts-installer-2.6-1.noarch.rpm` |
| `bash build.sh deb` | `dist/debbuild/ttf-mscorefonts-installer_3.8.2_all.deb` |

## License

The scripts and packaging files are available under the [MIT License](LICENSE).
The Microsoft fonts are proprietary and are downloaded separately. The [Microsoft Core Fonts EULA](https://sources.debian.org/src/msttcorefonts/3.8.1/EULA/) applies to the Core Fonts. See the PowerPoint Viewer license for the ClearType fonts.
