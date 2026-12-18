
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

The screenshots are illustrative design previews.
Movie covers and media artwork have been replaced
with AI-generated demonstration graphics.

---

## Installation

Installing Damify is simple.

No additional software or plugins are required.

1. Open your Jellyfin web interface.
2. Sign in with your administrator account.
3. Open the administration Dashboard.
4. Locate the Custom CSS field in your server settings.
5. Copy the CSS code below.
6. Paste the code into the Custom CSS field.
7. Save your settings.
8. Refresh your browser.

The location of the Custom CSS field may vary depending
on your Jellyfin version.

### CSS Installation Code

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

---

## Download

Download the Damify CSS configuration file directly
from this repository.

[Download Damify CSS Theme](https://raw.githubusercontent.com/damisoft-ch/Damify-Jellyfin-Theme/main/damify-jellyfin-theme.css)

[GitHub Releases](https://github.com/damisoft-ch/Damify-Jellyfin-Theme/releases)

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

You can customize the accent color by changing
the hue value.

| Color | Hue |
|---|---|
| Damify Pink | 322 |
| Purple | 280 |
| Blue | 210 |
| Cyan | 180 |
| Green | 120 |
| Orange | 30 |
| Red | 0 |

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
Jellyfin media libraries.

A separate library icon package is planned.

---

## External CSS Resources

Damify uses centrally hosted CSS resources and images
provided by Damisoft Groupe.

Main CSS directory:

https://damify.damisoft.ch/css/

An active internet connection and access to the Damisoft
server are required to load the external resources.

Updates to the centrally hosted CSS files may automatically
affect existing Damify installations.

---

## Compatibility

Damify is designed for the Jellyfin web interface.

Compatibility may vary depending on the Jellyfin version,
web browser, device and client application.

Native Jellyfin applications may not support all
custom CSS features.

---

## Uninstallation

To remove Damify:

1. Open your Jellyfin administration Dashboard.
2. Locate the Custom CSS field.
3. Remove the Damify CSS code.
4. Save your settings.
5. Refresh your browser.

Your media files and Jellyfin libraries will remain unchanged.

---

## Important Legal Notice

Damify is an independent third-party CSS theme
for Jellyfin.

**Damify is not a streaming service.**

Damisoft Groupe does not provide:

- Movies or television series
- Live TV streams
- IPTV subscriptions or playlists through this theme
- Music or music streaming services
- Access to third-party media content

Damify only changes the visual appearance of an
existing Jellyfin installation.

Users are responsible for their own media libraries,
content and compliance with applicable copyright laws.

The media artwork shown in the demonstration screenshots
is illustrative and does not represent available content.

Damify is not affiliated with, sponsored by or endorsed
by the official Jellyfin project.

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
- Damify: https://damisoft.ch/sdm_downloads/jellyfin/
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
  Copyright © 2027 Damisoft Groupe
</p>
