---
layout: bidder
title: CAS.AI
description: Prebid CAS.AI Bidder Adapter
biddercode: casai
gvl_id: 1544
tcfeu_supported: true
usp_supported: true
coppa_supported: true
schain_supported: true
dchain_supported: false
media_types: banner, video, native
multiformat_supported: will-bid-on-any
deals_supported: false
floors_supported: true
fpd_supported: false
ortb_blocking_supported: partial
pbjs: false
pbs: true
pbs_app_supported: true
prebid_member: false
sidebarType: 1
---

### Prebid Server Note

The CAS.AI adapter requires setup and approval before beginning. Please contact us at <adex-maintainers@cas.ai> to get your supply ID and its region.

### Bid Params

{: .table .table-bordered .table-striped }
| Name       | Scope    | Description | Example | Type |
|------------|----------|-------------|---------|------|
| `supplyid` | required | Supply ID provided by CAS.AI. Letters and digits only, 30 characters maximum. | `'yourSupplyId'` | `string` |
| `region`   | optional | CAS.AI data center that serves the supply ID: `us`, `eu` or `sgp`. Provided by CAS.AI with the supply ID. Default: `us`. | `'eu'` | `string` |

Each supply ID works in one region only. If your supply ID is for `eu` or `sgp`, you must set `region`: without it, the adapter sends the request to `us`. If the region does not match the supply ID, CAS.AI returns no bids and no error message. To send traffic to more than one region, ask CAS.AI for a supply ID for each region.

### Example

```json
{
  "imp": [
    {
      "id": "imp-1",
      "banner": {
        "format": [
          { "w": 300, "h": 250 },
          { "w": 320, "h": 50 }
        ]
      },
      "ext": {
        "prebid": {
          "bidder": {
            "casai": {
              "supplyid": "yourSupplyId",
              "region": "us"
            }
          }
        }
      }
    }
  ]
}
```

### Request Requirements

CAS.AI does not bid on a request without these fields:

- `device.ua`
- `device.ip` or `device.ipv6`
- `site.domain` or `site.page` for web, `app.bundle` for apps

### Media Types

The adapter supports banner, video and native on web and in apps. Audio is not supported.

For a multi-format impression, the adapter sends one request for each media type. CAS.AI can bid on each of them.

### Test Bids

To get test bids, contact us at <adex-maintainers@cas.ai>. We will send you a test supply ID and its region. Set `test` to `1` in the OpenRTB request and use the test supply ID. Do not use your own supply ID for tests.

```json
{
  "test": 1,
  "imp": [
    {
      "id": "imp-1",
      "banner": {
        "format": [
          { "w": 300, "h": 250 }
        ]
      },
      "ext": {
        "prebid": {
          "bidder": {
            "casai": {
              "supplyid": "yourTestSupplyId",
              "region": "us"
            }
          }
        }
      }
    }
  ]
}
```

The test supply ID returns no bids for a request without `"test": 1`. Before you go live, replace the test supply ID with your own and remove `test`.

CAS.AI returns a fixed test bid for each impression and media type. There is no auction and no spend.

| Media Type | Test creative |
|------------|---------------|
| Banner     | HTML block with the text "CAS.AI test ad" |
| Video      | VAST 3.0 with a 15-second MP4 file |
| Native     | Native 1.2 response with the title, image and data assets of your request |

The price is 1.00 USD, or your bid floor if it is higher. A native request with a required video asset gets no test bid.

### Price Floors and Currency

CAS.AI bids in USD. The adapter converts `imp.bidfloor` to USD when the floor is in a different currency. If there is no conversion rate for the currency, the adapter skips the impression.

### Blocking

CAS.AI supports `bcat`, `badv` and `battr`. It does not support `bapp`.

### Privacy

CAS.AI reads the TCF-EU consent string, the US Privacy string and the COPPA flag. It passes the GPP string to the demand partners that accept it.

### User Sync

The adapter supports `redirect` user sync through the Prebid Server `/cookie_sync` endpoint.
