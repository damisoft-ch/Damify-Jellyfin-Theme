<p align="center">
  <img src="https://damisoft.ch/wp-content/uploads/2026/12/facebook-damisoft-damify-original-2027.jpg" alt="Damify Jellyfin CSS Theme by Damisoft Groupe" width="100%">
</p>

<h1 align="center">Damify – Jellyfin CSS Theme</h1>

<p align="center">
  <strong>Transform your Jellyfin experience.</strong>
  <br>
  A modern, elegant and customizable CSS theme by Damisoft Groupe.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Jellyfin-CSS%20Theme-9458ff?style=for-the-badge">
  <img src="https://img.shields.io/badge/Damisoft-Since%201999-0088ff?style=for-the-badge">
  <img src="https://img.shields.io/badge/Jellyfin-10.11.6-00a4dc?style=for-the-badge">
  <img src="https://img.shields.io/badge/Download-Free-2ea44f?style=for-the-badge">
  <img src="https://img.shields.io/badge/Technology-CSS3-1572B6?style=for-the-badge">
</p>

---

## About Damify

Damify is a modern CSS theme developed by Damisoft Groupe
for the Jellyfin web interface.

Give your personal media library a completely new look
with futuristic neon colors, elegant transparency,
custom backgrounds and rounded media covers.

Damify transforms the visual appearance of your existing
Jellyfin installation without replacing the media server
or its core functionality.

## Features

- Modern and futuristic interface
- Elegant purple and pink neon design
- Custom background images
- Customizable accent colors
- Rounded movie and series covers
- Adjustable background darkness
- Adjustable header transparency
- Custom media library icons
- Redesigned media detail pages
- Centralized CSS resources
- Easy installation
- Free to use

---

## Screenshots

### Home Screen

Experience a modern and visually appealing home screen
with custom media library categories.

<p align="center">
  <img src="https://damisoft.ch/wp-content/uploads/2026/12/Damify-Streamingwelt-cover-Filmplakaten-skin-theme-css-original-2027.jpg" alt="Damify Jellyfin Home Screen" width="100%">
</p>

### Movie Library

Discover a futuristic movie library with elegant
rounded covers and vibrant background effects.

<p align="center">
  <img src="https://damisoft.ch/wp-content/uploads/2026/12/Neon-Lila-Filmgalerie-Filme-Covers-ansicht-damify-ansicht-original-2027.jpg" alt="Damify Jellyfin Movie Library" width="100%">
</p>

### Media Details

Enjoy a redesigned media detail page with a modern
cinematic appearance.

<p align="center">
  <img src="https://damisoft.ch/wp-content/uploads/2026/12/Damify-Detailansicht-Serien-Skin-Theme-Jellyfin-original-2027.jpg" alt="Damify Jellyfin Media Details" width="100%">
</p>

These screenshots are illustrative design previews.
Movie covers and media artwork have been replaced
with AI-generated demonstration graphics.

---

## Download Damify

Download the Damify CSS configuration file directly
from this GitHub repository.

<p align="center">
  <a href="https://raw.githubusercontent.com/damisoft-ch/Damify-Jellyfin-Theme/main/damify-jellyfin-theme.css">
    <img src="https://img.shields.io/badge/GET%20DAMIFY-CSS%20THEME-9458ff?style=for-the-badge&logo=github">
  </a>
</p>

