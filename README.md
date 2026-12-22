# Pinterest Scraper

Find public Pinterest pins and collect their titles, descriptions, and images. These examples call the hosted [Apify Actor](https://apify.com/deepmine/pinterest-scraper) and return its default dataset as JSON.

<!-- price-sync: actor=deepmine/pinterest-scraper -->
> **All-in price, checked December 15, 2026:** [Pinterest Scraper](https://apify.com/deepmine/pinterest-scraper) costs $0.095 on Free and $0.065 on Business per 1,000 pins, duplicates are free, with no start fee.
>
> **Running 100k+ rows a month?** Email [enterprise@preternix.com](mailto:enterprise@preternix.com) for a free 1,000-row side-by-side test and a Business plan cost projection.

## Copy-paste quickstart

Each snippet runs [Pinterest Scraper](https://apify.com/deepmine/pinterest-scraper) by its permanent Actor ID, `agrohCsPkAZggeZSP`, which stays the same even if the Actor is renamed. `maxTotalChargeUsd` stops the run at $0.05, well above what this small test costs at the price above.

Copy your `APIFY_TOKEN` from the [Apify integrations settings](https://console.apify.com/settings/integrations) first.

**Python** (`pip install "apify-client>=2.5"`)

```python
import os
from decimal import Decimal

from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])
run = client.actor("agrohCsPkAZggeZSP").call(  # Pinterest Scraper
    run_input={
        "searchQueries": ["small balcony garden"],
        "maxItems": 10,
    },
    max_total_charge_usd=Decimal("0.05"),
)
if not isinstance(run, dict):  # apify-client 3 returns an object
    run = {"defaultDatasetId": run.default_dataset_id}
for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item)
```

**Node.js or TypeScript** (`npm install apify-client`, save as `quickstart.mjs` or `quickstart.ts`)

```typescript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });
const run = await client.actor('agrohCsPkAZggeZSP').call( // Pinterest Scraper
  {
    searchQueries: ['small balcony garden'],
    maxItems: 10,
  },
  { maxTotalChargeUsd: 0.05 },
);
const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items);
```

**cURL** (waits for the run, then prints the dataset as JSON)

```bash
curl -sS -X POST "https://api.apify.com/v2/acts/agrohCsPkAZggeZSP/run-sync-get-dataset-items?maxTotalChargeUsd=0.05" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"searchQueries":["small balcony garden"],"maxItems":10}'
```

Ready inputs in [examples/presets](examples/presets), each checked against the Actor's input schema on December 15, 2026:

- [`quickstart.json`](examples/presets/quickstart.json): the input above, 10 pins for one search.
- [`video-pins.json`](examples/presets/video-pins.json): 25 video pins for one search.
- [`pins-with-links.json`](examples/presets/pins-with-links.json): 25 pins with their pin links where Pinterest shows one.

The same ID is on the Actor's **API** tab in Apify Console. The name `deepmine/pinterest-scraper` works too (`deepmine~pinterest-scraper` in REST URLs).

## Quick start

Set `APIFY_TOKEN` in your shell from your [Apify integrations settings](https://console.apify.com/settings/integrations). Run one command from the repository root. Each starts a separate, billable run.

| Client | Command |
| --- | --- |
| [Python 3.10+](examples/python/run.py) | `python3 examples/python/run.py` |
| [Node.js 20+](examples/node/run.mjs) | `node examples/node/run.mjs` |
| [curl 7.55+ and Bash](examples/curl/run.sh) | `bash examples/curl/run.sh` |

Append `--dry-run` to preview the input without a token or network request. To use your own input, pass its JSON file path as an argument. For runs that take longer than five minutes, use the [asynchronous runs API](https://docs.apify.com/api/v2/act-runs-post) and fetch the finished run’s dataset.

<details>
<summary>Call the API directly</summary>

Run from the repository root with `APIFY_TOKEN` set. Each snippet uses the same example input.

**Python**

```python
import json
import os
from pathlib import Path
from urllib.request import Request, urlopen

request = Request("https://api.apify.com/v2/acts/deepmine~pinterest-scraper/run-sync-get-dataset-items",
                  data=Path("examples/input.json").read_bytes(),
                  headers={"Content-Type": "application/json"})
request.add_unredirected_header("Authorization", f"Bearer {os.environ['APIFY_TOKEN']}")
with urlopen(request, timeout=310) as response:
    print(json.load(response))
```

**JavaScript (Node.js)**

```javascript
import { readFile } from 'node:fs/promises';

const response = await fetch('https://api.apify.com/v2/acts/deepmine~pinterest-scraper/run-sync-get-dataset-items', {
  method: 'POST',
  headers: { Authorization: `Bearer ${process.env.APIFY_TOKEN}`, 'Content-Type': 'application/json' },
  body: await readFile('examples/input.json'),
  redirect: 'error',
});
if (!response.ok) throw new Error(`Apify returned HTTP ${response.status}`);
console.log(await response.json());
```

Save the JavaScript as an `.mjs` file and run it with Node.js.

**curl (Bash)**

```bash
curl --disable --silent --show-error --fail --max-time 310 \
  --header 'Content-Type: application/json' --header @- \
  --data-binary @examples/input.json \
  'https://api.apify.com/v2/acts/deepmine~pinterest-scraper/run-sync-get-dataset-items' <<< "Authorization: Bearer ${APIFY_TOKEN:?Set APIFY_TOKEN}"
```

</details>

## Example input

Find up to five pins for a gardening keyword without collecting comments. See the [input form](https://apify.com/deepmine/pinterest-scraper/input-schema) for more options.

```json
{
  "searchQueries": [
    "small balcony garden"
  ],
  "maxItems": 5,
  "includeComments": false
}
```

## Output fields

Selected fields from the hosted dataset definition. Availability varies by record and input settings.

| Field | Meaning |
| --- | --- |
| `id` | Pin ID |
| `title` | Pin title |
| `description` | Pin description |
| `url` | Pinterest pin URL |
| `imageUrl` | Pin image URL |
| `link` | Outbound link when available |
| `saves` | Observed save count when available |

## Pricing

USD per 1,000 events, checked on 2026-12-15 (UTC). Your Apify plan determines the tier. Check [current pricing](https://apify.com/deepmine/pinterest-scraper/pricing) before running at scale.

| Event | FREE | BRONZE | SILVER | GOLD | PLATINUM | DIAMOND | When charged |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| Pin | $0.095 | $0.085 | $0.075 | $0.065 | $0.065 | $0.065 | One Pinterest pin delivered to the dataset. Duplicates and pins a restarted run delivered before are not charged. |

## MCP

Merge the `mcpServers` entry from [this config](mcp/config.json) into your Claude Desktop or Cursor configuration. Replace `YOUR_APIFY_TOKEN` in your local copy. The [Apify MCP server](https://docs.apify.com/mcp) runs via `npx` and requires Node.js 22 or later.

```json
{
  "mcpServers": {
    "pinterest-scraper": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server@0.23.0",
        "--tools",
        "deepmine/pinterest-scraper",
        "--no-telemetry-enabled"
      ],
      "env": {
        "APIFY_TOKEN": "YOUR_APIFY_TOKEN"
      }
    }
  }
}
```

Example prompt: Find up to five pins for small balcony garden. Return pin titles, URLs, and image URLs.

## n8n

Import [workflow.json](n8n/workflow.json). In **Run Actor**, select a Header Auth credential with header name `Authorization` and value `Bearer YOUR_APIFY_TOKEN`, using your own token. Start the manual trigger to fetch the example dataset.

The companion examples use the [MIT License](LICENSE).
