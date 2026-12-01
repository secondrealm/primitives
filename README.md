# Primitives

[![Release](https://img.shields.io/github/v/release/secondrealm/primitives)](https://github.com/secondrealm/primitives/releases/latest)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)

**An open vocabulary for computational expression.**

![Visual overview of all 100 Primitives](preview.png)

[Explore Primitives](https://secondrealm.net/primitives) · [Download Dataset](https://github.com/secondrealm/primitives/releases/latest) · [Version History](CHANGELOG.md)

## About

Primitives (PRIM) is an immutable artistic framework and bespoke visual language created by Eric Rhodes (Second Realm).

Comprising 100 emotions across 18 color palettes, Primitives serves as the creative DNA of the artist's practice. The framework translates subjective human experiences into a structured visual system, connecting artworks through shared emotional, visual, and conceptual properties.

Released on Ethereum in January 2025, Primitives also explores how the fundamental elements of artistic creation can be documented, connected, and preserved onchain.

This repository makes the underlying dataset openly accessible to artists, designers, developers, and researchers for creative experimentation, computational expression, and artistic research.

## Dataset Overview

| Property | Details |
| --- | --- |
| Records | 100 |
| Aesthetic parameters | 7 |
| Data formats | JSON, CSV |
| Image format | Embedded SVG |
| Provenance | Ethereum |
| License | MIT |
| Initial dataset release | v1.0.0 |

## Dataset

The dataset is available in multiple formats to support different creative and technical workflows.

| File | Description |
| --- | --- |
| [`primitives/`](primitives/) | 100 individual JSON records |
| [`primitives.json`](primitives.json) | Complete JSON dataset |
| [`primitives.csv`](primitives.csv) | Flattened dataset for analysis |
| [`schema.json`](schema.json) | JSON Schema for data validation |
| [`preview.png`](preview.png) | Visual overview of the collection |

Versioned downloads are available through [GitHub Releases](https://github.com/secondrealm/primitives/releases).

## Sample Primitive

### Primitive #1 — Joy

> I feel a profound sense of happiness and delight, often arising from a sense of fulfillment, connection, or appreciation of life’s moments, big or small.

| Attribute | Value |
| --- | --- |
| Primitive ID | PRIM1 |
| Emotion | Joy |
| Palette | Creative Energy |
| Color | Yellow |
| HEX | #FFFF00 |
| RGB | 255,255,0 |
| Sentiment | Positive |
| Generation | 1 |
| Directionality | 9 |
| Complexity | 2 |
| Dynamism | 4 |
| Texture | 1 |
| Chaos | 1 |
| Harmony | 9 |
| Intensity | 7 |

[View JSON record](primitives/1.json)

## Data Model

Each Primitive is represented as a structured JSON record containing descriptive metadata, an embedded SVG image, and an array of attributes.

### Record Properties

| Field | Type | Description |
| --- | --- | --- |
| `name` | String | Primitive name |
| `description` | String | Natural-language description of the emotion |
| `image` | String | Embedded SVG image data URI |
| `external_url` | String | URL associated with the Primitive |
| `attributes` | Array of objects | Emotional, visual, and aesthetic metadata |

### Attributes

Each attribute object contains a required `trait_type` and `value`. An optional `display_type` property provides additional formatting information.

| Attribute | Value Type | Description |
| --- | --- | --- |
| `Palette` | String | Associated color palette |
| `Emotion` | String | Emotional state |
| `Color` | String | Associated color name |
| `RGB` | String | RGB color triplet |
| `HEX` | String | Hexadecimal color value |
| `Sentiment` | String | Emotional sentiment |
| `Generation` | Integer | Primitive generation |
| `Directionality` | Integer | Directionality parameter |
| `Complexity` | Integer | Complexity parameter |
| `Dynamism` | Integer | Dynamism parameter |
| `Texture` | Integer | Texture parameter |
| `Chaos` | Integer | Chaos parameter |
| `Harmony` | Integer | Harmony parameter |
| `Intensity` | Integer | Intensity parameter |
| `Primitive ID` | String | Unique Primitive identifier |

### Aesthetic Parameters

The seven aesthetic parameters provide a numerical vocabulary for interpreting and expressing the visual qualities associated with each Primitive.

These parameters can serve as inputs for creative systems, generative processes, and experimental visual compositions.

Primitives is an artist-created interpretive dataset. Its associations between emotion, color, and aesthetic characteristics are intended for creative exploration rather than clinical or psychological measurement.

## Usage

The dataset is publicly accessible without authentication or an API key.

### Retrieve an Individual Primitive

Using cURL:

```sh
curl -fsSL https://raw.githubusercontent.com/secondrealm/primitives/main/primitives/1.json
```

### Retrieve the Complete Dataset

Using JavaScript:

```js
const response = await fetch(
  "https://raw.githubusercontent.com/secondrealm/primitives/main/primitives.json"
);

if (!response.ok) {
  throw new Error(`Request failed: ${response.status}`);
}

const primitives = await response.json();

console.log(primitives.length);
```

### Load the CSV Dataset

Using Python:

```python
import csv
import io
from urllib.request import urlopen

url = "https://raw.githubusercontent.com/secondrealm/primitives/main/primitives.csv"

with urlopen(url) as response:
    rows = list(
        csv.DictReader(
            io.StringIO(response.read().decode("utf-8"))
        )
    )

print(len(rows))
```

## Creative Applications

Primitives is an open creative resource that may be used for:

- Generative art
- Creative coding
- Computational aesthetics
- Emotion-driven design
- Interactive experiences
- Experimental AI applications
- Data visualization
- Artistic research

The dataset is not tied to a particular programming language, framework, platform, or creative methodology.

Artists, developers, designers, and researchers are encouraged to interpret, combine, and reimagine the Primitives through their own practices.

## Repository Structure

```text
primitives/
├── primitives/
│   ├── 1.json
│   ├── 2.json
│   ├── ...
│   └── 100.json
├── primitives.json
├── primitives.csv
├── schema.json
├── preview.png
├── CHANGELOG.md
├── README.md
├── LICENSE
└── .gitignore
```

## Provenance

The canonical Primitives records exist on Ethereum. This repository provides an accessible, machine-readable copy of those records for creative exploration, research, and development.

**Network:** Ethereum

**Contract address:**

`0xe7b532fac499447cfe87eb95607bc83b02505f11`

[View contract on Etherscan](https://etherscan.io/address/0xe7b532fac499447cfe87eb95607bc83b02505f11)

## Version History

The dataset is maintained through versioned GitHub releases.

- [Latest release](https://github.com/secondrealm/primitives/releases/latest)
- [All releases](https://github.com/secondrealm/primitives/releases)
- [Changelog](CHANGELOG.md)

## Citation

If you use Primitives in a creative project, publication, or research study, please consider citing the dataset.

Eric Rhodes (Second Realm). (2026). *Primitives: An open vocabulary for computational expression* (Version 1.0.0) [Dataset]. GitHub. https://github.com/secondrealm/primitives/releases/tag/v1.0.0

## License

Released under the [MIT License](LICENSE).

## Creator

Primitives was created by [Eric Rhodes (Second Realm)](https://secondrealm.net), an artist, researcher, and designer exploring network art, emerging technology, and digital culture.

[Website](https://secondrealm.net) · [Primitives](https://secondrealm.net/primitives) · [GitHub](https://github.com/secondrealm)
