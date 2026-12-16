<p align="center"><img src="screenshots/banner.png" alt="TorrHunt: find a torrent, open it with a click"></p>

# TorrHunt: torrent search for Linux and Windows

TorrHunt finds torrents for you. Type what you are looking for and the results come as one clear
list, the most seeded first. One click opens a torrent in the torrent client you already use, such
as qBittorrent, Transmission, KTorrent or Deluge.

<p align="center">
  <a href="https://snapcraft.io/torrhunt"><img src="screenshots/badges/snap-store.png" alt="Get it from the Snap Store" height="56"></a>
  <a href="https://flathub.org/apps/com.ktechpit.torrhunt"><img src="screenshots/badges/flathub.png" alt="Get it on Flathub" height="56"></a>
  <a href="https://github.com/keshavbhatt/torrhunt-packaging/releases/latest"><img src="screenshots/badges/appimage.png" alt="Download as an AppImage" height="56"></a>
  <a href="https://apps.microsoft.com/detail/9MW5H8PDPGVP?mode=direct"><img src="screenshots/badges/microsoft-store.png" alt="Get it from the Microsoft Store" height="56"></a>
</p>

<!-- screenshots:lead:begin -->
![Every result in one clear list](screenshots/store/01-results.png)

<p align="center">Search results in one clear list, the most seeded first. Sort by size, seeders, leechers or age.</p>
<!-- screenshots:lead:end -->

## Install on Linux

With [snap](https://snapcraft.io/docs/installing-snapd):

```sh
sudo snap install torrhunt
```

With Flatpak:

```sh
flatpak install flathub com.ktechpit.torrhunt
```

On Arch Linux, from the AUR: `yay -S torrhunt`.

Without any of these, download the AppImage, `torrhunt-<version>-x86_64.AppImage`, from the
[latest release](https://github.com/keshavbhatt/torrhunt-packaging/releases/latest), then:

```sh
chmod +x torrhunt-*-x86_64.AppImage
./torrhunt-*-x86_64.AppImage
```

It runs on distributions from 2022 on (x86_64). It does not update itself: download the new file
when a release appears.

Updates to the stores may arrive some days apart.

## Install on Windows

Get TorrHunt from the
[Microsoft Store](https://apps.microsoft.com/detail/9MW5H8PDPGVP?mode=direct)
(Windows 10 and 11, x64). The Store keeps it up to date.

## Features

- **One clear list:** sort by size, seeders, leechers or age, and filter by site, by kind, by
  verified uploads or by words in the name.
- **Open or copy:** hand a torrent to your torrent client, or copy its magnet link, straight from
  its row. Tick several to do it for all of them at once.
- **Browse:** the most seeded torrents of the day, the week and the month, and the latest ones.
- **Saved:** keep torrents for later and find them again, even without the internet.
- **Suggestions** while you type, which can be turned off, and your recent searches on Home.
- **Light and dark**, following your desktop, with larger text and controls when you want them.
- **Keyboard shortcuts** for everything: press Ctrl+/ for the list.

## Screenshots

<!-- screenshots:begin -->
| | |
|---|---|
| ![Open several torrents at once](screenshots/store/02-several.png)<br>Tick several results and open them in your torrent client together, or copy their magnet links. | ![See what is most seeded](screenshots/store/03-browse.png)<br>The most seeded torrents of the day, the week and the month, and the latest ones. |
| ![Suggestions while you type](screenshots/store/04-typing.png)<br>Search suggestions while you type, with your recent searches first. | ![Save torrents for later](screenshots/store/05-saved.png)<br>Saved torrents, kept with their size, site and seeders. |
| ![Filter by kind, in light or dark](screenshots/store/06-light.png)<br>Filter the results by kind or by site. Light and dark follow your desktop. | |
<!-- screenshots:end -->

TorrHunt searches and hands over. It does not download or share anything itself, so you need a
torrent client. Please download only what you are allowed to.

## Help

- [What is new](CHANGELOG.md)
- Found a bug or miss something? [Open an issue](https://github.com/keshavbhatt/torrhunt-packaging/issues).
