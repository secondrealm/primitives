# Primitives

**An open vocabulary for computational expression.**

![Visual preview of all 100 Primitives](preview.png)

## About

Primitives is an artistic exploration of human emotion through color and computational aesthetics, created by Second Realm. This repository provides machine-readable records of all 100 Primitives for creative experimentation, research, and development.

Explore [Primitives](https://secondrealm.net/primitives) or visit [Second Realm](https://secondrealm.net).

## Dataset

| File | Description |
| --- | --- |
| [`primitives/`](primitives/) | 100 individual JSON records |
| [`primitives.json`](primitives.json) | Complete JSON dataset |
| [`primitives.csv`](primitives.csv) | Flattened dataset for analysis |
| [`schema.json`](schema.json) | JSON Schema for data validation |
| [`preview.png`](preview.png) | Visual overview of the collection |

## Data Model

Each JSON record has these top-level properties:

| Field | Type | Description |
| --- | --- | --- |
| `name` | String | Primitive name. |
| `description` | String | Natural-language description. |
| `image` | String | Embedded SVG image data URI. |
| `external_url` | String | URL associated with the Primitive. |
| `attributes` | Array of objects | Metadata attributes, each with a `trait_type` and `value`. |

Attribute objects have a required `trait_type` and `value`. The optional `display_type` is a string; the dataset uses `"number"` for Generation.

| Attribute (`trait_type`) | Value type | Description |
| --- | --- | --- |
| `Palette` | String | Palette name. |
| `Emotion` | String | Emotion label. |
| `Color` | String | Color name. |
| `RGB` | String | RGB triplet. |
| `HEX` | String | Hexadecimal color value. |
| `Sentiment` | String | Sentiment label. |
| `Generation` | Integer | Generation value. |
| `Directionality` | Integer | Directionality parameter. |
| `Complexity` | Integer | Complexity parameter. |
| `Dynamism` | Integer | Dynamism parameter. |
| `Texture` | Integer | Texture parameter. |
| `Chaos` | Integer | Chaos parameter. |
| `Harmony` | Integer | Harmony parameter. |
| `Intensity` | Integer | Intensity parameter. |
| `Primitive ID` | String | Primitive identifier; represented as `primitive_id` in the CSV. |

## Usage

Retrieve an individual Primitive with cURL:

```sh
curl -fsSL https://raw.githubusercontent.com/secondrealm/primitives-api/main/primitives/1.json
```

Retrieve the complete dataset with JavaScript:

```js
const response = await fetch(
  "https://raw.githubusercontent.com/secondrealm/primitives-api/main/primitives.json",
);
if (!response.ok) throw new Error(`Request failed: ${response.status}`);
const primitives = await response.json();
console.log(primitives.length);
```

Load the CSV dataset with Python:

```python
import csv
import io
from urllib.request import urlopen

url = "https://raw.githubusercontent.com/secondrealm/primitives-api/main/primitives.csv"
with urlopen(url) as response:
    rows = list(csv.DictReader(io.StringIO(response.read().decode("utf-8"))))

print(len(rows))
```

## Creative Applications

The dataset may support generative art, creative coding, computational aesthetics, emotion-driven design, data visualization, and artistic research.

## Repository Structure

```text
.
├── CHANGELOG.md
├── LICENSE
├── README.md
├── preview.png
├── primitives/
│   ├── 1.json
│   ├── 2.json
│   ├── ...
│   └── 100.json
├── primitives.csv
├── primitives.json
└── schema.json
```

## Provenance

The canonical Primitives records exist on Ethereum. This repository provides an accessible copy.

Contract: [`0xe7b532fac499447cfe87eb95607bc83b02505f11`](https://etherscan.io/address/0xe7b532fac499447cfe87eb95607bc83b02505f11).

## Version History

See the [CHANGELOG](CHANGELOG.md).

## License

Released under the [MIT License](LICENSE).

## Creator

[Second Realm](https://secondrealm.net).
