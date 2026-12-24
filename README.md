# How casa-rs saves time

[Watch the films and explore the examples](https://bglenden.github.io/casa-rs-performance/) · [Two-page PDF](https://bglenden.github.io/casa-rs-performance/how-casa-rs-saves-time.pdf)

These side-by-side films follow CASA and [casa-rs](https://github.com/bglenden/casa-rs)
through three radio astronomy tasks. Each guide has chapters, English captions
and an experiment you can try in your browser.

| Film | Length | Try it |
| --- | ---: | --- |
| [Statistical weighting](https://bglenden.github.io/casa-rs-performance/statwt.html) | 1:42 | Change the scatter and watch 30 weights respond. |
| [Imaging a radio galaxy](https://bglenden.github.io/casa-rs-performance/imaging.html) | 6:56 | Move a visibility between W-stacking layers and compare the resulting phases. |
| [Flagging and calibration](https://bglenden.github.io/casa-rs-performance/flagging-and-calibration.html) | 3:48 | Follow one channel as a fifth flag changes the decision. |

The [tutorial timings](https://bglenden.github.io/casa-rs-performance/#evidence)
compare complete runs on the same computer. The films zoom in on particular
steps. The imaging film shows two different machines, and its guide also
compares the same imaging call on one Mac mini.

## Running locally

The HTML pages, captions, measurements and print handout live in `site/`.
The [six MP4 files](https://github.com/bglenden/casa-rs-performance/releases/tag/media-v1)
include the three films and three excerpts from the imaging film.

From a checkout with the GitHub CLI installed, run

```sh
gh release download media-v1 --repo bglenden/casa-rs-performance --pattern '*.mp4' --dir site
(cd site && shasum -a 256 -c ../media.sha256)
python3 -m http.server --bind 127.0.0.1 --directory site 8000
```

Open [the local site](http://127.0.0.1:8000/). GitHub Actions fetches and
checks the same files before deploying the site to Pages.
