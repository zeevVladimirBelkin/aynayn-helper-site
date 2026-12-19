# AynAyn helper site

This repository publishes static pages and optional downloads for the AynAyn browser extension. GitHub Pages serves the `docs/` directory. [AynAyn helper site](https://zeevvladimirbelkin.github.io/aynayn-helper-site/)

## Hosted mode

When **Allow other extensions in results (experimental)** is enabled, AynAyn opens the hosted results page and loads its own results interface inside it. This lets other browser extensions interact with supported provider pages according to their browser permissions. [Hosted results page](https://zeevvladimirbelkin.github.io/aynayn-helper-site/result.html)

Keep the body of `docs/result.html` empty. AynAyn checks that it received the expected host document before opening the results interface. The site landing page is `docs/index.html`.

## Data downloads

Files under `docs/data/` are published as separate resources that AynAyn can download when needed. Each dataset carries its own attribution and license. The [resource manifest](docs/data/resource-manifest.json) identifies versioned downloads, their formats, sizes, and SHA-256 checksums. Users can manage installed resources in the Downloads tab.

### Full Sanskrit sandhi index

The full index contains **609,219 unique spellings** with corpus-based sandhi analyses, replacing the reduced index previously bundled with AynAyn. Starting with version 5.8, the extension downloads the full index on demand and stores it locally. Ordinary lookups remain available without the index; sandhi and morphological segmentation require it. Its UTF-8 JSON contains `splits` and `models` for Vedic and classical Sanskrit. The gzip file is intended for installation on demand. [Download the full Sanskrit sandhi index](https://zeevvladimirbelkin.github.io/aynayn-helper-site/data/sanskrit-sandhi/sanskrit-sandhi-full.json.gz)

| Property | Value |
| --- | --- |
| Compressed size | 7,894,027 bytes |
| Uncompressed size | 58,514,582 bytes |
| SHA-256 of the gzip file | `92b77f7a6af35e0f311df3703e9d79b152ed3d8061d9df27f0b518e288ccbd78` |

The dataset is published under **CC BY-SA 4.0**. [Sources and attribution](docs/data/sanskrit-sandhi/NOTICE.md)

## Site license

The original helper-site files are licensed under the **Mozilla Public License 2.0**. [MPL 2.0 license text](LICENSE)
