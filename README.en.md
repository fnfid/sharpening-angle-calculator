# SharpAngle

*Sharpening angle calculator for grinders with a tool rest bar*

[Deutsch](README.md) · **English**

A calculator for grinding machines that use a bar as tool rest. You enter how long your workpiece is and which angle you want. The app tells you where to set the bar and shows everything in a drawing to scale.

SharpAngle comes in two forms. Both calculate the same way, work without internet and store your wheels, machines, holders and angles on the device:

- **In your browser:** **[fnfid.github.io/sharpening-angle-calculator](https://fnfid.github.io/sharpening-angle-calculator/)**. No installation needed, on iPhone, iPad, Android, tablet and PC, and it can be added to the home screen like an app. See [Using it in the browser](#using-it-in-the-browser).
- **As an Android app:** get the APK from [Releases](../../releases), see [Install](#install-and-update).

The language can be switched to English and eight other languages at the very bottom. The screenshots show the English interface.

<p>
  <img src="docs/en/screen-main.png" width="280" alt="Main screen of the app">
  &nbsp;
  <img src="docs/en/drawing.png" width="360" alt="Dimensioned drawing with hook detail">
</p>

## Contents

- [What the app is for](#what-the-app-is-for)
- [Quick start](#quick-start)
- [Reading the drawing](#reading-the-drawing)
- [The three measuring methods](#the-three-measuring-methods)
- [Using the app in detail](#using-the-app-in-detail)
  - [Machine (grinder)](#machine-grinder)
- [Terms and dimensions](#terms-and-dimensions)
- [How it is calculated](#how-it-is-calculated)
- [Saving](#saving)
- [Using it in the browser](#using-it-in-the-browser)
- [Install and update](#install-and-update)
- [Project structure](#project-structure)
- [Notes](#notes)
- [License](#license)

## What the app is for

The workpiece sits in a holder. The holder rests on top of the bar and hooks behind it with a right-angled hook. The cutting edge touches the grinding wheel. The grinding angle depends on four things:

1. the wheel diameter, which shrinks with wear,
2. the length L from the hook to the cutting edge,
3. how high the edge sits above the holder's resting face (transverse offset, Δq),
4. the bar diameter.

From these values the app calculates the bar setting that gives the angle you want.

## Quick start

0. Once: check under **Settings** → **Machine** that the values match your grinder. The default is the Tormek T-4, see [Machine](#machine-grinder).
1. Tap the **Wheel** you are grinding on, e.g. Normal, Japan or Leather strop.
2. Tap the **Holder**, e.g. Knife holder 6 mm.
3. Enter the **Workpiece length L**: from the inside edge of the hook to the cutting edge.
4. Tap a **Grinding angle**: 15°, 20°, 25°, or type your own.
5. Read the large orange value and set the bar to that distance.

## Reading the drawing

<img src="docs/en/drawing.png" width="420" alt="Drawing">

| In the drawing | Meaning |
| --- | --- |
| Grey wheel, "Ø 200 mm" | grinding wheel with its current diameter |
| Small circle at the top | the bar, here with Topbar vertically above the reference point |
| Dark part with hook | the holder. It rests on the bar and hooks behind it. |
| Blue pointed part | the workpiece. Its tip has exactly the angle α. |
| Orange dot on the wheel | the cutting edge, i.e. the contact point |
| α | grinding angle between workpiece and wheel tangent |
| L | length from the inside edge of the hook to the cutting edge |
| T, A or F (orange) | the distance you set on the machine: T for Topbar, A for Radial, F for Frontbar |
| **Hook detail** (circle) | close-up of bar and hook: the two orange dots are the contact points, the orange ring is the point you measure to, and the thin dimension Δq shows the transverse offset as a check. |

## The three measuring methods

In the top left corner of the drawing you switch between **Topbar**, **Radial** and **Frontbar**. All three give the same grind. They only differ in where you measure on the machine.

![The three measuring methods](docs/en/modes.png)

| Method | Where the bar is | What you measure | Example* |
| --- | --- | --- | --- |
| **Topbar** | vertically above reference point P (50 mm right of and 20 mm above the wheel centre) | vertically from P to the **top edge** of the bar | **159.8 mm** |
| **Radial** | anywhere around the wheel | from the wheel surface to the **top side** of the bar, along the line to the wheel centre | 86.9 mm |
| **Frontbar** | horizontally to the right of reference point P (65 mm right of and 30 mm above the wheel centre) | horizontally from P to the **right outer edge** of the bar | 119.4 mm |

\* Wheel Ø 200 mm, L = 140 mm, α = 15°, knife holder Δq = 6 mm, bar Ø 12 mm.

Below the large result, the values for the other two methods are shown in small print. The position of the reference points belongs to the machine and can be changed under **Settings** → **Machine**.

## Using the app in detail

<img src="docs/en/controls.png" width="320" alt="Controls">

**Result.** The large orange value is the distance for the selected method, with one decimal place. More precision makes no sense: 0.1 mm is about 0.08°.

**Workpiece length L.** Tap the field and type. The old value is already selected. − and + change L by 1 mm. Decimals such as 137.5 are allowed.

**Grinding angle.** The three buttons are your favourite angles. The field on the right takes any other angle.

**Holder · transverse offset.** Each button is a holder with its offset Δq. The field on the right takes a one-off value without creating a holder. **Edit** lets you add, rename, change or delete (×) holders.

<img src="docs/en/holders-edit.png" width="320" alt="Editing holders">

**Wheel.** One tap switches the wheel. Only the diameter changes, while length, angle and holder stay as they are. So you can work the same piece on Normal, Japan and leather one after the other.

### Settings

<img src="docs/en/settings.png" width="320" alt="Settings">

Everything you rarely need is here:

- Add wheels (**+ New**), rename, delete and enter the **Wheel Ø D**. Measure the diameter again after every dressing.
- **Favourite angles**: the three quick buttons.
- **Extra longitudinal offset**: only needed if you do not measure L from the inside edge of the hook.
- **Machine**: bar Ø and reference points of your grinder, see the next section.

### Machine (grinder)

Everything that belongs to your grinder is stored as a **Machine**: the **bar Ø** and the position of the reference points for **Topbar** and **Frontbar**. You find it under **Settings** → **Machine**.

<p>
  <img src="docs/en/device.png" width="300" alt="Machine: view">
  &nbsp;
  <img src="docs/en/device-edit.png" width="300" alt="Machine: editing">
</p>

- **Default:** the **Tormek T-4** is set up, with bar Ø 12 mm, Topbar point 50 mm right of and 20 mm above the wheel centre, and Frontbar point 65 mm right and 30 mm up.
- **Switch machine:** tap the button with the machine's name. Switching only changes bar Ø and reference points; length, angle, holder and wheel stay as they are.
- **Protected against accidental changes:** the name and the five values are normally read-only (left picture).
- **Edit:** after tapping **Edit** you can change the six entries, and **Delete** appears (right picture, dashed outline). Editing ends with **Done**, or by itself as soon as you tap anything else, choose another machine or close the settings. Your changes are then saved.
- **New machine:** **+ New** adds another machine, e.g. a second grinder. All values start at 0 and the machine opens straight for editing. While the bar Ø is 0, the app shows a hint that the bar Ø is missing instead of a result.

### More

<img src="docs/en/more.png" width="320" alt="More: reverse check and setup guide">

- **Reverse check**: enter a measured distance and the app shows the angle it gives, e.g. to find the angle of an existing bevel.
- **How to set up**: six steps, with a marker-pen test as a check.
- **Typical angles by tool**: knives, Japanese knives, chisels, plane irons, turning gouges, axes, scissors, leather strop.
- **Good to know when grinding**: burr, order of wheels, heat, direction of rotation, micro-bevel, sharpness test.
- **How it is calculated**: the formulas.

### Language

At the very bottom of the app you choose the language: Deutsch, English, Français, Español, Italiano, Português, Nederlands, Polski, 日本語 or 中文. The app remembers your choice. On first start it uses the phone's language, otherwise English. Numbers are shown to match (e.g. 87.9 or 87,9); you can type either. Names you gave to wheels and holders are not translated.

## Terms and dimensions

| Symbol | Name | Explanation |
| --- | --- | --- |
| Machine | grinder | stores bar Ø and reference points (Topbar, Frontbar); default Tormek T-4 |
| D | wheel diameter | current diameter of the wheel; R = D/2 |
| L | length | inside edge of the hook to the cutting edge, parallel to the holder |
| α | grinding angle | angle per side between the holder's resting face and the wheel tangent at the edge |
| Δq | transverse offset | height of the cutting edge above the face the holder rests on the bar with. To measure it, lay the holder with the workpiece on a table edge the way it sits on the bar, and measure the height of the edge above the table. |
| r | bar radius | half the bar diameter |
| Δl | extra longitudinal offset | correction if L is not measured from the inside of the hook, normally 0 |
| T / A / F | setting | result for Topbar, Radial or Frontbar |

## How it is calculated

> **Explained in detail and step by step**, with drawings and a complete worked example: [How SharpAngle calculates – step by step](docs/calculation.en.md)

The holder rests on the bar and hooks behind it. So the bar centre sits r below the resting face and r in front of the inside edge of the hook:

```math
L' = L - r + \Delta l \qquad h = r + \Delta q
```

Distance d between wheel centre and bar centre:

```math
d = \sqrt{\left(L'\cos\alpha + h\sin\alpha\right)^2 + \left(R + L'\sin\alpha - h\cos\alpha\right)^2}
```

This gives the three settings. P is the reference point relative to the wheel centre, x to the right and y upwards:

```math
T = \sqrt{d^2 - x_P^2} + r - y_P \quad\text{(Topbar)}
```
```math
A = d - R + r \quad\text{(Radial)}
```
```math
F = \sqrt{d^2 - y_F^2} + r - x_F \quad\text{(Frontbar)}
```

The angle depends only on d. Where the bar sits around the wheel does not matter, so all three methods give the same grind.

**Rules of thumb** (Topbar, Ø 200, L 140, 15°): 1° more angle means about 1.3 mm more distance. A 0.5 mm measuring error is about 0.4°. A 1 mm error in the transverse offset is about 0.4°.

## Saving

Everything is saved automatically as soon as you change it: wheels, machines, holders, favourite angles, the last values and the measuring method. The data stays on your device, nothing is sent over the internet.

- **Android app:** **uninstalling** deletes the data, **updating** keeps it.
- **Browser:** each browser keeps its own values, see [Using it in the browser](#using-it-in-the-browser).

## Using it in the browser

Address: **[fnfid.github.io/sharpening-angle-calculator](https://fnfid.github.io/sharpening-angle-calculator/)**

The web page does everything the Android app does: the drawing, the three measuring methods, wheels, machines, holders, favourite angles and the 10 languages. It is free and has no ads. There is no sign-up and there are no cookies.

**Without internet:** after the first visit the browser keeps the page. In a workshop without a connection, simply open it again. When you are online again, it loads the newest version automatically the next time you open it.

**Add it to the home screen like an app:** it then starts with its own icon and without the address bar.

- **iPhone and iPad (Safari):** open the page, tap the share icon (square with arrow), then **Add to Home Screen** and **Add**.
- **Android (Chrome):** open the page, tap the menu **⋮** at the top right, then **Add to Home screen** or **Install app**.
- **PC (Chrome or Edge):** click the **Install** icon on the right of the address bar.

**Saved values:** each browser on each device keeps its own wheels, machines and angles. The web page and the Android app do not share data. Clearing the browser data ("clear history and website data") removes the values. In private or incognito mode nothing is kept.

**At the very bottom of the page** you find links to the Android app, the source code and the [explanation of the calculation](docs/calculation.en.md).

## Install and update

**Install:** Download the latest `SharpAngle.apk` from [Releases](../../releases) to your phone and open it. Android asks once whether to allow apps from this source.

**Update:** The whole interface is one file, `app/src/main/assets/index.html`. Upload the new version there (Add file → Upload files → Commit changes). GitHub builds the app automatically under [Actions](../../actions) and puts it under Releases. Install the new APK over the old one, do not uninstall first.

**Update the web page:** the browser version is `docs/index.html`. Upload the new version there. GitHub Pages publishes it automatically after 1–2 minutes. Changes only in `docs/` or to descriptions (`.md`) do not build a new APK.

## Project structure

```
app/
  src/main/assets/index.html   calculator, drawing, controls (HTML + JavaScript)
  src/main/java/…/MainActivity.java   shows the page in a WebView
  src/main/res/                app icon, colours, name
  build.gradle                 build settings, version number
  debug.keystore               fixed key so updates install over the old version
.github/workflows/build-apk.yml   builds the APK when the app changes
docs/
  index.html                   browser version (GitHub Pages), with description for search engines
  sw.js                        makes the web page work without internet
  manifest.webmanifest, icon*  name and icon for the home screen
  sitemap.xml                  page list for search engines
  calculation.de.md / .en.md   explanation of the calculation
  *.png, en/, calc/            images for the descriptions
```

## Notes

- The angles under "More" are common guide values. The tool maker's specification takes precedence.
- Check new settings with the marker-pen test before removing a lot of material.
- The calculation assumes that the cutting edge touches the wheel and that L, Δq and D are measured correctly.
- Use at your own risk, no warranty.
- SharpAngle is a private project and not affiliated with Tormek AB. Tormek is a trademark of Tormek AB.

## License

Released under the [MIT License](LICENSE). In short: anyone may use, copy, modify and share the app free of charge, as long as the license text is included. The software is provided without any warranty.

---

This project was created with [Claude](https://claude.ai) by Anthropic.
