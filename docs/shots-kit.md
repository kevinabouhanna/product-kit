# shots-kit: the pictures

A project's pictures of its app, on its website or only in its README, kept current
without anyone looking at them, and every image, GIF and video listed with the window it
shows (#6). It gets them one of three ways, each a **driver**: from **the installed Mac app**,
whose windows it opens and reads on the screen (NetworkMonitor); **drawn by the project
itself**, out of sight, from made-up data (claude-profiles-mac, #8); or from **a program of
the project's choosing** that opens each screen and says what it shows (an iPhone app in the
simulator, a web page, #35). It's the pictures part of
[product-kit](../README.md): `shots-kit` on PATH, or `product-kit shots …`. It grew out of
NetworkMonitor's `site-shots` (NetworkMonitor#329 and after), and NetworkMonitor's
`docs/development.md#website-pictures` has the whole story of how it reads a window.

## How it works

Each picture on the site has an entry in the site's **`shots/shots.json`**: the launch
arguments that open its window, anything to click first, which parts of the window are data
(numbers, lists) rather than interface, an optional crop, and the clickable areas laid over the
picture on the page. For each entry, shots-kit opens the installed app and reads the window
through the Accessibility API: each element's role, labels and size, with the data masked. It
compares that **tree** with the one recorded when the picture was taken
(`shots/trees/<name>.txt`). New numbers or a longer list change nothing; a new button, a
renamed setting or a moved section does. Because it reads the tree rather than looking at the
picture, a check costs nothing and never tires.

**Sizes** are to the nearest 4 points. A text, anything with a number in it, a container and a
search field keep their height only: a text's width follows its words, a container narrows when
a scroll bar comes with a longer list, and a toolbar's search field is as wide as the room the
toolbar gives it (38 points one run and 36 the next, NetworkMonitor#526).

**What's masked**, so that only the interface counts: numbers (with their separators); month and
weekday names and the parts of the day (AM, PM, 下午, nachmittags) in every language the project
shows, taken from macOS's own date formats for each (`languages` in the config, and the
manifest's); and the project's own values that change by themselves, `shots.masks` (a
network speed's unit, a price, a percentage). `shots-kit mask` prints any text as a tree would
show it, to try a mask (#32).

A change only to how something looks (a colour, an icon, spacing) leaves the tree the same, so
each picture also keeps its **look**, a small thumbnail of its colours outside what's masked
(`<name>.look`). That's advice, not a failure.

Videos and staged pictures aren't taken by the tool: they're listed with the windows they show
and the app version they were **made** from, and **flagged** for remaking by hand when one of
those windows changes.

**Alt text** describes the interface, not its numbers, so a retake never makes it wrong. When a
picture is retaken because its interface changed, rewrite its alt text, in every language, from
the diff `check` or `update` prints. A picture reported as **not taken** (the Mac was in use)
holds nothing up: a later run takes it, and nobody is asked to step away.

## Pictures the project draws itself

Some apps can draw their own windows into image files: a debug command that renders a view
from a file of made-up data, with no window on any screen. claude-profiles-mac's
`--snapshot-panel <fixture.json> <dir>` draws its dropdown that way. Then the manifest's
**`render`** says how: a command that builds the app, and one that draws every picture into a
folder (`{out}`). Each shot names its `file` and the drawing it comes from (`render`).

- `check` builds, draws, and compares each drawing with its picture, pixel by pixel (a
  picture saved differently with the same pixels is the same). A pixel that differs is a
  change, so the drawing has to be **the same every run**: its data, its clock and its settings
  fixed, in the project. It names what's made by hand from a shot that changed, as above.
- `update` copies the drawings that differ over their pictures.
- No app is opened, nothing appears on the screen, no Mac lane is taken, and no permission is
  needed, so it runs anywhere, any time. The drawing has to stay **out of sight**: no window on
  any screen, no Dock icon. That's the project's job.
- `tree`, `record`, `audit`, `--look` and `--language` are for an app's windows, not drawings.

```json
{
  "render": {
    "build": ["./build.sh"],
    "command": ["env", "TZ=UTC", "build/App.app/Contents/MacOS/App", "--snapshot", "shots/demo.json", "{out}"]
  },
  "shots": [{"name": "dropdown", "file": "docs/images/dropdown.png", "render": "panel-dark.png"}],
  "assets": [{"file": "docs/images/logo.png", "none": "the app's icon"}]
}
```

## A driver of the project's choosing

For an app shots-kit can't open itself (an iPhone app, a web view, a web page), the manifest
names a program that can (#35):

```json
{"driver": {"command": ["drivers/ios-simulator", "--scheme", "App"], "build": ["make", "app"]},
 "shots": [{"name": "home", "file": "docs/images/home.png", "data": [{"from": "AXList"}]}]}
```

`build` runs once per run, in the project's checkout. Then, for each shot and each language,
`command` runs there with a request on its input:

```json
{"action": "read", "shot": {…the shot's entry…}, "language": "fr", "repo": "/path/to/project"}
{"action": "take", "shot": {…}, "language": "en", "picture": "/path/to/docs/images/home.png", "repo": "…"}
```

It opens the shot's screen (the entry's other keys are its own: arguments, taps, waits), and
answers on its output with what the screen shows, after writing the picture for a `take`:

```json
{"window": {"role": "AXWindow", "title": "Home", "frame": [0, 0, 390, 844], "children": [
  {"role": "AXButton", "title": "Share", "identifier": "share", "frame": [300, 60, 44, 44]}]}}
```

or `{"skipped": "why"}`. An element has a `role` and any of `subrole`, `title`, `description`,
`value`, `identifier`, `help`, `frame` (`[x, y, width, height]` in points) and `children`,
named as the Mac's accessibility names them (`AXButton`, `AXStaticText`, `AXCheckBox`,
`AXGroup`), so every driver's screens read alike and the manifest's specs mean the same. A
driver that fails exits with another status than 0, saying why on its error output; each
request is stopped after 5 minutes, a build after 20.

The core does the rest as for a Mac app: masks the numbers, dates and the project's values,
leaves out `ignore` and keeps only the roles of `data`, compares with the recorded tree
(`shots/trees/<name>.txt`, a folder per language), and on `update` records the tree, sets the
picture's size on the page and copies it to the README. `check`, `update`, `tree` and `record`
work; looks, crops and clickable areas are the macOS driver's. A shot's picture in another
language goes in that language's folder (`languages[].assets`, in place of `shots.media`).

## iPhone and iPad (#43)

product-kit brings a driver for an iPhone or iPad app, in the simulator:

```json
{"driver": {"command": ["product-kit", "driver", "ios-simulator", "--app", "build/App.app", "--bundle", "com.me.App"],
            "build": ["make", "simulator-app"]},
 "languages": [{"code": "ar", "page": "ar/index.html", "assets": "docs/images/ar/"}],
 "shots": [
  {"name": "home", "file": "docs/images/home.png", "device": "iPhone 17 Pro Max", "open": ["-screen", "home"],
   "data": [{"from": "AXGroup#rows"}]},
  {"name": "home-ipad", "file": "docs/images/home-ipad.png", "device": "iPad Pro 13-inch (M5)", "open": []}]}
```

For each shot it uses the project's own simulator of that device type (shared-mac's `mac-sim`,
booted by `simctl`, so no window shows on anyone's screen), installs the app when it changed,
sets the language and region (`-AppleLanguages`, `-AppleLocale`: an Arabic or Hebrew app is
mirrored, as on a phone), light or dark (`appearance`), and Apple's status bar (9:41, full
battery and signal), opens the app with `open`, taps `click`'s elements, reads the screen's
elements through the simulator's accessibility (AXe: on PATH, or the copy XcodeBuildMCP brings),
and takes the picture (`simctl io screenshot`), at the device's own size: one shot per size the
App Store or the site wants. `Role#identifier` names an element by its accessibility identifier,
the same in every language. An app that draws its own pictures in a test (SwiftUI's
`ImageRenderer`) needs no simulator at all: `render`, as for a Mac app.

## Web pages, and apps built on web views (#46)

`product-kit driver web` reads and pictures a web page in a headless Chrome that never shows a
window, speaking Chrome's DevTools protocol with Python's standard library alone. For an app
built on web views (Tauri, Electron), point it at the app's development server with made-up
data, which the manifest's `serve` starts for the run on a free port and stops at its end:

```json
{"driver": {"command": ["product-kit", "driver", "web"],
            "serve": ["pnpm", "--dir", "app", "exec", "vite", "--port", "{port}", "--strictPort"],
            "ready": "http://localhost:{port}/"},
 "shots": [{"name": "home", "file": "docs/images/home.png", "url": "/", "viewport": [1300, 820], "wait": 2,
            "click": ["AXButton:Living Room"], "data": [{"from": "AXList"}]}]}
```

A shot's `url` (from `ready`'s address; `{code}` the language), `viewport` in CSS pixels (the
picture is twice that, as on a Retina screen), `click`, `wait` (seconds after loading and after
each click) and `dark`. The language is the browser's locale and `Accept-Language`. The screen's
description is Chrome's accessibility tree in the Mac's names (`button` → `AXButton`, `heading`
→ `AXHeading`, a landmark → `AXGroup (AXLandmarkMain)`), so specs read as for a Mac app.

**The website itself**: `product-kit site check [--site DIR]` opens every page in every language
(each language's folder, `languages.<code>.site`) at a phone's width and a computer's, and
names a picture that doesn't load, a link to the site's own pages that goes nowhere, a page
that spills out sideways, and one with no `<meta name="viewport">`.

## Videos made by script (#44)

A video, GIF or poster in the manifest's `assets` says `how` it's made. Two ways are scripts,
remade by `shots-kit videos` whenever a window they show changes, in every language:

```json
{"file": "docs/images/tour.mp4", "shows": ["home"], "made": "1.0", "how": "recorded",
 "record": {"shot": "home", "seconds": 8}, "every_language": true}

{"file": "assets/hero.mp4", "shows": ["popover", "connections"], "made": "1.30.2", "how": "built",
 "build": {"command": ["npx", "hyperframes", "render", "videos/hero", "--lang", "{code}", "-o", "{out}"]},
 "every_language": true}
```

- **`recorded`**: the app driven through a shot (its `open` and `click`) and recorded for
  `seconds`, as an MP4, out of sight: a Mac app's window by shots-kit itself with ScreenCaptureKit
  (`shots-kit video`, in the VM like its pictures, #65); an iPhone app's by
  `product-kit driver ios-simulator`; another app's by its manifest's driver.
- **`built`**: put together by a command from the current pictures and the app's own text
  (Hyperframes, Remotion, ffmpeg; a poster from its video): `{out}` is the file to write,
  `{code}` the language, `{site}` and `{repo}` the checkouts.
- Anything else is **made by hand**: named when a window it shows changed, never remade.

`every_language` makes each language's copy in its folder (`languages[].assets`); `language`
names the one a copy is in. A video is out of date when a window it `shows` was recorded from a
newer app version than it was `made` from (`shots/trees/versions.json`; a driver's app is read
from the manifest's `app`, a Mac or iPhone app's Info.plist). `videos` remakes those, or the ones
named, or all with `--all`, sets `made`, and lists the hand-made ones that are out of date;
`--dry-run` says what it would make.

## The files

`shots/*.swift`, in the order `shots/SOURCES` lists: `core.swift` (the config, the manifest,
the masks, the page, the asset check), `tree.swift` (what a screen shows, as masked text, from
any driver's elements), `macos.swift` (the Mac's accessibility elements, looks, screens,
launching, the lanes), `render.swift` (drawn by the project), `command.swift` (a driver of the
project's choosing), `vm.swift` (in a VM), `main.swift` (the commands). `shots-kit` builds them
together; `shots-kit source` prints them as the one file `vendor` copies into a project, which
builds on its own.

## Without a website

With no `shots.site` (and no `--site`), `shots/shots.json` is in the project's own checkout
and its files are the repo's. `coverage` then checks the README's and the docs' assets against
that one list: `shots.repo_assets` isn't used.

## One list, or two (#36)

Every picture, GIF and video is in **one list** when the site is on the same branch as the
code: no site (above), or a site in a folder of the checkout (`shots.site: "site"`). Its
manifest then lists the README's and the docs' files too, each with `"in": "repo"` (paths from
the checkout). `shots-kit migrate` folds an old `shots.repo_assets` list into it.

**A site on another branch or in another repository** (a `gh-pages` branch, its own repo)
keeps the list of what's on it there, and the README's and docs' list stays on the code's
branch (`shots.repo_assets`). Each branch's pull requests must pass the asset check on their
own, and with one list a new README picture would need a second pull request on the other
branch. `coverage` reads the two as one, so nothing goes unlisted; `migrate` says so and
changes nothing.

## Commands

| Command | Does |
|---|---|
| `check [--look] [names]` | What changed in each window, and which videos and staged pictures show one that did. Exits 1 if anything did. `--look` compares looks too, which needs each window in front: only while the Mac is idle. |
| `update [names]` | Retakes the pictures whose window changed (or the ones named), records their trees and looks, and updates the page: each picture's size, its clickable areas, and `?v=` on every asset link. Copies the README's pictures from the site's. |
| `record <names>` | Records the named windows' trees as they read now, without retaking their pictures: after marking more of a window as data. |
| `tree <name>` | Prints a window's masked tree, for writing its entry. |
| `audit [names]` | Each window checked for what VoiceOver can't name, with real data in its lists. |
| `readme` | Copies the site's pictures the README uses into it, in every language. Files only. |
| `coverage` | **The asset check**: every image, GIF and video the site, the README and the docs use is a shot's picture or listed, with the windows it shows (`shows` and `made`) or why it shows none (`none`). Files only, so it runs in CI. |
| `video <shot> --out <file> [--seconds N] [--language CODE]` | Records a Mac app's shot as an MP4 (`--out` from the site): the window opened, placed and in front, its clicks while it records (#65). In the VM with `--vm` or `vm.default`. `videos` runs it for each recorded video. |
| `poster <video> <image> [--at SECONDS]` | A still from a video, JPEG or PNG by its name: a video's poster, `built` from it (#65). Files only. |
| `videos [names] [--all] [--dry-run]` | Remakes the videos made by script (`recorded`, `built`) whose windows changed, in every language, and sets `made`; names the hand-made ones that are out of date (#44). |
| `alt [names] [--since REF]` | Each picture's alt text wherever it's shown, in every language, and what changed in its window's tree since `REF`: the packet for rewriting the alt text after a retake (#39). Files only. |
| `coverage-test` | Where `coverage` looks for media, on made-up pages. |
| `mask` | Prints each line it reads as a tree would show it: the numbers, dates and the project's own values masked, in every language it shows. Files only, for trying `shots.masks`. |
| `mask-test` | The masks on made-up labels in English, Chinese, French, German, Arabic and Japanese. |
| `migrate` | Folds the README's list (`shots.repo_assets`) into the manifest, when the site is on the same branch; says why not otherwise. Files only. |
| `vendor [--check]` | Copies the tool's source into the project (`shots.vendor`), so its CI can build it without the plugin, with `AccessibilityAudit.swift` beside it unless the project has its own (`shots.audit`). |
| `version` | |

Options: `--site DIR` (the site's checkout), `--repo DIR` (the project's; the checkout this
runs in by default), `--app PATH` (another copy of the app, such as a development build),
`--language CODE` (one language only), `--vm` and `--here` (in a VM, or on this Mac's screen;
below), `--wait-away MINUTES` (wait, silently and with the lanes free, for the Mac to be idle,
for the shots that need the real screen).

## Sharing the Mac

On this Mac (not `--vm`), it needs Accessibility and Screen Recording for the terminal it runs in, and a Retina screen.
It takes the app's Mac lane and `screen` (`mac-lane`, from the shared-mac plugin) only while it
reads or takes windows. Reading a tree needs no focus; a picture, a look or a real click needs
the window in front, which happens only while the Mac is idle (`MAC_LANE_IDLE`, 90 s by
default). Otherwise those shots are reported as **not taken**, and why; nobody is ever asked to
step away. On a Mac whose menu bar hides itself, a shot of a status item or its popover
shows the menu bar first, as a person does, with the pointer at the top of the screen, and puts
the pointer back afterwards; that's a pointer move, so it's taken only while the Mac is idle too
(NetworkMonitor#526). It quits and relaunches the app, and however the run ends puts the installed copy
back running if it was, with its windows where they were.

## In a VM

`--vm` (or `shots.vm.default` in the config, unless `--here`) takes the pictures in a
throwaway macOS VM rather than on this Mac's screen (#10): `mac-vm`, from the shared-mac
plugin. The VM has its own screen, pointer and focus, so nothing shows on the person's screens,
no shot waits for the Mac to be idle or is reported as not taken, real clicks are fine, and
this Mac's copy of the app is never quit. `check`, `update`, `record`, `tree` and `audit` go
there; the commands that read files stay here.

1. `vm.prepare` runs here, in the project, writing into `$SHOTS_VM_DIR` what has to be made
   from this Mac (other apps' icons, its time zone).
2. Into a shared folder go the tool itself, the app (the manifest's, or `--app`; zipped, as a
   bundle's links don't survive the shared folder), a copy of the project's and the site's files
   (what git tracks), `vm.files`, and what `vm.prepare` made. A socket, FIFO or device in
   `vm.files` is left out and named: only a process on this Mac can use it (#126).
3. `mac-vm run --display <vm.display>` boots a clone with that screen: of the project's own
   image (`vm.image`), or of the golden one. Inside, the app is quit, installed where the
   manifest says unless that's the same app already (so what an image approved for it stays),
   `vm.files` go to the same place, the settings daemon starts again so the app reads them,
   `vm.setup` runs from the project's copy (with `$SHOTS_VM_DIR`), then the same command, which
   takes the VM's screen whenever it needs it. A system alert that keeps the app's window from
   coming forward there (macOS asking again whether captures over SSH may bypass the window
   picker) is answered Allow.
4. Each file the run changed or added comes back to the site and the project. Nothing else is
   touched, so a change made here meanwhile stays.

The VM is a fresh Mac: none of this Mac's data, settings, accounts or apps unless `vm.files`,
`vm.prepare` and `vm.setup` put them there, and its own wallpaper and scale. What needs a person
once (a system extension allowed, a content filter, Location Services) goes in the project's
image (#12): `mac-vm image <name>`, then `mac-vm provision --image <name> --display 3200x2000
<script>` installs the app while the approvals are given with `mac-vm look`/`vnc`, and
`vm.image` names it. A project switching to it
compares a run's pictures with its current ones first. It takes no Mac lane; `mac-vm` holds
one of the two VM lanes. One VM run per site at a time.

## `.product-kit.json`

`shots`, every key optional, and `site.url` (shared with docs-kit).

| Key | Meaning |
|---|---|
| `shots.site` | The site's checkout, from the project's main checkout, so it's the same from any worktree: `../App-site`. Without it (or `--site`), the manifest is the project's own. |
| `shots.repo_assets` | The README's and the docs' list of their assets (`assets.json`), when the site is on another branch. |
| `shots.lane` | The app's Mac lane (its bundle id's last part, lowercased). |
| `shots.launch.background` | Launch arguments that open the app's windows behind the others without activating it, for commands that only read trees: `["-background", "YES"]`. The app has to support them. |
| `shots.launch.language` | Launch arguments that show the app in a language, `{code}` for its code (`["-AppleLanguages", "({code})"]`). |
| `shots.strings` | The app's table for a language in its bundle, for naming elements in that language (`Contents/Resources/{code}.lproj/Localizable.strings`). |
| `shots.audit` | The project's own `AccessibilityAudit.swift` to build with, so `audit` uses the rules its tests do; product-kit's copy otherwise. |
| `shots.vendor` | Where `vendor` copies the source (`Scripts/shots-kit.swift`). |
| `shots.vm.default` | `true`: run in a VM unless `--here` (#10). |
| `shots.vm.display` | The VM's screen in pixels, shown at 2x: `3200x2000` (1600×1000 points, the default), big enough for the app's windows. |
| `shots.vm.files` | Files and folders of this Mac copied to the same place in the VM before the app opens (`~` the home folder): the app's data and settings, for pictures that show them. |
| `shots.vm.setup` | A command run in the VM from the project's copy, after the app is installed (`$SHOTS_APP`) and before any picture: the app's first-run state. What `vm.prepare` made is in `$SHOTS_VM_DIR`. |
| `shots.vm.prepare` | A command run on this Mac, in the project, before the VM starts, writing into `$SHOTS_VM_DIR` what has to be made from this Mac: other apps' icons, its time zone (#12). |
| `shots.vm.image` | The project's own image (`mac-vm image <name>`) to clone, set up once with the app's approvals, rather than the golden image (#12). |
| `shots.branches` | `{"site": "gh-pages", "repo": "main"}`: the branches the asset check's report names. |
| `shots.masks` | The project's own values that change by themselves, masked after numbers and dates: a list of `{"pattern": …, "as": …}`, applied in order to text whose numbers already read `#`. A network speed: `{"pattern": "#\\s?([KMGT]?B/s)", "as": "# ‹unit›"}`; a price: `{"pattern": "[$€£]#", "as": "‹money›"}`. |
| `shots.keep_width` | Roles whose width is kept, numbers and all, because they're drawn at one width whatever they show: a menu-bar readout, `["AXMenuBarItem"]`. Any other element with a number keeps only its height. |
| `shots.media` | The site's folder of pictures, GIFs and videos (`assets`). |
| `shots.page` | The site's page with the pictures and their clickable areas, in the first language (`index.html`); each other language names its own (`languages[].page`). |
| `languages`, `lang.source` | The languages the project shows (shared with lang-kit): their dates and times are masked. |
| `site.url` | The site's address: links to the media folder written with it (a social card's `<meta>`) are the site's. |

## `shots/shots.json`

On the site, or in the project's checkout when it has none. NetworkMonitor's (on its `gh-pages`) is the full example of an app's windows; claude-profiles-mac's (on `main`) of drawings.

| Key | Meaning |
|---|---|
| `app`, `bundle` | The installed app and its bundle id. Not with `render`. |
| `render` | Pictures the project draws itself: `build` and `command`, `{out}` for the folder. Its shots have only `name`, `file` and `render`. |
| `driver` | A program that opens each screen: `command`, `build`, and `serve` and `ready` for a server it needs for the run (#35, #46); product-kit's own: `product-kit driver ios-simulator` (#43), `product-kit driver web` (#46). `app` and `bundle` are then optional, and a shot needs only `name` (above). |
| `shots` | One per picture or checked window: `name`, `file` (the picture, from the site's root; none for a window only checked), `open` (launch arguments), `window` (its title, or an element such as `AXPopover`), `click`, `scroll`, `waitFor`, `when` (taken only when that shot's window changed: a costly one), `skipIf`, `ignore`, `data` (regions that are data: `from`, `until`, `skip`, `optional`), `crop`, `areas` (clickable areas on the page: `match`, `element`, `parent`, `pad`, `h`), `always`. |
| `assets` | Every other image, GIF and video the site uses: `file`, and `shows` (shots) with `made` (the app version), or `none` (why it shows no window), and `stale` (the issue its remake waits on). `in`: `repo` for the README's and the docs' files, when the site is on the same branch. `how` it's made: `taken`, `drawn`, `recorded`, `built` or `hand` (the default for one that `shows` windows). |
| `languages` | Other languages the site has a page in: `code`, `page`, `assets` (its pictures' folder), `specs` (labels the app's table can't translate). Each shot is taken again in each. |

An element is written `Role:label`, `Role:~part of a label`, `Role#identifier` (#43) or `Outer>Inner`.

## A new project

Pictures the project draws (no app to open, no screen): `shots/shots.json` with `render`, its
drawings made the same every run, `shots-kit check` until every picture is as drawn, then
`shots-kit vendor` and `coverage` in CI. Otherwise:

1. A `shots` section in `.product-kit.json`, and `shots/shots.json` on the site with a shot
   for each picture (`shots-kit tree <name>` prints what a window reads as, for its `data`).
2. `shots-kit update` once, to record every tree, then `shots-kit coverage` until every asset
   is listed.
3. `shots-kit vendor`, and `coverage` in CI (built with
   `swiftc -O -parse-as-library <vendored copy> <AccessibilityAudit.swift>`).
4. After each release, once it's installed: `shots-kit update`.

## Tests

`tests/test-shots-kit.sh`, run by `tests/run.sh`: it builds, runs `coverage-test`, and checks
the asset check, the config and vendoring on a made-up project and site, `check` and
`update` on a made-up project that draws its own pictures, `check`, `update`, `tree` and
`record` through a stand-in driver (#35), and a run in a VM with a stand-in
for `mac-vm` (what goes in, what comes back, the config). What needs an app and the screen is
checked against NetworkMonitor's pictures when the tool changes.

## Not yet

Windows and Android drivers: phase 3 (#48).
