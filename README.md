[Dataforseo Onpage](https://apify.com/alizarin_refrigerator-owner/dataforseo-onpage?fpr=data)

# DataForSEO On-Page Auditor

Technical SEO audits using DataForSEO On-Page API. Crawl websites, analyze page content, find duplicate content, check links, and run waterfall analysis.

**BYOK (Bring Your Own Key)** -- you provide your own API credentials.

---

## Before You Start

This actor requires your own API credentials to fetch real data.

**Where to get your key:** Your DataForSEO API login (email)

You can test with **Demo Mode** first (free, no key needed) to see the output format before committing.

---

## Quick Start

### Test with Demo Mode (free, no API key needed)

```
{
  "demoMode": true,
  "url": "https://example.com",
  "domain": [
    "example.com"
  ]
}
```

### Run with real data

```
{
  "demoMode": false,
  "task": "page_audit",
  "url": "https://example.com",
  "domain": [
    "competitor1.com",
    "competitor2.com"
  ],
  "maxPages": 100,
  "enableJavaScript": true,
  "dataForSeoLogin": "YOUR_API_KEY_HERE",
  "dataForSeoPassword": "YOUR_API_KEY_HERE"
}
```

---

## Input Parameters

| Parameter | Type | Default | Required | Description |
| --- | --- | --- | --- | --- |
| `task` | string | `"page_audit"` | No | The task to perform |
| `url` | string | - | No | URL to audit (for single page analysis) |
| `domain` | string | - | No | Domain to audit (for site-wide analysis) |
| `taskId` | string | - | No | Task ID for retrieving results from a previous audit |
| `maxPages` | integer | `100` | No | Maximum number of pages to crawl |
| `enableJavaScript` | boolean | `true` | No | Render JavaScript before analysis |
| `dataForSeoLogin` | string | - | Yes* | Your DataForSEO API login (email) |
| `dataForSeoPassword` | string | - | Yes* | Your DataForSEO API password |
| `webhookUrl` | string | - | No | URL to receive results when the run completes |
| `demoMode` | boolean | `true` | No | Run in demo mode with sample data (no API calls) |

*Required when Demo Mode is off.

---

## Pricing

This actor uses **pay-per-event** billing:

| Event | Description | Price |
| --- | --- | --- |
| On-Page Audit | Each on-page SEO audit processed | $0.05 |

**Demo mode is free** -- no charges for sample data.

---

## Troubleshooting

### "API key is required"

You have Demo Mode turned **off** but didn't provide an API key. Either:

- Turn Demo Mode **on** to test with sample data
- Add your API key in the input

### "API error 403" or "Unauthorized"

Your API key is invalid, expired, or doesn't have access to this specific API endpoint. Double-check your key and account permissions.

### "API error 429" or "Rate limit"

Too many requests. Wait a minute and try again, or reduce the number of items per run.

### No results or empty dataset

Check the run log for error messages. Common causes:

- Invalid input format (check the examples above)
- API key without proper permissions
- The target data doesn't exist or is too small to track

### How do I test without an API key?

Enable **Demo Mode** in the input. This returns realistic sample data so you can verify the output format works for your workflow.

---

**Built by John Rippy | [Actor Arsenal](https://actorarsenal.com)**