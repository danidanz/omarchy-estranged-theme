# Estranged for Omarchy

A cold, dark, alienated theme inspired by the mood of Guns N' Roses' "Estranged" and the imagery of its 1993 video: a night ocean, dolphins under a storm, an abandoned tanker in fog, rain on a window, and a lone guitarist rising out of the sea. Deep ocean blues and steel grays with pale, cold highlights and a muted steel-blue accent. It has five original wallpapers, and each one has a silent intro that settles into the desktop image.

![Shoreline, Dolphins, Tanker, Rain Window, Rising Solo](screenshots/gallery.webp)

## Install

From a git repository (once the theme is published as `omarchy-estranged-theme`):

```sh
omarchy theme install https://github.com/<you>/omarchy-estranged-theme.git
```

From the release tarball, without a git repository:

```sh
mkdir -p ~/.config/omarchy/themes
tar -xzf estranged-theme.tar.gz -C ~/.config/omarchy/themes
omarchy theme set estranged
```

To apply this theme again, run `omarchy theme set estranged`.

To select the next wallpaper, run `omarchy theme bg next`.

To enable the intros, run `omarchy theme bg intro enable`. Hyprland animations must also be on.

## Wallpapers

| Wallpaper | Scene | Intro |
| --- | --- | --- |
| [Shoreline](backgrounds/1-shoreline.webp) | A lone figure stands on a cold rocky shore at night, facing a dark ocean under heavy clouds. | Clouds drift and waves roll in, then the picture settles. |
| [Dolphins](backgrounds/2-dolphins.webp) | A pod of dolphins glides beneath the surface of a dark storm sea, lit by pale light from above. | The dolphins glide and the light rays sway, then the picture settles. |
| [Tanker](backgrounds/3-tanker.webp) | A rusted, abandoned tanker sits adrift in thick cold fog on a flat grey sea. | Fog drifts across the ship, then the picture settles. |
| [Rain Window](backgrounds/4-rain-window.webp) | Rain runs down a tall window at night above an empty chair, with a cold blurred city beyond. | Rain streams down the glass, then the picture settles. |
| [Rising Solo](backgrounds/5-rising-solo.webp) | An anonymous long-haired guitarist in silhouette, waist-deep in a stormy ocean, plays a solo under cold light breaking through the clouds. | The guitarist rises out of the waves into the solo, then the picture settles. |

Each WebP image measures 3840 × 2160 pixels. Each H.264 intro runs for about 6 seconds at 3840 × 2160 and 24 frames per second, with no audio.

The artwork is original and AI-generated. It is inspired by the song's mood and does not reproduce frames from the music video or depict any band member.

## Preview

[![Estranged with terminal and system monitor windows on the Rising Solo wallpaper](preview.png)](preview.png)
