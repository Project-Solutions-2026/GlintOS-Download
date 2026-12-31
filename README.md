<p align="center">
  <img src="banner.png" alt="GlintOS by Project Solutions" width="560">
</p>

<p align="center">
  <strong>A private desktop operating system for people who already know Windows.</strong><br>
  GlintOS 0.3, Build 1. Early test release. Free to download and use.
</p>

---

GlintOS replaces Windows on a PC or laptop. It keeps the layout most people have used for years, with a start menu in the corner, a taskbar along the bottom and window buttons at the top right, and builds it on Ubuntu 26.04 LTS with the privacy settings already in place.

There is no account to create, no usage data collected by GlintOS and no advertising in the desktop. The firewall is on, website look-ups are encrypted where the network allows it, and the laptop presents a different hardware address each time it joins a Wi-Fi network. All of that is working the first time the desktop appears.

<p align="center">
  <img src="start-menu.png" alt="The GlintOS start menu, shown in the Amethyst colour" width="640">
</p>

> **Test release.** GlintOS 0.3 has been installed and tested in virtual machines. Testing on physical computers is only just beginning, so please use a spare machine and keep a backup of anything important.

## Contents

- [Why GlintOS exists](#why-glintos-exists)
- [What makes it different](#what-makes-it-different)
- [Moving from Windows](#moving-from-windows)
- [Privacy in detail](#privacy-in-detail)
- [Security and recovery](#security-and-recovery)
- [Included software](#included-software)
- [System requirements](#system-requirements)
- [Download](#download)
- [Trying and installing GlintOS](#trying-and-installing-glintos)
- [Updates](#updates)
- [Community and support](#community-and-support)
- [Known limitations](#known-limitations)
- [Questions](#questions)
- [Licences and credits](#licences-and-credits)

---

## Why GlintOS exists

Leaving Windows usually means learning a new desktop at the same time as learning a new set of programs. Many people who care about their privacy try it once, lose an afternoon to finding things, and go back.

GlintOS was built to remove that obstacle. The desktop behaves the way a Windows user expects from the first click, so the only thing that changes is what happens in the background. Someone who has never heard of Linux should be able to sit down, open the start menu, find their documents and get on the internet without asking for help.

The privacy work follows the same idea. Protection that depends on the user finding the right setting tends to stay switched off. In GlintOS the sensible choice is already made, and a single page in plain English shows what is on and lets you change it.

## What makes it different

**The familiar layout is the starting point.** The start menu, Control Panel, taskbar and window frames were made for GlintOS and designed together. They follow the arrangement Windows users know, with GlintOS's own artwork, names and colours throughout.

**Privacy settings are applied before the first sign-in.** They are part of the system image. A new user gets the same protection as an experienced one, without reading a guide.

**It has its own appearance from start to finish.** The Halo design is a dark glass style with a softly lit edge. It carries through the start-up screen, the Try or Install screen, every page of the installer, the sign-in screen and the desktop. Sixteen colours are available, and the one you choose during installation is applied across the wallpaper, taskbar and window frames. A light version is included as well.

**It explains itself.** The Control Panel uses phrases such as "Check the firewall", "Restore points" and "Change the glass colour". The installer describes each step in ordinary language, shows how much time is left, and changes nothing on the disk until you confirm the final page.

<p align="center">
  <img src="control-panel.png" alt="The GlintOS Control Panel" width="640">
</p>

---

## Moving from Windows

Everyday habits carry over:

- The start menu lists programs on the left and your folders on the right, with a search box at the bottom and a Shut down button beside it.
- Dragging a window to the side of the screen fits it to that half.
- Alt+Tab switches between open windows.
- Files open with a double-click.
- The clock, volume and network icons sit at the right of the taskbar, with a show-desktop button in the far corner.
- Solitaire, Minesweeper, Mahjong and Chess are in the Games folder.

Most common Windows programs have a counterpart that is already installed:

| On Windows | On GlintOS | Notes |
|---|---|---|
| Edge, Chrome | Brave | Runs Chrome extensions |
| Microsoft Office | LibreOffice | Opens and saves Word, Excel and PowerPoint files. Complex layouts may need small adjustments |
| Outlook | Thunderbird | Works with most email providers |
| Windows Media Player | VLC | |
| Paint | Pinta | |
| Movie Maker | Kdenlive | |
| Camera | Kamoso | |
| System Restore | Timeshift | Restore points are made automatically |
| File History | Kup | Backs up your files to another drive |
| Microsoft Store | Get Apps | Software from Ubuntu and Flathub |
| Windows programs | Bottles | Runs many Windows programs, but not all of them |

---

## Privacy in detail

These settings are active on a new installation.

| Setting | How it works | What it protects |
|---|---|---|
| No reporting | GlintOS sends no telemetry, usage statistics or crash reports, and Ubuntu's own reporting tools are not installed | How you use your computer is not reported to anyone |
| No online account | You sign in with a name and password stored only on the computer | No email address is needed to use your own machine |
| Changing Wi-Fi address | A new hardware address is generated for each connection | Cafes, hotels, airports and shops cannot use it to recognise your laptop on a later visit |
| Hidden computer name | The name of the computer is not given to the network | The laptop cannot be picked out by name |
| Encrypted look-ups | Website names are looked up over an encrypted connection to Quad9 | The hotspot or internet provider cannot simply read the list of names you look up |
| No connection check | The usual test that contacts a server to see if you are online is off | No outside server is told each time you connect |
| Encrypted time setting | The clock is set using Network Time Security | The time cannot be altered in transit |
| Rotating IPv6 addresses | Temporary addresses are used for outgoing connections | Websites cannot follow the computer by a fixed address |
| Location services off | The system location service is disabled | Applications cannot ask the system where you are |
| Memory kept off the disk | Swap space is held in compressed memory | Fragments of open documents are not written to the drive |
| Quieter browser | Brave's analytics, Rewards, wallet, news and VPN offers are turned off | The browser opens as a browser |

A **Remove hidden info** command is added to the right-click menu. It strips details such as location, camera model and author from photos and documents before you share them.

**Proton VPN** and **Tor Browser** are available from the Welcome Centre. They are downloaded only if you choose them, and Proton VPN needs a free Proton account.

### What this does not do

- It does not make you anonymous. A website you sign in to knows who you are, whichever operating system you use.
- It does not hide your internet address. That needs a VPN or Tor Browser.
- Encrypted look-ups place your trust in Quad9 in place of your internet provider. If a network blocks them, GlintOS uses ordinary look-ups so that you stay connected.
- With the connection check off, hotel and cafe sign-in pages do not appear by themselves. Opening the browser brings the page up.
- Because the laptop looks new to a network each time, some will ask you to sign in again. A fixed address can be set for those networks from the Welcome Centre.

---

## Security and recovery

- **Full disk encryption** is offered during installation. The computer then asks for a passphrase before it starts, and the contents of the disk cannot be read without it. There is no way to recover a forgotten passphrase.
- **The firewall** is on and blocks unrequested incoming connections.
- **Secure Boot** is supported, using Ubuntu's signed start-up files.
- **Security updates** come directly from Ubuntu.
- **Restore points** are created at start-up, daily, weekly and before updates on a standard installation. If an update causes a problem, the system can be returned to an earlier state while your personal files stay as they are.
- **Passwords** can be kept in KeePassXC, which stores them in one encrypted file on your own computer.

Restore points are not a backup of your personal files. Use Kup, or copy important files to another drive.

---

## Included software

| Purpose | Programs |
|---|---|
| Internet and email | Brave, Thunderbird |
| Office | LibreOffice, with fonts matched to common Microsoft ones |
| Music, video and photos | VLC, Kdenlive, Pinta, Kamoso |
| Security and backup | KeePassXC, Timeshift, Kup |
| Help and compatibility | RustDesk for remote help, Bottles for Windows programs |
| Games | Solitaire, Minesweeper, Mahjong, Chess, Reversi, and RetroArch with emulators for older consoles |
| Project Solutions | Solutions Hub |

RetroArch is supplied without games or console system files.

Optional groups can be added from the Welcome Centre:

- **Developer:** VSCodium, Desktop Plus
- **PC gaming:** Steam, Heroic Games Launcher, Lutris
- **Creative:** GIMP, Krita, OBS Studio
- **Privacy:** Proton VPN, Tor Browser

---

## System requirements

| | Minimum | Recommended |
|---|---|---|
| Processor | 64-bit Intel or AMD | Four cores or more |
| Memory | 4 GB | 8 GB or more |
| Disk | 40 GB | 64 GB or more, solid-state |
| USB stick | 8 GB | |

GlintOS does not run on ARM computers or on Macs with Apple silicon.

---

## Download

> **Build 1 is being prepared.** The commands below will start working when it is published on the [Releases](https://github.com/Project-Solutions-2026/GlintOS-Download/releases) page.

GlintOS is downloaded from the command line. The file is 5.4 GB and is supplied in three parts, which the commands below fetch and join. Allow about 12 GB of free space while this is done.

### Windows 10 and Windows 11

Open the Start menu, type **PowerShell** or **Command Prompt**, and press Enter. Administrator rights are not needed. The commands work in either one. Paste them one at a time and wait for each to finish.

**Step 1.** Go to the Downloads folder.

```
cd Downloads
```

**Step 2.** Download the three parts. If the connection drops, run the same command again and it continues from where it stopped.

```
curl.exe -L -f -C - --retry 5 -O "https://github.com/Project-Solutions-2026/GlintOS-Download/releases/download/v0.3.0-build1/GlintOS-0.3-amd64.iso.part0[0-2]"
```

**Step 3.** Join the parts into one file.

```
cmd /c copy /b GlintOS-0.3-amd64.iso.part00+GlintOS-0.3-amd64.iso.part01+GlintOS-0.3-amd64.iso.part02 GlintOS-0.3-amd64.iso
```

**Step 4.** Calculate the checksum.

```
certutil -hashfile GlintOS-0.3-amd64.iso SHA256
```

### Linux and macOS

Open a terminal and run:

```
cd ~/Downloads
curl -L -f -C - --retry 5 -O "https://github.com/Project-Solutions-2026/GlintOS-Download/releases/download/v0.3.0-build1/GlintOS-0.3-amd64.iso.part0[0-2]"
cat GlintOS-0.3-amd64.iso.part00 GlintOS-0.3-amd64.iso.part01 GlintOS-0.3-amd64.iso.part02 > GlintOS-0.3-amd64.iso
```

Calculate the checksum with `sha256sum GlintOS-0.3-amd64.iso` on Linux, or `shasum -a 256 GlintOS-0.3-amd64.iso` on macOS.

### Checking the download

The result must match the checksum shown here when Build 1 is published.

If it matches, the three `.part` files can be deleted. If it does not, the download is damaged or incomplete. Delete the files and start again, and do not install from them.

---

## Trying and installing GlintOS

<p align="center">
  <img src="try-or-install.jpg" alt="The GlintOS Try or Install screen" width="640">
</p>

### Prepare a USB stick

Write the ISO to a USB stick using [balenaEtcher](https://etcher.balena.io), or copy it to a stick prepared with [Ventoy](https://www.ventoy.net). Preparing the stick erases what is already on it.

### Start from the stick

Restart the computer with the stick plugged in and open the boot menu. The key is usually F12, F2, F9 or Esc, depending on the manufacturer.

> **If Windows is protected by BitLocker, save your recovery key before changing any start-up settings.** Windows may ask for it afterwards.

### Try GlintOS

**Try GlintOS** runs the full desktop from the stick without changing the computer. Use it to check that Wi-Fi, sound and the display work on your hardware. Programs open more slowly than they will once installed, and nothing is kept when you shut down.

### Install GlintOS

**Install GlintOS** opens an installer that takes you through language, location, keyboard, disk, account and colour. Nothing is written to the disk until you confirm the last page.

> **Erase disk removes everything on the selected disk, including Windows and all personal files.** Copy anything you need to another drive first.

<p align="center">
  <img src="colours.png" alt="Choosing a colour in the GlintOS installer" width="640">
</p>

### Using a virtual machine

GlintOS can be tested in VirtualBox. Create a machine with the type Ubuntu (64-bit), 4 GB of memory, a 40 GB disk and EFI enabled, then attach the ISO as the optical drive.

---

## Updates

Once GlintOS is installed, new versions arrive through the system. There is no need to download the ISO again.

| What is updated | Where it comes from | How it is installed |
| --- | --- | --- |
| Security fixes for the system | Ubuntu | Automatically, once a day |
| Brave | Brave | Automatically, once a day |
| Everything else in the system | Ubuntu | From Get Apps, when you choose |
| GlintOS's own parts: the desktop design, start menu, Control Panel, Welcome Centre and privacy settings | Project Solutions, through GitHub | From Get Apps, when you choose |
| Apps added from Flathub | Flathub | From Get Apps, when you choose |

GlintOS never restarts the computer by itself to finish an update.

Every GlintOS update carries a digital signature, and the computer refuses one that has been altered or did not come from Project Solutions. The update address can only supply GlintOS's own parts. It cannot replace the browser, the system or any other program.

## Community and support

Feedback decides what is worked on next. [Discussions](https://github.com/Project-Solutions-2026/GlintOS-Download/discussions) is divided into sections, and most have a short form with the questions that help, so there is no need to know what to write.

| Section | What it is for |
| --- | --- |
| [Help and questions](https://github.com/Project-Solutions-2026/GlintOS-Download/discussions/categories/help-and-questions) | Asking for help with anything, however basic |
| [Installing and starting](https://github.com/Project-Solutions-2026/GlintOS-Download/discussions/categories/installing-and-starting) | USB sticks, start-up, the installer and disk encryption |
| [First impressions](https://github.com/Project-Solutions-2026/GlintOS-Download/discussions/categories/first-impressions) | An honest view after the first hour, day or week |
| [Hardware reports](https://github.com/Project-Solutions-2026/GlintOS-Download/discussions/categories/hardware-reports) | What works on a particular make and model |
| [Look and layout](https://github.com/Project-Solutions-2026/GlintOS-Download/discussions/categories/look-and-layout) | The start menu, taskbar, Control Panel and colours |
| [Moving from Windows](https://github.com/Project-Solutions-2026/GlintOS-Download/discussions/categories/moving-from-windows) | What was easy, and what could not be found |
| [Apps and games](https://github.com/Project-Solutions-2026/GlintOS-Download/discussions/categories/apps-and-games) | Programs to add, keep or remove |
| [Privacy and security](https://github.com/Project-Solutions-2026/GlintOS-Download/discussions/categories/privacy-and-security) | Questions, checks and suggestions |
| [Speed and battery](https://github.com/Project-Solutions-2026/GlintOS-Download/discussions/categories/speed-and-battery) | Start-up time, memory use, heat and battery life |
| [Languages and accessibility](https://github.com/Project-Solutions-2026/GlintOS-Download/discussions/categories/languages-and-accessibility) | Translations, keyboards, text size and screen readers |
| [Ideas and requests](https://github.com/Project-Solutions-2026/GlintOS-Download/discussions/categories/ideas-and-requests) | Suggestions, and votes on other people's |

Hardware reports are especially useful at this stage. Try mode is enough to write one, and nothing has to be installed.

Something broken? [Report a problem](https://github.com/Project-Solutions-2026/GlintOS-Download/issues/new/choose). Everything posted on GitHub is public, so leave out names, addresses, serial numbers, passwords and recovery keys, and check photographs before adding them.

GlintOS is free. Anyone who would like to support the work can [donate](https://github.com/Project-Solutions-2026/.github/blob/main/DONATE.md).

---

## Known limitations

- Hardware testing is at an early stage. Reports from different computers are very welcome.
- The installer is available in many languages. GlintOS's own screens, including the Control Panel and Welcome Centre, are in English.
- There is no guided option for keeping Windows on the same disk.
- Some Windows software, particularly games with anti-cheat systems and professional creative suites, will not run.

Found something that is not listed? [Report a problem](https://github.com/Project-Solutions-2026/GlintOS-Download/issues/new/choose).

---

## Questions

**Is GlintOS free?**
Yes. There is no charge, no trial period and no paid version.

**Will my files work?**
Documents, photos, music and video in common formats open normally. Copy them to an external drive before installing, then copy them back.

**Do I need to use the terminal once it is installed?**
No. It is used here for the download only.

**Do I need antivirus software?**
Most home users do not install it on Linux systems. Keeping updates on, installing programs from Get Apps and being careful with links matter more.

**Can I go back to Windows?**
Yes, by reinstalling it. Microsoft provides the installer, and the licence on most recent PCs is recognised automatically. Your files need to be backed up first.

**Is this a copy of Windows?**
No. GlintOS contains no Microsoft code or artwork. The layout is familiar, and the software underneath is Linux.

---

## Licences and credits

GlintOS is built on [Ubuntu 26.04 LTS](https://ubuntu.com) and the [KDE Plasma](https://kde.org/plasma-desktop) desktop, and is installed with [Calamares](https://calamares.io) using pages made for GlintOS. Source code for the Ubuntu packages is available from the Ubuntu archive and from [Launchpad](https://launchpad.net/ubuntu). Each included program is supplied under its own licence.

GlintOS is an independent project. It is not made, endorsed or supported by Microsoft, Canonical, KDE, Brave, Proton or any other company named on this page. Product names and trademarks belong to their owners.

<p align="center">
  <em>GlintOS is a work in progress by Project Solutions.</em>
</p>
