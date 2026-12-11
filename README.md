# roleplay-gifs

> [!WARNING]
> **This repository is archived.** For the maintained API, use [SAPI](https://github.com/sekaiservices/SAPI).

A curated collection of anime roleplay GIFs, organized by action category. GIFs can be used in bots, apps, and other projects.

## Stats

| Statistic | Value |
|---|---:|
| Categories | **70** |
| GIFs | **1,114** |
| Hosting | GitHub Raw CDN |
| Index | [index.json](./index.json) |

## Direct GIF URLs

GIFs follow this URL pattern:

```text
https://raw.githubusercontent.com/sekaiservices/roleplay-gifs/main/{category}/{number}.gif
```

Replace `{category}` with a category name and `{number}` with a valid GIF number for that category. The valid range for each category is listed below and in `index.json`.

For example:

```text
https://raw.githubusercontent.com/sekaiservices/roleplay-gifs/main/hug/1.gif
https://raw.githubusercontent.com/sekaiservices/roleplay-gifs/main/slap/4.gif
https://raw.githubusercontent.com/sekaiservices/roleplay-gifs/main/cry/11.gif
```

## `index.json`

The [`index.json`](https://raw.githubusercontent.com/sekaiservices/roleplay-gifs/main/index.json) file contains the base URL, total counts, and the number of GIFs available in each category.

Fetch this file to discover categories and valid GIF-number ranges dynamically instead of hardcoding them.

Example structure (shortened):

```json
{
  "base_url": "https://raw.githubusercontent.com/sekaiservices/roleplay-gifs/main",
  "total_categories": 70,
  "total_gifs": 1114,
  "categories": {
    "hug": 17,
    "slap": 16
  }
}
```

## Usage

### JavaScript

```js
async function randomGif(category) {
  const response = await fetch(
    "https://raw.githubusercontent.com/sekaiservices/roleplay-gifs/main/index.json"
  );

  if (!response.ok) {
    throw new Error(`Failed to load GIF index: ${response.status}`);
  }

  const index = await response.json();
  const count = index.categories[category];

  if (!count) {
    throw new Error(`Unknown category: ${category}`);
  }

  const number = Math.floor(Math.random() * count) + 1;
  return `${index.base_url}/${category}/${number}.gif`;
}

// Example
const url = await randomGif("hug");
console.log(url);
```

### Python

```python
import random

import httpx


def random_gif(category: str) -> str:
    response = httpx.get(
        "https://raw.githubusercontent.com/sekaiservices/roleplay-gifs/main/index.json",
        timeout=10.0,
    )
    response.raise_for_status()
    index = response.json()

    count = index["categories"].get(category)
    if not count:
        raise ValueError(f"Unknown category: {category}")

    number = random.randint(1, count)
    return f"{index['base_url']}/{category}/{number}.gif"


# Example
print(random_gif("pat"))
```

### npm package

An npm wrapper is also available:

```bash
npm install gifcdn
```

Package: [gifcdn on npm](https://www.npmjs.com/package/gifcdn)

```js
import { random, get, list, categories } from "gifcdn";

await random("hug");       // URL of a random hug GIF
await get("slap", 3);      // URL of slap/3.gif
await list("cry");         // Array of all 46 cry GIF URLs
await categories();        // Array of available category names
```

The package includes TypeScript types and has zero dependencies. It wraps the raw CDN URLs described above.

## Categories

The table below lists all 70 categories in alphabetical order, their GIF counts, a URL pattern, and a preview of the first GIF in each category.

| Category | GIFs | URL pattern | Preview |
|---|---:|---|---|
| `airkiss` | 6 | `.../airkiss/{1..6}.gif` | ![airkiss](https://raw.githubusercontent.com/sekaiservices/roleplay-gifs/main/airkiss/1.gif) |
| `angrystare` | 32 | `.../angrystare/{1..32}.gif` | ![angrystare](https://raw.githubusercontent.com/sekaiservices/roleplay-gifs/main/angrystare/1.gif) |
| `bite` | 20 | `.../bite/{1..20}.gif` | ![bite](https://raw.githubusercontent.com/sekaiservices/roleplay-gifs/main/bite/1.gif) |
| `bleh` | 7 | `.../bleh/{1..7}.gif` | ![bleh](https://raw.githubusercontent.com/sekaiservices/roleplay-gifs/main/bleh/1.gif) |
| `blush` | 41 | `.../blush/{1..41}.gif` | ![blush](https://raw.githubusercontent.com/sekaiservices/roleplay-gifs/main/blush/1.gif) |
| `brofist` | 9 | `.../brofist/{1..9}.gif` | ![brofist](https://raw.githubusercontent.com/sekaiservices/roleplay-gifs/main/brofist/1.gif) |
| `celebrate` | 7 | `.../celebrate/{1..7}.gif` | ![celebrate](https://raw.githubusercontent.com/sekaiservices/roleplay-gifs/main/celebrate/1.gif) |
| `cheers` | 6 | `.../cheers/{1..6}.gif` | ![cheers](https://raw.githubusercontent.com/sekaiservices/roleplay-gifs/main/cheers/1.gif) |
| `clap` | 8 | `.../clap/{1..8}.gif` | ![clap](https://raw.githubusercontent.com/sekaiservices/roleplay-gifs/main/clap/1.gif) |
| `confused` | 8 | `.../confused/{1..8}.gif` | ![confused](https://raw.githubusercontent.com/sekaiservices/roleplay-gifs/main/confused/1.gif) |
| `cool` | 4 | `.../cool/{1..4}.gif` | ![cool](https://raw.githubusercontent.com/sekaiservices/roleplay-gifs/main/cool/1.gif) |
| `cry` | 46 | `.../cry/{1..46}.gif` | ![cry](https://raw.githubusercontent.com/sekaiservices/roleplay-gifs/main/cry/1.gif) |
| `cuddle` | 29 | `.../cuddle/{1..29}.gif` | ![cuddle](https://raw.githubusercontent.com/sekaiservices/roleplay-gifs/main/cuddle/1.gif) |
| `dance` | 33 | `.../dance/{1..33}.gif` | ![dance](https://raw.githubusercontent.com/sekaiservices/roleplay-gifs/main/dance/1.gif) |
| `drool` | 12 | `.../drool/{1..12}.gif` | ![drool](https://raw.githubusercontent.com/sekaiservices/roleplay-gifs/main/drool/1.gif) |
| `evillaugh` | 10 | `.../evillaugh/{1..10}.gif` | ![evillaugh](https://raw.githubusercontent.com/sekaiservices/roleplay-gifs/main/evillaugh/1.gif) |
| `facepalm` | 5 | `.../facepalm/{1..5}.gif` | ![facepalm](https://raw.githubusercontent.com/sekaiservices/roleplay-gifs/main/facepalm/1.gif) |
| `handhold` | 10 | `.../handhold/{1..10}.gif` | ![handhold](https://raw.githubusercontent.com/sekaiservices/roleplay-gifs/main/handhold/1.gif) |
| `happy` | 15 | `.../happy/{1..15}.gif` | ![happy](https://raw.githubusercontent.com/sekaiservices/roleplay-gifs/main/happy/1.gif) |
| `headbang` | 8 | `.../headbang/{1..8}.gif` | ![headbang](https://raw.githubusercontent.com/sekaiservices/roleplay-gifs/main/headbang/1.gif) |
| `hug` | 40 | `.../hug/{1..40}.gif` | ![hug](https://raw.githubusercontent.com/sekaiservices/roleplay-gifs/main/hug/1.gif) |
| `huh` | 6 | `.../huh/{1..6}.gif` | ![huh](https://raw.githubusercontent.com/sekaiservices/roleplay-gifs/main/huh/1.gif) |
| `kiss` | 36 | `.../kiss/{1..36}.gif` | ![kiss](https://raw.githubusercontent.com/sekaiservices/roleplay-gifs/main/kiss/1.gif) |
| `laugh` | 17 | `.../laugh/{1..17}.gif` | ![laugh](https://raw.githubusercontent.com/sekaiservices/roleplay-gifs/main/laugh/1.gif) |
| `lick` | 14 | `.../lick/{1..14}.gif` | ![lick](https://raw.githubusercontent.com/sekaiservices/roleplay-gifs/main/lick/1.gif) |
| `love` | 9 | `.../love/{1..9}.gif` | ![love](https://raw.githubusercontent.com/sekaiservices/roleplay-gifs/main/love/1.gif) |
| `mad` | 25 | `.../mad/{1..25}.gif` | ![mad](https://raw.githubusercontent.com/sekaiservices/roleplay-gifs/main/mad/1.gif) |
| `nervous` | 18 | `.../nervous/{1..18}.gif` | ![nervous](https://raw.githubusercontent.com/sekaiservices/roleplay-gifs/main/nervous/1.gif) |
| `no` | 8 | `.../no/{1..8}.gif` | ![no](https://raw.githubusercontent.com/sekaiservices/roleplay-gifs/main/no/1.gif) |
| `nom` | 46 | `.../nom/{1..46}.gif` | ![nom](https://raw.githubusercontent.com/sekaiservices/roleplay-gifs/main/nom/1.gif) |
| `nosebleed` | 5 | `.../nosebleed/{1..5}.gif` | ![nosebleed](https://raw.githubusercontent.com/sekaiservices/roleplay-gifs/main/nosebleed/1.gif) |
| `nuzzle` | 10 | `.../nuzzle/{1..10}.gif` | ![nuzzle](https://raw.githubusercontent.com/sekaiservices/roleplay-gifs/main/nuzzle/1.gif) |
| `nyah` | 8 | `.../nyah/{1..8}.gif` | ![nyah](https://raw.githubusercontent.com/sekaiservices/roleplay-gifs/main/nyah/1.gif) |
| `pat` | 27 | `.../pat/{1..27}.gif` | ![pat](https://raw.githubusercontent.com/sekaiservices/roleplay-gifs/main/pat/1.gif) |
| `peek` | 6 | `.../peek/{1..6}.gif` | ![peek](https://raw.githubusercontent.com/sekaiservices/roleplay-gifs/main/peek/1.gif) |
| `pinch` | 11 | `.../pinch/{1..11}.gif` | ![pinch](https://raw.githubusercontent.com/sekaiservices/roleplay-gifs/main/pinch/1.gif) |
| `poke` | 17 | `.../poke/{1..17}.gif` | ![poke](https://raw.githubusercontent.com/sekaiservices/roleplay-gifs/main/poke/1.gif) |
| `pout` | 29 | `.../pout/{1..29}.gif` | ![pout](https://raw.githubusercontent.com/sekaiservices/roleplay-gifs/main/pout/1.gif) |
| `punch` | 15 | `.../punch/{1..15}.gif` | ![punch](https://raw.githubusercontent.com/sekaiservices/roleplay-gifs/main/punch/1.gif) |
| `roll` | 7 | `.../roll/{1..7}.gif` | ![roll](https://raw.githubusercontent.com/sekaiservices/roleplay-gifs/main/roll/1.gif) |
| `run` | 26 | `.../run/{1..26}.gif` | ![run](https://raw.githubusercontent.com/sekaiservices/roleplay-gifs/main/run/1.gif) |
| `sad` | 5 | `.../sad/{1..5}.gif` | ![sad](https://raw.githubusercontent.com/sekaiservices/roleplay-gifs/main/sad/1.gif) |
| `scared` | 43 | `.../scared/{1..43}.gif` | ![scared](https://raw.githubusercontent.com/sekaiservices/roleplay-gifs/main/scared/1.gif) |
| `shout` | 9 | `.../shout/{1..9}.gif` | ![shout](https://raw.githubusercontent.com/sekaiservices/roleplay-gifs/main/shout/1.gif) |
| `shrug` | 3 | `.../shrug/{1..3}.gif` | ![shrug](https://raw.githubusercontent.com/sekaiservices/roleplay-gifs/main/shrug/1.gif) |
| `shy` | 17 | `.../shy/{1..17}.gif` | ![shy](https://raw.githubusercontent.com/sekaiservices/roleplay-gifs/main/shy/1.gif) |
| `sigh` | 8 | `.../sigh/{1..8}.gif` | ![sigh](https://raw.githubusercontent.com/sekaiservices/roleplay-gifs/main/sigh/1.gif) |
| `sing` | 19 | `.../sing/{1..19}.gif` | ![sing](https://raw.githubusercontent.com/sekaiservices/roleplay-gifs/main/sing/1.gif) |
| `sip` | 12 | `.../sip/{1..12}.gif` | ![sip](https://raw.githubusercontent.com/sekaiservices/roleplay-gifs/main/sip/1.gif) |
| `slap` | 25 | `.../slap/{1..25}.gif` | ![slap](https://raw.githubusercontent.com/sekaiservices/roleplay-gifs/main/slap/1.gif) |
| `sleep` | 34 | `.../sleep/{1..34}.gif` | ![sleep](https://raw.githubusercontent.com/sekaiservices/roleplay-gifs/main/sleep/1.gif) |
| `slowclap` | 3 | `.../slowclap/{1..3}.gif` | ![slowclap](https://raw.githubusercontent.com/sekaiservices/roleplay-gifs/main/slowclap/1.gif) |
| `smack` | 18 | `.../smack/{1..18}.gif` | ![smack](https://raw.githubusercontent.com/sekaiservices/roleplay-gifs/main/smack/1.gif) |
| `smile` | 20 | `.../smile/{1..20}.gif` | ![smile](https://raw.githubusercontent.com/sekaiservices/roleplay-gifs/main/smile/1.gif) |
| `smug` | 21 | `.../smug/{1..21}.gif` | ![smug](https://raw.githubusercontent.com/sekaiservices/roleplay-gifs/main/smug/1.gif) |
| `sneeze` | 4 | `.../sneeze/{1..4}.gif` | ![sneeze](https://raw.githubusercontent.com/sekaiservices/roleplay-gifs/main/sneeze/1.gif) |
| `sorry` | 4 | `.../sorry/{1..4}.gif` | ![sorry](https://raw.githubusercontent.com/sekaiservices/roleplay-gifs/main/sorry/1.gif) |
| `stare` | 20 | `.../stare/{1..20}.gif` | ![stare](https://raw.githubusercontent.com/sekaiservices/roleplay-gifs/main/stare/1.gif) |
| `stop` | 9 | `.../stop/{1..9}.gif` | ![stop](https://raw.githubusercontent.com/sekaiservices/roleplay-gifs/main/stop/1.gif) |
| `surprised` | 19 | `.../surprised/{1..19}.gif` | ![surprised](https://raw.githubusercontent.com/sekaiservices/roleplay-gifs/main/surprised/1.gif) |
| `sweat` | 4 | `.../sweat/{1..4}.gif` | ![sweat](https://raw.githubusercontent.com/sekaiservices/roleplay-gifs/main/sweat/1.gif) |
| `thumbsup` | 6 | `.../thumbsup/{1..6}.gif` | ![thumbsup](https://raw.githubusercontent.com/sekaiservices/roleplay-gifs/main/thumbsup/1.gif) |
| `tickle` | 9 | `.../tickle/{1..9}.gif` | ![tickle](https://raw.githubusercontent.com/sekaiservices/roleplay-gifs/main/tickle/1.gif) |
| `tired` | 15 | `.../tired/{1..15}.gif` | ![tired](https://raw.githubusercontent.com/sekaiservices/roleplay-gifs/main/tired/1.gif) |
| `wave` | 22 | `.../wave/{1..22}.gif` | ![wave](https://raw.githubusercontent.com/sekaiservices/roleplay-gifs/main/wave/1.gif) |
| `wink` | 32 | `.../wink/{1..32}.gif` | ![wink](https://raw.githubusercontent.com/sekaiservices/roleplay-gifs/main/wink/1.gif) |
| `woah` | 8 | `.../woah/{1..8}.gif` | ![woah](https://raw.githubusercontent.com/sekaiservices/roleplay-gifs/main/woah/1.gif) |
| `yawn` | 10 | `.../yawn/{1..10}.gif` | ![yawn](https://raw.githubusercontent.com/sekaiservices/roleplay-gifs/main/yawn/1.gif) |
| `yay` | 10 | `.../yay/{1..10}.gif` | ![yay](https://raw.githubusercontent.com/sekaiservices/roleplay-gifs/main/yay/1.gif) |
| `yes` | 9 | `.../yes/{1..9}.gif` | ![yes](https://raw.githubusercontent.com/sekaiservices/roleplay-gifs/main/yes/1.gif) |

## License

[MIT](LICENSE) © 2026 [itsfizys](https://github.com/itsfizys)
