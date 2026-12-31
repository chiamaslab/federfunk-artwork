# FederFunk Naturalist artwork

[**Browse the gallery**](https://chiamaslab.github.io/federfunk-artwork/) · [Download all illustrations](https://github.com/chiamaslab/federfunk-artwork/releases/download/v1.1.1/FederFunk-Illustrations.zip) · [Download bats only](https://github.com/chiamaslab/federfunk-artwork/releases/download/v1.1.1/FederFunk-Bats.zip)

89 transparent PNGs for nature displays, covering **63 bird species and
9 bat species**. The 80 bird illustrations include alternate poses. Search
by name, artist or license in the gallery. Select **Credits & reuse** under
a drawing to see its sources and any edits.

[**See the seven latest repairs**](https://chiamaslab.github.io/federfunk-artwork/#latest) in v1.1.1.
We cleaned up the American Crow, leaning male House Finch, male Lesser
Goldfinch, Pine Grosbeak, Ruby-crowned Kinglet and Violet-green Swallow.
Audubon's plate 233 guided the repair of the walking female Sora's bill
and throat.

[All 31 updated birds](https://chiamaslab.github.io/federfunk-artwork/#updated)
include the Common Raven and Wild Turkey from v1.1.0. The filenames and
species index are unchanged. Extract the full ZIP and keep the PNGs,
species index and credits together. The nine bats are unchanged.

<table>
<tr><td align="center"><img width="215" src="birds/black-capped-chickadee-fuertes.png" alt="Black-capped Chickadee"><br>Black-capped Chickadee</td>
<td align="center"><img width="215" src="birds/habird-flight-haemorhous-mexicanus-2.png" alt="House Finch in flight"><br>House Finch</td>
<td align="center"><img width="215" src="bats/yuma-myotis-flight.png" alt="Yuma Myotis in flight"><br>Yuma Myotis</td></tr>
</table>

[Image credits](CREDITS.txt) · [Reuse terms](LICENSE.md) · [Flight artwork notice](MIT.txt)

## Use with a display

Open the extracted `index.html` for offline browsing. For a single image,
use the PNG link under the drawing. Every PNG carries credit metadata.
Keep [the corresponding credit](CREDITS.txt) with any copy or exported print,
including the applicable license and a description of your changes.

For [FederFunk Naturalist](https://github.com/chiamaslab/federfunk/tree/main/naturalist),
run one of these commands in the companion's `naturalist` directory using
its Python environment. These commands fetch the edition pinned by your
companion. If it pins an older version, use the full ZIP for the latest
cutouts. See [the offline instructions](README.txt) for using the extracted
folder with the renderer. Restart the companion after installation.

```sh
python artwork_library.py --species "Myotis lucifugus" "Lasiurus cinereus"
python artwork_library.py --bats
python artwork_library.py --all
```

For [Thomas Schmid's original FederFunk](https://github.com/tschmid/federfunk)
or another renderer, use [species.json](species.json) on the computer that
builds the picture. Each exact scientific name maps to an ordered list of
relative PNG paths. Pick one variant per species. A missing name has no
match. The display itself needs only the finished picture.

```python
from pathlib import Path
import json

root = Path("FederFunk-Illustrations")
names = json.loads((root / "species.json").read_text(encoding="utf-8"))
files = [root / name for name in names.get("Myotis lucifugus", [])]
```

[manifest.json](manifest.json) records file and pixel SHA-256 hashes,
scientific names, visual reviews, sources, edits and terms. [SHA256SUMS](SHA256SUMS)
covers the release files. The [versioned release](https://github.com/chiamaslab/federfunk-artwork/releases/tag/v1.1.1)
keeps these paths and hashes together.

## Provenance

The collection combines historical plates, restored cutouts, AI-assisted
edits and clearly marked AI-generated studies. An illustration cannot
confirm a species identification. See [the field notes](README.txt) for
the regional Western Red Bat label.

Original contributions are shared with [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
where the contributor holds rights. Other works retain their own terms,
including CC BY-SA 4.0, CC BY 2.0, MIT and public-domain sources.
See [LICENSE.md](LICENSE.md) before redistributing artwork.