- [CSS Configuration File](https://github.com/damisoft-ch/Damify-Jellyfin-Theme/blob/main/damify-jellyfin-theme.css)
- [GitHub Releases](https://github.com/damisoft-ch/Damify-Jellyfin-Theme/releases)

---

## Installation Guide

Installing Damify takes only a few minutes.

No additional software or Jellyfin plugins are required.

### Step 1 – Download the CSS File

Download the following file from this repository:

`damify-jellyfin-theme.css`

Open the downloaded file with a text editor such as
Notepad, Notepad++, Kate or Visual Studio Code.

### Step 2 – Open the Jellyfin Dashboard

1. Open your Jellyfin web interface.
2. Sign in with your administrator account.
3. Open the administration Dashboard.
4. Locate the Server section in the left sidebar.
5. Select Branding.

### Step 3 – Open Custom CSS Code

On the Branding page, scroll down until you find
the Custom CSS Code text field.

Navigation:

**Jellyfin → Administration → Dashboard → Branding → Custom CSS Code**

German interface:

**Jellyfin → Administration → Übersicht → Branding → Benutzerdefinierter CSS-Code**

### Step 4 – Insert the Damify CSS Code

Before making changes, save a copy of any existing
custom CSS configuration.

Open the downloaded CSS file in your text editor.

- Press CTRL + A to select the entire CSS code.
- Press CTRL + C to copy the code.
- Switch back to your Jellyfin Branding page.
- Click inside the Custom CSS Code field.
- Paste the code using CTRL + V.

### Alternative – Drag and Drop

If your browser and text editor support text drag and drop,
you can select the entire CSS code in your text editor
and drag the selected text into the Jellyfin Custom CSS field.

Make sure the complete CSS code appears inside the field.

Dragging the CSS file itself into the field is not
supported by all browsers.

If drag and drop does not work, simply use copy and paste.

### Step 5 – Save and Refresh

1. Scroll down to the bottom of the Branding page.
2. Click Save.
3. Return to your Jellyfin home screen.
4. Refresh your browser using CTRL + F5.

Your Damify theme should now be active.

A Jellyfin server restart is normally not required.

---

## Quick Installation

Alternatively, copy the complete CSS code below
directly into the Jellyfin Custom CSS field.

```css
@import url('https://damify.damisoft.ch/css/damify.css');

:root {

  /* Accent Color */
  --accent-h: 322;
  --accent-s: 100%;
  --accent-l: 50%;

  /* Background Image */
  --bgImage: url("https://damify.damisoft.ch/bilder/original.jpg");

  /* Darkness & Opacity */
  --bgdarkness: 0.6;
  --headeropacity: 0.7;
  --itemopacity: 0.8;

  /* Roundings */
  --rounding-media: 12px;
  --rounding-system: 6px;
}

.starRatingContainer,
.mediaInfoCriticRating {
  display: none;
}
```

Keep the @import statement at the beginning of
your custom CSS configuration.

---

## Personal Installation

If you do not want to apply Damify to all users,
Jellyfin also supports individual CSS customization.

1. Open your Jellyfin user settings.
2. Select Display.
3. Locate the Custom CSS Code field.
4. Disable server-provided custom CSS if necessary
   to avoid conflicts with another theme.
5. Insert the Damify CSS code.
6. Save and refresh your browser.

This option applies the theme to your personal
Jellyfin user interface instead of the entire server.

---

## Customization

Damify allows you to customize several visual elements
according to your personal preferences.

| CSS Variable | Description | Default |
|---|---|---|
| `--accent-h` | Accent color hue | 322 |
| `--accent-s` | Color saturation | 100% |
| `--accent-l` | Color lightness | 50% |
| `--bgImage` | Background image | Damify Original |
| `--bgdarkness` | Background darkness | 0.6 |
| `--headeropacity` | Header opacity | 0.7 |
| `--itemopacity` | Media item opacity | 0.8 |
| `--rounding-media` | Media cover rounding | 12px |
| `--rounding-system` | System element rounding | 6px |

### Change the Background

You can replace the default background image with
your own image by changing the following CSS variable:

```css
--bgImage: url("https://example.com/background.jpg");
```

### Change the Accent Color

Customize the accent color by changing the hue value.

| Color | Hue |
|---|---|
| Damify Pink | 322 |
| Purple | 280 |
| Blue | 210 |
| Cyan | 180 |
| Green | 120 |
| Orange | 30 |
| Red | 0 |

### Change Media Cover Roundings

```css
--rounding-media: 12px;
```

Increase the value for more rounded media covers
or set it to 0px for square corners.

---

## Custom Library Icons

Damify also features custom library artwork for
your personal Jellyfin media categories.

- Live TV
- Movies
- TV Shows
- Documentaries
- Music
- Music Videos

The library images can be added manually to your
existing Jellyfin media libraries.

### How to Change Library Images

1. Open your Jellyfin home screen.
2. Select the menu of your media library.
3. Select Edit Images.
4. Upload your preferred library image.
5. Save your changes.

A separate Damify library icon package is planned
for publication on GitHub.

---

## External CSS Resources

Damify uses centrally hosted CSS resources and images
provided by Damisoft Groupe.

Main stylesheet:

https://damify.damisoft.ch/css/damify.css

CSS resource directory:

https://damify.damisoft.ch/css/

The configuration file imports additional CSS resources
from the Damisoft web server.

An active internet connection and access to the Damisoft
server are required on client devices to load these resources.

Updates to the centrally hosted CSS files may automatically
affect existing Damify installations.

---

## Compatibility

Damify is designed for the Jellyfin web interface.

Development environment:

- Jellyfin Server: 10.11.6
- Jellyfin Web: 10.11.6

Compatibility may vary depending on the Jellyfin version,
web browser, device and client application.

Custom CSS applies to Jellyfin Web and compatible
web-based clients.

Native Jellyfin applications may not support custom CSS.

Compatibility with other Jellyfin versions is not guaranteed.

Official Jellyfin CSS documentation:

https://jellyfin.org/docs/general/clients/css-customization/

---

## Troubleshooting

If Damify is not displayed correctly:

- Check your internet connection.
- Verify that the complete CSS code was inserted.
- Make sure the @import statement is at the beginning.
- Check that the Damisoft CSS server is accessible.
- Remove conflicting third-party CSS themes.
- Refresh your browser using CTRL + F5.
- Clear your browser cache if necessary.
- Check your personal Jellyfin display settings.

---

## Uninstallation

To remove Damify:

1. Open your Jellyfin administration Dashboard.
2. Select Branding.
3. Locate the Custom CSS Code field.
4. Remove the Damify CSS code or restore your previous CSS.
5. Save your settings.
6. Refresh your browser.

If you installed Damify in your personal display settings,
remove the CSS code from that location instead.

Your media files and Jellyfin libraries will remain unchanged.

---

## Important Legal Notice

Damify is an independent third-party CSS theme
for Jellyfin.

**DAMIFY IS NOT A STREAMING SERVICE.**

Damisoft Groupe does not provide:

- Movies or television series
- Live TV streams
- IPTV subscriptions or playlists through this theme
- Music or music streaming services
- Access to third-party media content
- Media hosting or streaming accounts

Damify only changes the visual appearance of an
existing Jellyfin installation.

Users are responsible for their own media libraries,
content and compliance with applicable copyright laws.

The media artwork shown in the demonstration screenshots
is illustrative and does not represent available content.

Damify is not affiliated with, sponsored by or endorsed
by the official Jellyfin project.

Jellyfin and its associated trademarks belong to
their respective owners.

---

## Support & Feedback

Found a bug or have an idea for improving Damify?

Please use the GitHub Issues section to report problems
or submit feature requests.

[Report an Issue](https://github.com/damisoft-ch/Damify-Jellyfin-Theme/issues)

---

## About Damisoft Groupe

Damisoft Groupe is a non-profit technology initiative
founded on September 9, 1999, in Langenthal, Switzerland.

Our passion is technology, Linux, software development,
open-source projects and digital innovation.

Technology should help people work more easily,
efficiently and creatively.

### Official Websites

- Damisoft Groupe: https://damisoft.ch
- GitHub: https://github.com/damisoft-ch
- Jellyfin: https://jellyfin.org

---

<p align="center">
  <strong>Damify – Transform your Jellyfin experience.</strong>
  <br><br>
  Developed by Damisoft Groupe
  <br>
  Switzerland & Germany – Since 1999
  <br><br>
  Made with passion for technology.
  <br><br>
  <strong>Copyright © 2027 Damisoft Groupe</strong>
</p>
