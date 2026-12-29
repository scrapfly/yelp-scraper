<p align="center">
  <a href="https://scrapfly.io/scrapers/yelp"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/cover-orbweb-night.svg">
    <img src="./assets/cover-orbweb-day.svg" alt="Yelp Scraper for Python. Business listings and reviews." width="100%">
  </picture></a>
</p>

# Yelp Scraper for Python

Use `scrape_search` to find businesses by keyword. For a shortlist, pass the page URLs to `scrape_pages` or one URL to `scrape_reviews`.

[Extracted fields](#extracted-fields) · [Guide](https://scrapfly.io/blog/posts/how-to-scrape-yelpcom) · [Python SDK](https://github.com/scrapfly/python-scrapfly) · [Live tests](https://github.com/scrapfly/scrapfly-scrapers/blob/ci-status/status/yelp-scraper.md)

## Choose a function

With Python 3.12 or later, run `python preview.py` to list the inputs without an API key. See [yelp.py](yelp.py) for types and default values.

| Function | Required inputs | Optional inputs |
|---|---|---|
| `scrape_pages` | `urls` | None |
| `scrape_reviews` | `url` | `max_reviews` |
| `scrape_search` | `keyword`, `location` | `max_pages` |

## Run a request

Install [Poetry](https://python-poetry.org/) and set `SCRAPFLY_KEY` in your shell using your [dashboard key](https://scrapfly.io/dashboard). Replace the uppercase values with your own inputs. The last argument is a JSON object.

```sh
poetry install --no-root
poetry run python run.py scrape_search '{"keyword": "KEYWORD", "location": "LOCATION", "max_pages": 1}'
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
      "bizId": {"type": "string"},
      "searchResultBusiness": {
        "type": "object",
        "properties": {
          "name": {"type": ["string", "null"]},
          "rating": {"type": ["number", "null"]},
          "reviewCount": {"type": ["integer", "null"]},
          "phone": {"type": ["string", "null"]},
          "businessAttributes": {
            "type": "object",
            "properties": {"licenses": {"type": ["array", "null"]}}
          },
          "alias": {"type": ["string", "null"]}
        }
      }
    }
  }
}
```

<details>
<summary><code>scrape_pages</code> · name, website, phone, address</summary>

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "name": {"type": "string"},
      "website": {"type": "string"},
      "phone": {"type": "string"},
      "address": {"type": "string"}
    }
  }
}
```

</details>

<details>
<summary><code>scrape_reviews</code> · encid, text, rating, author</summary>

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "encid": {"type": "string"},
      "text": {
        "type": "object",
        "properties": {"full": {"type": "string"}}
      },
      "rating": {"type": "integer"},
      "author": {
        "type": "object",
        "properties": {
          "encid": {"type": "string"},
          "displayName": {"type": "string"},
          "displayLocation": {"type": "string"},
          "reviewCount": {"type": "integer"},
          "friendCount": {"type": "integer"},
          "businessPhotoCount": {"type": "integer"}
        }
      },
      "business": {
        "type": "object",
        "properties": {
          "encid": {"type": "string"},
          "alias": {"type": "string"},
          "name": {"type": "string"}
        }
      },
      "createdAt": {"type": "string"},
      "businessPhotos": {
        "type": "array",
        "items": {
          "type": "object",
          "properties": {
            "encid": {"type": "string"},
            "photoUrl": {"type": "string"},
            "caption": {"type": ["string", "null"]}
          }
        }
      }
    }
  }
}
```

</details>

## Source

The scraper lives in [the Python collection](https://github.com/scrapfly/scrapfly-scrapers/tree/main/yelp-scraper). This repository adds a single-function launcher and offline tests. [UPSTREAM](UPSTREAM) records the source revision.

[Report a parser issue](https://github.com/scrapfly/scrapfly-scrapers/issues/new) · [License](LICENSE)
