<img src="media/image.jpg" width="380" alt="Gifmaker">

# Gifmaker

A Python CLI tool for generating stylized, randomized GIFs, videos, and stitched images.

It extracts random or sequential frames from a video, GIF, or image, optionally applies color filters, deep-fry compression, and dynamic text overlays, then stitches or renders the result as an animation, video, or static image.

---

## Why?

It might be useful in the realm of human verification.

<img src="media/mean.gif" alt="Example output">

And memes.

---

## Index

1. [Installation](#installation)
2. [Usage](#usage)
3. [Arguments](#arguments)
4. [Colors](#colors)
5. [More Information](#more)
6. [License](#license)

---

<img src="media/installation.gif" alt="Installation">

---

## Installation <a name="installation"></a>

Requires **Python 3.11+** (for `tomllib` when using `--script`).

### Using pipx

```sh
pipx install git+https://github.com/madprops/gifmaker.git --force
```

This makes the `gifmaker` command available globally.

### Using Nix (Flake)

Run directly without installing:

```sh
nix run github:madprops/gifmaker -- --help
```

Or install into your profile:

```sh
nix profile install github:madprops/gifmaker
```

For local development, enter the dev shell from a cloned checkout:

```sh
nix develop
```

### Manual (venv)

Clone the repository and enter the directory:

```sh
git clone --depth 1 https://github.com/madprops/gifmaker.git
cd gifmaker
```

Create a virtual environment and install dependencies:

```sh
python -m venv venv
venv/bin/pip install -r requirements.txt
```

Or run `scripts/venv.sh` to create the virtual environment and install dependencies in one step.

You can run `scripts/test.sh` to verify everything works using `scripts/test.toml`.

---

<img src="media/usage.gif" alt="Usage">

---

## Usage <a name="usage"></a>

If installed via `pipx` or Nix, run `gifmaker` directly.

If using the manual virtual environment, run:

```sh
venv/bin/python -m gifmaker.main
```

Or use the included `./run.sh` helper script. Relative paths work from any directory.

On success, `gifmaker` prints the generated output file path to `stdout` (making it easy to capture in scripts), while diagnostics and errors go to `stderr`.

### Basic Examples

Both `--input` (`-i`) and `--output` (`-o`) are required (unless supplied via `--script`):

```sh
gifmaker --input /path/to/video.webm --output /tmp/gifmaker
gifmaker --input /path/to/animated.gif --output /tmp/gifmaker
gifmaker --input /path/to/image.png --output /tmp/gifmaker/out.gif
```

Supported input formats include `webm`, `mp4`, `gif`, `jpg`/`jpeg`, and `png` (other ffmpeg-readable video formats may also work).

### Adding Words

Pass frame captions with `--words`, separated by `;` (one segment per frame):

```sh
gifmaker -i image.png -o /tmp/out.gif --words "Hello Brother ; Construct Additional Pylons"
```

You can also pass words as positional arguments without typing `--words`:

```sh
gifmaker -i image.png -o /tmp/out.gif "What is that? ; AAAAA?"
```

To leave some frames without text, add extra `;` separators (or use `[empty]`). Use `\n` for line breaks and `\t` for tabs within a frame:

```sh
gifmaker -i image.png -o /tmp/out.gif "Hello \n World ; ; Goodbye"
```

> **Note:** Short examples below omit `--input` and `--output` for brevity.

### Dynamic Text Directives

| Directive | Description | Example |
| --- | --- | --- |
| `[random]` | Lowercase random word | `water` |
| `[RANDOM]` | Uppercase random word | `PLANET` |
| `[Random]` | Capitalized random word | `The garden` |
| `[RanDom]` | Title-case random word | `The Machine` |
| `[randomx]` | Exact entry from the random word list | `New York` |
| `[Random N]` | Generate `N` random words | `[Random 3]` -> `Drivers Say Stories` |
| `[xN]` | Repeat/expand a line template `N` times (must be at the end of the line) | `"Buy [Random] [x2]"` -> `Buy Sink ; Buy Plane` |
| `[number]` | Single random digit (`0`–`9`) | `3` |
| `[number N]` | Random `N`-digit number (no leading zero when `N > 1`) | `[number 3]` -> `128` |
| `[number A B]` | Random integer between `A` and `B` inclusive (supports negatives) | `[number 0 10]` -> `7` |
| `[repeat]` / `[rep]` | Repeat the previous generated line (`[repeat N]` / `[rep N]` for `N` extra frames) | `"Buy Buttcoin ; [rep 2]"` (3 total frames) |
| `[empty]` | Insert an empty frame (`[empty N]` for `N` empty frames) | `"hello ; world ; [empty 2]"` |
| `[date]` | Current time formatted with `%H:%M:%S`, or custom [strftime format](https://docs.python.org/3/library/datetime.html#strftime-and-strptime-format-codes) | `[date %Y-%m-%d]` |
| `[count]` | Auto-incrementing counter starting from `1` on first use | `"Match: [count] ; Nothing ; Match: [count]"` |

Example combining `--fillgen` and `[count]` to generate a fresh line on every frame:

```sh
gifmaker -i video.webm -o /tmp/gifmaker --words "[count]: [Random]" --fillgen --frames 10
```

### Full Example

```sh
gifmaker \
  --input /videos/stuff.webm \
  --output stuff/videos \
  --format mp4 \
  --width 600 \
  --delay 300 \
  --fontsize 18 \
  --bgcolor 0,0,0 \
  --words "I want to eat ;; [Random] ; [repeat 2] ;"
```

---

<img src="media/arguments.gif" alt="Arguments">

---

## Arguments <a name="arguments"></a>

Flags accept `--name` and `-name` forms (e.g., `--delay 350` or `-delay 350`), and hyphenated options also accept dashless forms where applicable (e.g., `--wordcolormode`).

### Input & Output

> **input** / **-i** (Type: `str` | Default: `None`)

Path to a source video or image (`webm`, `mp4`, `gif`, `jpg`/`jpeg`, `png`, etc.). Required.

> **output** / **-o** (Type: `str` | Default: `None`)

Destination path. Required.
- If given a **directory** (e.g., `stuff/videos`), saves with a random filename using the `--format` extension.
- If given a **file path** (e.g., `stuff/videos/cat.gif`), deduces the output format from the file extension (`gif`, `webm`, `mp4`, `jpg`, or `png`).

> **format** (Type: `str` | Default: `"gif"`)

Output format when `--output` is a directory: `gif`, `webm`, `mp4`, `jpg`, or `png`.

> **loop** (Type: `int` | Default: `0`)

Loop behavior for GIF output:
- `-1` = Play once (no loop)
- `0` = Loop infinitely
- `1+` = Specific number of loops

> **vertical** (Type: `flag` | Default: `False`)

Stack all selected frames vertically into a single static image. Forces output format to `png` unless `jpg` or `png` is specified.

> **horizontal** (Type: `flag` | Default: `False`)

Stitch all selected frames horizontally into a single static image. Forces output format to `png` unless `jpg` or `png` is specified.

> **remake** (Type: `flag` | Default: `False`)

Re-render all frames from the input in order, skipping filters, deep-fry, and text overlays. Useful for changing `--width`, `--height`, `--delay`, or output format on an existing animation:

```sh
gifmaker --input /path/to/file.gif --output /tmp/out.gif --remake --width 500 --delay 300
```

---

### Words & Random Lists

> **words** (Type: `str` | Default: `""`)

Semicolon-separated lines to draw across frames. Supports all [Dynamic Text Directives](#dynamic-text-directives).

> **wordfile** (Type: `str` | Default: `None`)

Path to a UTF-8 text file with one frame line per line (blank lines produce empty frames). Takes precedence over `--words`:

```text
This is a line
I am a [random]

This is a line after an empty line
[repeat]
[empty]
```

> **separator** (Type: `str` | Default: `";"`)

Line separator character for `--words` and `--randomlist`.

> **fillwords** (Type: `flag` | Default: `False`)

When there are more frames than word lines, keep repeating the last line on all remaining frames:

```sh
--words "First Line ; Last Line" --frames 5 --fillwords
```

> **fillgen** (Type: `flag` | Default: `False`)

Re-evaluate the first word line template independently for every frame (useful with `[random]`, `[number]`, `[count]`, and `[date]`):

```sh
--words "[random] takes [count] at [date]" --fillgen --frames 5
```

> **randomlist** (Type: `str` | Default: `""`)

Inline list of candidate words/phrases for `[random]` directives, separated by `--separator`:

```sh
--randomlist "cat ; dog ; nice cow ; big horse"
```

> **randomfile** (Type: `str` | Default: bundled `nouns.txt`)

Path to a text file with one random word or phrase per line. Used when `--randomlist` is not set.

> **repeatrandom** (Type: `flag` | Default: `False`)

Allow random words to repeat immediately. By default, words are drawn without replacement until the pool is exhausted, then reshuffled.

---

### Timing, Frames & Sizing

> **delay** (Type: `str` | Default: `700`)

Delay between frames in milliseconds (smaller = faster). Also accepts duration units (`ms`, `s`, `m`, `h`) and relative `p`/`m` operators, e.g. `--delay 500`, `--delay 1.5s`, or `--delay m200`.

> **frames** (Type: `int` | Default: auto / `3`)

Total number of frames to generate. Overrides other frame count sources. If omitted, frame count is inferred from `--framelist`, then `--words`, falling back to `3`.

> **order** (Type: `str` | Default: `"random"`)

Frame extraction order:
- `random` — Pick frames randomly from the source.
- `normal` — Pick frames sequentially from frame `0`, looping back to the start if needed.

> **framelist** (Type: `str` | Default: `""`)

Comma-separated 0-based frame indices to extract in exact order (e.g., `--framelist "2,5,2,0,3"`). Forces sequential playback of those frames and sets the animation length unless `--frames` is also provided.

> **frameopts** (Type: `str` | Default: `""`)

Comma-separated pool of 0-based frame indices to pick from when `--order random` is active (e.g., `--frameopts 0,11,22`).

> **width** (Type: `int` | Default: `None`)

Target frame width in pixels. Preserves aspect ratio automatically if `--height` is omitted.

> **height** (Type: `int` | Default: `None`)

Target frame height in pixels. Preserves aspect ratio automatically if `--width` is omitted.

> **nogrow** (Type: `flag` | Default: `False`)

Prevent upscaling when `--width` or `--height` exceeds the original frame dimensions.

---

### Text Positioning

> **left** / **right** / **top** / **bottom** (Type: `int` | Default: `None`)

Pixel offset from the corresponding edge (`left` or `right` for horizontal placement; `top` or `bottom` for vertical placement).
- If neither edge on an axis is set, the text is centered on that axis.
- **Negative values** offset from the **center** instead of the edge: e.g., `--top -100` shifts up 100px from center, and `--right -100` shifts right 100px from center.

---

### Typography, Box & Colors

> **font** (Type: `str` | Default: `"sans"`)

Font family for text overlays:
- Built-in: `sans`, `serif`, `mono`, `bold`, `italic`, `cursive`, `comic`, `nova`
- Dynamic: `random` (one random font for all frames), `random2` (a random font per frame)
- Custom: path to a `.ttf` or `.otf` font file

> **fontsize** (Type: `int` | Default: `60`)

Font size in points. Supports relative `p`/`m` operators.

> **fontcolor** (Type: `str` | Default: `"255,255,255"`)

Text color. See [Colors](#colors).

> **bgcolor** (Type: `str` | Default: `None`)

Draw a semi-transparent background rectangle behind the text with this color. See [Colors](#colors).

> **opacity** (Type: `float` | Default: `0.66`)

Opacity of the background rectangle (`0.0` = transparent, `1.0` = opaque). Supports relative `p`/`m` operators.

> **padding** (Type: `int` | Default: `20`)

Padding in pixels around the text inside the background/outline box. Supports relative `p`/`m` operators.

> **radius** (Type: `int` | Default: `0`)

Corner border radius in pixels for the background rectangle. Supports relative `p`/`m` operators.

> **outline** (Type: `str` | Default: `None`)

Draw a rectangular border around the padded text box in this color. See [Colors](#colors).

> **outlinewidth** (Type: `int` | Default: `2`)

Thickness of the box outline in pixels (rounded up to an even number if odd). Supports relative `p`/`m` operators.

> **no-outline-top** / **no-outline-bottom** / **no-outline-left** / **no-outline-right** (Type: `flag` | Default: `False`)

Omit individual sides of the box outline.

> **align** (Type: `str` | Default: `"center"`)

Horizontal alignment for multi-line text: `left`, `center`, or `right`.

> **wrap** (Type: `int` | Default: `35`)

Maximum character width before wrapping a line onto a new line. Supports relative `p`/`m` operators.

> **nowrap** (Type: `flag` | Default: `False`)

Disable automatic line wrapping.

> **descender** (Type: `flag` | Default: `False`)

Include font descender height in the bottom text box padding so letters like `y`, `g`, and `p` are fully covered by `--bgcolor` or `--outline`. Disabled by default for consistent vertical alignment.

> **word-color-mode** (Type: `str` | Default: `"normal"`)

Controls per-frame random color updates when consecutive frames share identical text:
- `normal` — Reuses the previous frame's colors whenever the text hasn't changed (less visually jarring when using `[repeat]` or `[xN]`).
- `random` — Re-rolls dynamic colors (`light2`, `dark2`, `lightfont2`, `darkfont2`) on every frame regardless of repeated text.

---

### Filters & Effects

> **filter** (Type: `str` | Default: `"none"`)

Visual filter applied to frames:
- Hue shifts: `hue1` through `hue8`
- Hue pools: `anyhue` (one random hue for all frames), `anyhue2` (random hue per frame)
- Other effects: `gray` (or `grey`), `blur`, `invert`, `none`
- Random pools: `random` (one random filter for all frames), `random2` (random filter per frame)

> **filterlist** (Type: `str` | Default: `""`)

Comma-separated list of filters to apply sequentially per frame (e.g., `--filterlist "hue1,gray,blur"`).

> **filteropts** (Type: `str` | Default: `""`)

Comma-separated pool of allowed filters when `--filter` is `random` or `random2` (e.g., `--filteropts hue1,hue2,hue3,gray`).

> **repeatfilter** (Type: `flag` | Default: `False`)

Allow random filters to repeat back-to-back instead of cycling without replacement.

> **deepfry** (Type: `flag` | Default: `False`)

Apply heavy JPEG compression (quality `3`) to every frame for a crunchy, distorted look.

---

### Seeding & Reproducibility

> **seed** / **frameseed** / **wordseed** / **filterseed** / **colorseed** (Type: `int` | Default: `None`)

Seed the random number generators to reproduce results:
- `frameseed` — Frame selection
- `wordseed` — Random words and ranged numbers
- `filterseed` — Filter selection
- `colorseed` — Random colors
- `seed` — Fallback seed used by any generator whose specific seed is not set

---

### Scripting & Diagnostics

> **script** (Type: `str` | Default: `None`)

Path to a TOML file specifying arguments. See [Scripts](#scripts).

> **verbose** (Type: `flag` | Default: `False`)

Print per-stage execution timings and total frame count to `stderr`.

> **arguments** (Type: `flag` | Default: `False`)

Print a JSON description of all CLI arguments and their defaults to `stdout` and exit.

> **version** (Type: `flag`)

Print the program name and version and exit.

---

### Relative Numeric Operators (`p` and `m`)

Numeric arguments that support relative adjustment (`fontsize`, `delay`, `opacity`, `padding`, `radius`, `outlinewidth`, and `wrap`) accept `p` (plus) and `m` (minus) prefixes relative to their default value.

For example, since `fontsize` defaults to `60`:
- `--fontsize p10` -> `70`
- `--fontsize m10` -> `50`

On `--delay` (default `700`), this also combines with duration units: `--delay p100` -> `800`, `--delay p1s` -> `1700`.

---

## Colors <a name="colors"></a>

Arguments that accept a color (`--fontcolor`, `--bgcolor`, `--outline`) support:

- **RGB triplets**: Three comma-separated values from `0` to `255` (e.g., `0,0,0` for black, `255,80,44`).
- **CSS color names**: Standard named colors via `webcolors` (e.g., `red`, `green`, `black`, `gold`).
- **Random tones**:
  - `light` / `dark` — Pick a random light or dark color once for all frames.
  - `light2` / `dark2` — Pick a random light or dark color on each frame.
- **Font-relative colors** (for `--bgcolor` and `--outline`):
  - `font` — Match the current frame's font color.
  - `lightfont` / `darkfont` — Pick a light or dark contrasting shade derived from the font color (e.g., light red -> dark reddish).
  - `lightfont2` / `darkfont2` — Same, recalculated on each frame.

---

<img src="media/more.gif" alt="More Information">

---

## More Information <a name="more"></a>

### Scripts

Save reusable argument presets as TOML files and load them with `--script "/path/to/script.toml"`:

```toml
input = "media/video.webm"
output = "/tmp/gifmaker_test.gif"
words = "Disregard [Random] ; [repeat] ; Acquire [Random] ; [repeat] ;"
fontcolor = "44,80,200"
fontsize = 80
bgcolor = "0,0,0"
bottom = 0
right = 0
```

> **Note:** CLI flags passed alongside `--script` override keys defined in the TOML file.

### Shell Functions

You can wrap common templates in shell functions. For example, in `~/.config/fish/config.fish`:

```fish
function funstuff
    gifmaker \
        --input /path/to/some/file.png \
        --output /tmp/gifmaker \
        --words "$argv is [Random] [x5]" \
        --bgcolor dark2 --fontcolor light2 \
        --top 0 --fontsize 22 --filter random2 --width 600
end
```

Reload your config and run it:

```sh
source ~/.config/fish/config.fish
funstuff Grog
```

This generates 5 frames of `Grog is [Random]` using the configured layout, colors, and filters.

### Python Integration

To invoke `gifmaker` from another Python program (using `create_subprocess_exec` to avoid shell-quoting issues):

```python
import asyncio
from pathlib import Path

GIFMAKER_COMMON = [
    "gifmaker",
    "--width", "350",
    "--output", "/tmp/gifmaker",
    "--nogrow",
]


async def run_gifmaker(args: list[str]) -> Path | None:
    command = [*GIFMAKER_COMMON, *args]
    process = await asyncio.create_subprocess_exec(
        *command,
        stdout=asyncio.subprocess.PIPE,
        stderr=asyncio.subprocess.PIPE,
    )

    stdout, stderr = await process.communicate()

    if process.returncode != 0:
        print(f"Error: {stderr.decode().strip()}")
        return None

    return Path(stdout.decode().strip())


async def generate_something(who: str, input_path: Path) -> Path | None:
    return await run_gifmaker([
        "--input", str(input_path),
        "--words", f"{who} is\\n[Random] [x5]",
        "--filter", "anyhue2",
        "--opacity", "0.8",
        "--fontsize", "66",
        "--delay", "700",
        "--padding", "50",
        "--fontcolor", "light2",
        "--bgcolor", "black",
    ])
```

---

## License <a name="license"></a>

Licensed under the [GNU General Public License v2.0](LICENSE).
