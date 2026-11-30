# brewlog-data

A small, hand-curated coffee dataset that powers **BREWLOG**, a personal coffee discovery and journal app built with Flutter Web.

24 coffee drinks (14 hot, 10 iced), each with a description, an ingredient list and an optional photo. Served as a single static JSON file, so any app can read it straight from GitHub with no server, no API key and no setup.

## Why this exists

BREWLOG originally loaded its coffee list from a public sample API. That API is a loose sample: it mixes in juice, lemonade and tea, some photos are dead links, and the server goes down from time to time. This repository replaces it with a dataset that is small, consistent and under my control.

## The data

**File:** [`coffee.json`](./coffee.json)

```json
{
  "metaData": { "name": "BREWLOG coffee dataset", "version": 1 },
  "hot":  [ { "id": 1, "title": "Espresso", "description": "...", "ingredients": ["Espresso"], "image": "https://..." } ],
  "iced": [ { "id": 1, "title": "Iced Latte", "description": "...", "ingredients": ["Espresso", "Cold milk", "Ice"], "image": "" } ]
}
```

| Field | Type | Notes |
|---|---|---|
| `id` | number | Unique inside its list (`hot` or `iced`). |
| `title` | string | Drink name. |
| `description` | string | One or two sentences about taste and how it is made. |
| `ingredients` | string[] | Always contains a coffee component. |
| `image` | string | An `https` image URL, or `""` when there is no photo yet. |

### What is inside

- **Hot (14):** Espresso, Doppio, Ristretto, Americano, Long Black, Macchiato, Cortado, Flat White, Cappuccino, Latte, Mocha, Affogato, Irish Coffee, Kopi Tubruk
- **Iced (10):** Iced Americano, Iced Latte, Iced Mocha, Iced Caramel Macchiato, Cold Brew, Nitro Cold Brew, Espresso Tonic, Greek Frappe, Es Kopi Susu Gula Aren, Vietnamese Iced Coffee

## Use it

Direct link:

```
https://raw.githubusercontent.com/raihanaldo-lio/brewlog-data/main/coffee.json
```

`raw.githubusercontent.com` sends `access-control-allow-origin: *`, so browsers can fetch it from a web app.

```js
const res = await fetch("https://raw.githubusercontent.com/raihanaldo-lio/brewlog-data/main/coffee.json");
const { hot, iced } = await res.json();
```

In BREWLOG, set the address in `lib/core/constants.dart` (`mirrorUrl`), or pass it at run time:

```bash
flutter run -d chrome --web-port=5000 --dart-define=COFFEE_MIRROR_URL=https://raw.githubusercontent.com/raihanaldo-lio/brewlog-data/main/coffee.json
```

## Add or change photos

1. Put the photo in an `images/` folder in this repository.
2. Point the drink's `image` field to its raw link, for example `https://raw.githubusercontent.com/raihanaldo-lio/brewlog-data/main/images/latte.jpg`.
3. Commit. GitHub caches raw files for about five minutes.

Leave `image` empty and the app shows its own cup illustration instead.

## Credits and notes

- Descriptions and ingredient lists were written for this project.
- Nine photo links (Espresso, Americano, Macchiato, Cappuccino, Latte, Mocha, Iced Latte, Iced Mocha, Nitro Cold Brew) were taken from the open [SampleAPIs](https://github.com/jermbo/SampleAPIs) coffee dataset. The photos belong to their respective owners and were not re-hosted here. Replace them with your own photos for any serious use.
- This is demo data for a portfolio project, not nutritional or professional barista guidance.
