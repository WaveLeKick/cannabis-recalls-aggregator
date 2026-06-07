[Cannabis Recalls Aggregator](https://apify.com/fortuitous_pirate/cannabis-recalls-aggregator?fpr=data)

# Multi-State Cannabis Recalls Aggregator

## Overview

Scrapes cannabis product recalls from Washington, Oregon, and Maine regulatory agencies. Normalizes data across all states with additional support for CA and NY. Supports filters (States to Scrape).

## Features

- Search by keywords to find specific results
- Filter results by category or type
- Export data in JSON, CSV, or Excel formats
- Control output volume with configurable result limits
- Built-in proxy support for reliable data collection

## Use Cases

- **Monitor** - Monitor cannabis license applications and approvals across states
- **Build** - Build compliance databases for cannabis regulatory tracking
- **Research** - Research market entry opportunities in new cannabis markets
- **Track** - Track competitor licensing status and expansion plans

## Input Parameters

| Parameter | Type | Description | Default |
| --- | --- | --- | --- |
| `states` | array | Which states to collect recalls from. Options: CA, WA, OR, ME. Note: NY is su... | `["CA", "WA", "OR", "ME"]` |
| `maxItems` | integer | Maximum number of recall items to scrape per state | `100` |
| `proxyConfiguration` | object | Proxy configuration for bypassing rate limits | `{...}` |

## Output Example

Each result contains structured data like this:

```
{
  "licenseName": "Multi-State Cannabis Recalls Aggregator Sample Item",
  "licenseNumber": "LIC-2025-001",
  "licenseType": "Standard",
  "status": "Active",
  "address": "123 Main St",
  "city": "San Francisco",
  "state": "CA",
  "expirationDate": "2025-01-15",
  "url": "https://example.com/item/12345"
}
```

## Pricing

This actor uses pay-per-result pricing:

- **$0.001** per result
- **$1.00** per 1,000 results

No monthly fees. You only pay for what you scrape. [Apify Free plan](https://apify.com/pricing) includes $5/month in platform credits.

## How to Run

### Apify Console

1. Go to the [Multi-State Cannabis Recalls Aggregator](https://apify.com/fortuitous_pirate/cannabis-recalls-aggregator) actor page
2. Configure your input parameters
3. Click **Start** and wait for the results
4. Download data in JSON, CSV, or Excel format

### API

```
curl -X POST "https://api.apify.com/v2/acts/fortuitous_pirate~cannabis-recalls-aggregator/runs?token=YOUR_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"maxItems": 10}'
```

### Python SDK

```
from apify_client import ApifyClient

client = ApifyClient("YOUR_API_TOKEN")
run = client.actor("fortuitous_pirate/cannabis-recalls-aggregator").call(
    run_input={"maxItems": 10}
)

for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item)
```

## Integration

Connect Multi-State Cannabis Recalls Aggregator with your existing tools and workflows:

- **API access** - Programmatic access via [Apify API](https://docs.apify.com/api/v2)
- **Webhooks** - Get notified when scraping completes
- **Scheduling** - Set up recurring runs on any schedule
- **Zapier / Make** - Connect with 5,000+ apps via [Apify integrations](https://apify.com/integrations)
- **Python / Node.js SDKs** - Native client libraries for easy integration