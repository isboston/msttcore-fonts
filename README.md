[![Downloads](https://img.shields.io/github/downloads/isboston/msttcore-fonts/total)](https://github.com/isboston/msttcore-fonts/releases)
# msttcore-fonts
Packaging and installer scripts for Microsoft TrueType Core Fonts  
(Arial, Verdana, Calibri, Cambria, Candara, Consolas, Constantia, Corbel, etc.) on Linux.

Builds packages:

- DEB `ttf-mscorefonts-installer`
- RPM `msttcore-fonts-installer`

## Install on Rocky Linux 10

```bash
sudo dnf install epel-release
sudo dnf install https://github.com/isboston/msttcore-fonts/releases/download/fonts/msttcore-fonts-installer-2.6-1.noarch.rpm
```
On Fedora 45, run only the second command.

## Tested on

| Distribution | Download |
| --- | --- |
| Fedora 45, Rocky Linux 10.3 (with EPEL) | [RPM 2.6-1](https://github.com/isboston/msttcore-fonts/releases/download/fonts/msttcore-fonts-installer-2.6-1.noarch.rpm) |
| Debian 13, Ubuntu 24.04 LTS | [DEB 3.8.2](https://github.com/isboston/msttcore-fonts/releases/download/fonts/ttf-mscorefonts-installer_3.8.2_all.deb) |

## License
Scripts are released under the MIT License.
Microsoft Core Fonts are distributed under the [Microsoft EULA](https://sources.debian.org/src/ttf-mscorefonts-installer/latest/EULA/) and are not included in this repository.

## Prebuilt packages
You can download ready-made DEB/RPM packages from GitHub Releases:
- https://github.com/isboston/msttcore-fonts/releases/tag/fonts

## Build (on Ubuntu 24.04)
Install build dependencies:

```bash
sudo apt-get update
sudo apt-get install -y build-essential debhelper cabextract fontconfig rpm
```

Clone and build both packages:
```bash
git clone https://github.com/isboston/msttcore-fonts.git
cd msttcore-fonts
bash build.sh rpm deb
```
Build only DEB:
```bash
bash build.sh deb
```
Build only RPM:
```bash
bash build.sh rpm
```

Resulting artifacts:

- DEB `dist/debbuild/ttf-mscorefonts-installer_3.8.2_all.deb`
- RPM `dist/rpmbuild/RPMS/noarch/msttcore-fonts-installer-2.6-1.noarch.rpm`

## Install and check on Debian/Ubuntu
Download and install the release package:
```bash
wget https://github.com/isboston/msttcore-fonts/releases/download/fonts/ttf-mscorefonts-installer_3.8.2_all.deb
sudo apt install ./ttf-mscorefonts-installer_3.8.2_all.deb fontconfig
```

Check that fonts are available:
```bash
fc-list | egrep -i 'arial|verdana|calibri|cambria|candara|consolas|constantia|corbel' | head
```

## Install and check on RHEL/CentOS
Copy the built RPM to the target RHEL-like system, for example:

```bash
scp dist/rpmbuild/RPMS/noarch/msttcore-fonts-installer-2.6-1.noarch.rpm root@server:/root/
```

Install dependencies and the package:
```bash
sudo dnf install -y epel-release
sudo dnf install -y fontconfig cabextract
sudo dnf install -y ./msttcore-fonts-installer-2.6-1.noarch.rpm
```

Check that fonts are available:
```bash
fc-list | egrep -i 'arial|verdana|calibri|cambria|candara|consolas|constantia|corbel' | head
```

## Cleanup
Debian/Ubuntu (DEB)
```bash
sudo apt remove -y ttf-mscorefonts-installer || true
sudo rm -rf /usr/share/fonts/truetype/msttcorefonts || true
sudo fc-cache -f || true
```

RHEL/CentOS (RPM)
```bash
sudo dnf remove -y msttcore-fonts-installer || true
sudo rm -rf /usr/share/fonts/msttcore || true
sudo fc-cache -f || true
```
