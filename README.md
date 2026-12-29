<p align="center">
  <a href="https://scrapfly.io/scrapers/digikey"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/cover-orbweb-night.svg">
    <img src="./assets/cover-orbweb-day.svg" alt="DigiKey Scraper for Python. Component catalogs and search." width="100%">
  </picture></a>
</p>

# DigiKey Scraper for Python

Use `scrape_search` for a part number or keyword. For a catalog section, start with its URL and `scrape_category`.

[Extracted fields](#extracted-fields) · [Guide](https://scrapfly.io/blog/posts/how-to-scrape-digikey) · [Python SDK](https://github.com/scrapfly/python-scrapfly) · [Live tests](https://github.com/scrapfly/scrapfly-scrapers/blob/ci-status/status/digikey-scraper.md)

## Choose a function

With Python 3.12 or later, run `python preview.py` to list the inputs without an API key. See [digikey.py](digikey.py) for types and default values.

| Function | Required inputs | Optional inputs |
|---|---|---|
| `scrape_category` | `url` | `max_pages` |
| `scrape_products` | `urls` | None |
| `scrape_search` | `keywords` | None |

## Run a request

Install [Poetry](https://python-poetry.org/) and set `SCRAPFLY_KEY` in your shell using your [dashboard key](https://scrapfly.io/dashboard). Replace the uppercase values with your own inputs. The last argument is a JSON object.

```sh
poetry install --no-root
poetry run python run.py scrape_search '{"keywords": "KEYWORDS"}'
```

The command prints JSON to standard output. Add `> result.json` to save it. A single call can fetch multiple pages and use [API credits](https://scrapfly.io/pricing). Only request data you have permission to access.

If the command reports a missing argument, check the required inputs above. To test the launcher without sending requests, run `python -m unittest -v test_preview`.

## Extracted fields

Each JSON Schema lists common fields. A page may omit some of them.

### `scrape_search`

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "name": {"type": ["string", "null"]},
      "url": {"type": "string"},
      "manufacturer": {"type": ["string", "null"]},
      "manufacturer_part_number": {"type": ["string", "null"]},
      "price": {"type": "string"},
      "currency": {"type": ["string", "null"]},
      "stock_quantity": {"type": "integer"},
      "image": {"type": "string"}
    }
  }
}
```

<details>
<summary><code>scrape_category</code> · name, url, digikey_part_number, manufacturer_part_number</summary>

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "name": {"type": ["string", "null"]},
      "url": {"type": ["string", "null"]},
      "digikey_part_number": {"type": ["string", "null"]},
      "manufacturer_part_number": {"type": ["string", "null"]},
      "manufacturer": {"type": ["string", "null"]},
      "price": {"type": ["string", "null"]},
      "currency": {"type": ["string", "null"]},
      "stock_quantity": {"type": ["integer", "null"]},
      "availability": {"type": ["string", "null"]},
      "image": {"type": ["string", "null"]}
    }
  }
}
```

</details>

<details>
<summary><code>scrape_products</code> · name, url, digikey_part_number, manufacturer_part_number</summary>

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "name": {"type": "string"},
      "url": {"type": "string"},
      "digikey_part_number": {"type": "string"},
      "manufacturer_part_number": {"type": ["string", "null"]},
      "manufacturer": {"type": ["string", "null"]},
      "description": {"type": ["string", "null"]},
      "price": {"type": ["string", "null"]},
      "currency": {"type": ["string", "null"]},
      "availability": {"type": ["string", "null"]},
      "stock_quantity": {"type": ["integer", "null"]},
      "image": {"type": ["string", "null"]},
      "specifications": {"type": "object"}
    }
  }
}
```

</details>

## Source

The scraper lives in [the Python collection](https://github.com/scrapfly/scrapfly-scrapers/tree/main/digikey-scraper). This repository adds a single-function launcher and offline tests. [UPSTREAM](UPSTREAM) records the source revision.

[Report a parser issue](https://github.com/scrapfly/scrapfly-scrapers/issues/new) · [License](LICENSE)
