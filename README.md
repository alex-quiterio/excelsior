<div align="center">

<a href="https://alex-quiterio.github.io/excelsior/"><img src="docs/walk.webp" alt="A walk from a firelit cave, through halls of stained glass that grow brighter, to a building above the clouds" width="100%"></a>

# E X C E L S I O R

**Nine thousand years of solved problems, in four minutes.**

[![Deploy](https://github.com/alex-quiterio/excelsior/actions/workflows/pages.yml/badge.svg)](https://github.com/alex-quiterio/excelsior/actions/workflows/pages.yml)
![WebGL2](https://img.shields.io/badge/WebGL2-three.js-0d0a08)
![Windows](https://img.shields.io/badge/stained--glass_windows-94-b8342a)

### [Start at the beginning →](https://alex-quiterio.github.io/excelsior/)

[Every window](https://alex-quiterio.github.io/excelsior/windows.html) · [The walk](#the-walk) · [Controls](#controls) · [Run it offline](#run-it-offline)

</div>

---

A walk through a building where every window is something people worked out.

It begins at a fire in a dark cave and passes 94 stained-glass windows, through halls that grow brighter until the walls are gone. It is drawn live in the browser, with music. At the end it asks what we should solve next, and your answer gets a window of its own.

## The walk

<table>
  <tr>
    <td align="center" width="33%"><img src="docs/cave.webp" alt="A figure by a fire in a painted cave"><br><b>The cave</b><br><sub>a fire in the dark</sub></td>
    <td align="center" width="33%"><img src="docs/gothic.webp" alt="A dark Gothic hall lit by coloured glass"><br><b>The Gothic hall</b><br><sub>1012 to 1796</sub></td>
    <td align="center" width="33%"><img src="docs/iron.webp" alt="An iron and glass arcade"><br><b>The iron arcade</b><br><sub>1800 to 1947</sub></td>
  </tr>
  <tr>
    <td align="center" width="33%"><img src="docs/now.webp" alt="A pale, sunlit hall of tall windows"><br><b>The bright hall</b><br><sub>1953 to 2026</sub></td>
    <td align="center" width="33%"><img src="docs/open.webp" alt="Ten glowing windows on trees under an open sky"><br><b>No walls</b><br><sub>ten problems still under way</sub></td>
    <td align="center" width="33%"><img src="docs/outside.webp" alt="A curved building rising above the clouds at sunrise"><br><b>Outside</b><br><sub>the whole climb, seen at once</sub></td>
  </tr>
</table>

## The windows

<table>
  <tr>
    <td align="center" width="25%"><a href="https://alex-quiterio.github.io/excelsior/windows.html"><img src="site/glass/corn.webp" alt="Stained-glass window: Corn"></a><br><b>Corn</b></td>
    <td align="center" width="25%"><a href="https://alex-quiterio.github.io/excelsior/windows.html"><img src="site/glass/zero.webp" alt="Stained-glass window: Zero"></a><br><b>Zero</b></td>
    <td align="center" width="25%"><a href="https://alex-quiterio.github.io/excelsior/windows.html"><img src="site/glass/printing-press.webp" alt="Stained-glass window: The printing press"></a><br><b>The printing press</b></td>
    <td align="center" width="25%"><a href="https://alex-quiterio.github.io/excelsior/windows.html"><img src="site/glass/halleys-comet.webp" alt="Stained-glass window: Halley's comet"></a><br><b>Halley's comet</b></td>
  </tr>
  <tr>
    <td align="center" width="25%"><a href="https://alex-quiterio.github.io/excelsior/windows.html"><img src="site/glass/penicillin.webp" alt="Stained-glass window: Penicillin"></a><br><b>Penicillin</b></td>
    <td align="center" width="25%"><a href="https://alex-quiterio.github.io/excelsior/windows.html"><img src="site/glass/moon-landing.webp" alt="Stained-glass window: The Moon landing"></a><br><b>The Moon landing</b></td>
    <td align="center" width="25%"><a href="https://alex-quiterio.github.io/excelsior/windows.html"><img src="site/glass/crispr.webp" alt="Stained-glass window: CRISPR"></a><br><b>CRISPR</b></td>
    <td align="center" width="25%"><a href="https://alex-quiterio.github.io/excelsior/windows.html"><img src="site/glass/fusion-power.webp" alt="Stained-glass window: Fusion power"></a><br><b>Fusion power</b></td>
  </tr>
</table>

The last ten windows are problems still being worked on. [Every window](https://alex-quiterio.github.io/excelsior/windows.html) lists them all, with who did the work and links to the sources.

## Controls

| Do this | To |
| --- | --- |
| Scroll, arrow keys or <kbd>W</kbd><kbd>A</kbd><kbd>S</kbd><kbd>D</kbd> | Walk faster, or back |
| Drag | Move the sun |
| Click a window | Read its story |
| <kbd>Space</kbd> | Pause, or leave a story |
| <kbd>M</kbd> | Turn sound on or off |
| <kbd>F</kbd> | Go full screen |

Phones play it as a film. If a computer struggles, choose **Watch the film**.

## Run it offline

You need Python 3.8 or later. Nothing to install, no internet required.

```sh
git clone https://github.com/alex-quiterio/excelsior.git
cd excelsior
python3 serve.py
```

It opens in your browser. On a Mac you can double-click `Excelsior.command` instead.

## What's here

```
docs/                pictures for this README
site/                the built site, served as is
  glass/             the stained-glass windows
  tex/               stone, iron and sky textures
  video/             the film, wide and tall
serve.py             a small local server
.github/workflows/   publishes site/ to GitHub Pages
```

This is the built site, so the JavaScript is bundled and the original source isn't included. Pushing a change in `site/` to `main` redeploys it.

---

<div align="center">

*"For a very long time, this was all the light we had."*

<sub>Made by an AI in one night, Christmas Eve 2026.</sub>

</div>
