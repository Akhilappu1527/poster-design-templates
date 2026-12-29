# Poster Design Templates

Free, original layout templates for cinematic poster design in Photoshop,
Photopea, Canva or any editor. Each template is a text blueprint: canvas size,
subject placement, title zone, hook line and export settings, so you can rebuild
the layout with your own artwork in minutes.

## Templates

- [Cinematic character poster](templates/cinematic-character-poster.md) - hero subject, giant background shape, title at base
- [Red vs black-and-white vote poster](templates/red-vs-bw-vote.md) - split-version engagement layout
- [Quote hook poster](templates/quote-hook-poster.md) - one emotional line, minimal art

- [Square album cover](templates/square-album-cover.md) - square layout with a worked original example

- [Wedding invitation](templates/wedding-invitation.md) - names, event details and RSVP layout

## Sizes

| Use | Size | Ratio |
| --- | --- | --- |
| Instagram feed | 1080 x 1350 | 4:5 |
| Instagram square | 1080 x 1080 | 1:1 |
| Story / Reel cover | 1080 x 1920 | 9:16 |
| X / Twitter | 1600 x 900 | 16:9 |

## Rules that make templates work

1. Subject readable at thumbnail size - squint test at 10 percent zoom.
2. One hook line only. If everything shouts, nothing is heard.
3. Title never touches the edge: keep at least 5 percent margin.
4. Export sRGB, quality 90+, and check on a phone before posting.

See [examples](examples/victory-style-layout.md) for a filled-in layout.
Part of the cinematic poster toolkit with
[cinematic-poster-video-editing](https://github.com/Akhilappu1527/cinematic-poster-video-editing).

## Verify your export

Install the checker dependency and run the quality gates:

```bash
pip install -r requirements.txt
poster-check export.mp4 --loudness --motion
```

Details: [docs/using-poster-check.md](docs/using-poster-check.md).

## Licence

MIT - use freely, including commercially. Credit appreciated, not required.
