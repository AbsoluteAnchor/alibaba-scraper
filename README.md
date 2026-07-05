[Alibaba Scraper](https://apify.com/fatihtahta/alibaba-scraper?fpr=data)

# All In One Alibaba Scraper

**Slug:** fatihtahta/alibaba-scraper

## Overview

All In One Alibaba Scraper collects structured Alibaba product and supplier search data, including titles, prices, minimum order quantities, supplier details, certifications, media, performance indicators, and enriched product-page information when enabled. It supports both product discovery and supplier discovery workflows, so teams can work from one consistent dataset instead of stitching together multiple sources. [Alibaba](https://www.alibaba.com) is one of the largest global B2B marketplaces, which makes its catalog and supplier data valuable for sourcing, market intelligence, enrichment, and competitive analysis. The actor automates repetitive collection work, returns records in a consistent shape, and reduces the manual effort required to keep sourcing datasets current. That makes it easier to move from search to analysis, reporting, and downstream automation.

## Why Use This Actor

- **Market researchers and analysts:** Track product availability, price bands, supplier distribution, certifications, and performance signals across categories and geographies.
- **Product and content teams:** Study listings, positioning, product attributes, and merchandising patterns to inform catalog strategy, landing pages, and supplier-facing content.
- **Developers and data engineers:** Feed clean JSON records into ETL jobs, dashboards, internal tools, and APIs without building and maintaining custom collection logic.
- **Lead generation and enrichment teams:** Identify suppliers, company profiles, contact surfaces, and credibility indicators for shortlist creation and enrichment workflows.
- **Monitoring and competitive intelligence teams:** Watch changes in supplier quality signals, assortment, pricing, and listing coverage over time for specific queries or niches.

## Input Parameters

Provide any combination of URLs, queries, and filters…

| Parameter | Type | Description | Default |
| --- | --- | --- | --- |
| `queries` | `string[]` | One or more product search keywords or phrases. Use this to collect product search results from terms such as `air purifier` or `wireless earbuds`. | – |
| `enrich_data` | `boolean` | When enabled, the actor also collects additional product-page details such as richer product, seller, review, and description data. Leave off for faster search-results-only runs. | `false` |
| `country` | `string[]` | Limit product search results to suppliers in selected countries. Allowed values: `AR`, `AU`, `AT`, `BD`, `BE`, `BR`, `KH`, `CA`, `CL`, `CN`, `CO`, `CZ`, `DK`, `EG`, `FI`, `FR`, `DE`, `GR`, `HK`, `HU`, `IN`, `ID`, `IT`, `JP`, `KR`, `MY`, `MX`, `MA`, `NP`, `NL`, `NZ`, `PK`, `PE`, `PH`, `PL`, `PT`, `RO`, `SA`, `SG`, `ZA`, `ES`, `LK`, `SE`, `CH`, `TW`, `TH`, `TN`, `TR`, `AE`, `GB`, `US`, `VN`. | – |
| `moqt` | `integer` | Minimum order quantity required for product results. Use this to exclude listings with very small minimum orders. | – |
| `min_price` | `number` | Minimum listing price to include in product results. | – |
| `max_price` | `number` | Maximum listing price to include in product results. | – |
| `productAuthTag` | `string[]` | Filter products by certification. Allowed values: `BIS`, `CB`, `CCC`, `CE`, `CPC`, `CQC`, `CSA`, `EAC`, `EMC`, `ENERGY-STAR`, `ETL`, `FCC`, `FSC`, `GS`, `IC`, `KC`, `PSE`, `RCM`, `ROHS`, `SAA`, `TELEC`, `TUV MARK`, `TUV SUD MARK`, `UKCA`, `UL`, `VDE`. | – |
| `categoryId` | `integer` | Restrict a product search to one Alibaba category ID when you want tighter category-specific results. | – |
| `productTag` | `string` | Optional Alibaba product tag identifier to narrow product results further. | – |
| `reviewScore` | `string` | Minimum supplier review score for product search results. Allowed values: `4~` (4 stars and above), `4.5~` (4.5 stars and above), `5~` (5 stars and above). | – |
| `assessmentCompany` | `boolean` | Only include assessed or audited suppliers in product search results. | – |
| `ta` | `boolean` | Only include Trade Assurance suppliers in product search results. | – |
| `verifiedPro` | `boolean` | Only include verified suppliers in product search results. | – |
| `supplier_queries` | `string[]` | One or more supplier-focused keywords or phrases. Use this to collect supplier search results directly. | – |
| `supplier_manufacturersOnly` | `boolean` | Limit supplier results to manufacturers only. | – |
| `supplier_country` | `string[]` | Limit supplier search results to selected countries. Allowed values: `AR`, `AU`, `AT`, `BD`, `BE`, `BR`, `KH`, `CA`, `CL`, `CN`, `CO`, `CZ`, `DK`, `EG`, `FI`, `FR`, `DE`, `GR`, `HK`, `HU`, `IN`, `ID`, `IT`, `JP`, `KR`, `MY`, `MX`, `MA`, `NP`, `NL`, `NZ`, `PK`, `PE`, `PH`, `PL`, `PT`, `RO`, `SA`, `SG`, `ZA`, `ES`, `LK`, `SE`, `CH`, `TW`, `TH`, `TN`, `TR`, `AE`, `GB`, `US`, `VN`. | – |
| `supplier_rating` | `string` | Minimum supplier rating for supplier search results. Allowed values: `4~`, `4.5~`, `5~`. | – |
| `supplier_years_on_alibaba` | `string` | Minimum years active on Alibaba for supplier results. Allowed values: `~5` (5+ years), `~10` (10+ years), `~15` (15+ years). | – |
| `supplier_moqt` | `integer` | Minimum order quantity required for supplier search results. | – |
| `supplier_reorderRate` | `string` | Minimum reorder rate threshold for supplier results. Allowed values: `0.15~` (15%+), `0.3~` (30%+), `0.5~` (50%+). | – |
| `supplier_responseTime` | `string` | Maximum response-time threshold for supplier results. Allowed values: `~240` (4h), `~120` (2h), `~60` (1h). | – |
| `supplier_onTimeDelivery` | `string` | Minimum on-time delivery threshold for supplier results. Allowed values: `0.9~` (90%+), `0.95~` (95%+), `1~` (100%). | – |
| `supplier_tradeAssurance` | `boolean` | Only include suppliers that offer Trade Assurance in supplier search results. | – |
| `supplier_verifiedSupplier` | `boolean` | Only include verified suppliers in supplier search results. | – |
| `supplier_verifiedProSupplier` | `boolean` | Only include Verified Pro suppliers in supplier search results. | – |
| `shipping_to` | `string` | Destination country context used for localized pricing, currency, and product availability. Allowed values: `AD`, `AE`, `AF`, `AG`, `AL`, `AM`, `AO`, `AR`, `AT`, `AU`, `AZ`, `BA`, `BB`, `BD`, `BE`, `BF`, `BG`, `BH`, `BI`, `BJ`, `BN`, `BO`, `BR`, `BS`, `BT`, `BW`, `BY`, `BZ`, `CA`, `CD`, `CF`, `CG`, `CH`, `CI`, `CL`, `CM`, `CN`, `CO`, `CR`, `CU`, `CV`, `CY`, `CZ`, `DE`, `DJ`, `DK`, `DM`, `DO`, `DZ`, `EC`, `EE`, `EG`, `ER`, `ES`, `ET`, `FI`, `FJ`, `FR`, `GA`, `GB`, `GD`, `GE`, `GH`, `GM`, `GN`, `GQ`, `GR`, `GT`, `GW`, `GY`, `HK`, `HN`, `HR`, `HT`, `HU`, `ID`, `IE`, `IL`, `IN`, `IQ`, `IR`, `IS`, `IT`, `JM`, `JO`, `JP`, `KE`, `KG`, `KH`, `KM`, `KN`, `KR`, `KW`, `KZ`, `LA`, `LB`, `LC`, `LI`, `LK`, `LR`, `LS`, `LT`, `LU`, `LV`, `LY`, `MA`, `MC`, `MD`, `ME`, `MG`, `MK`, `ML`, `MM`, `MN`, `MO`, `MR`, `MT`, `MU`, `MV`, `MW`, `MX`, `MY`, `MZ`, `NA`, `NE`, `NG`, `NI`, `NL`, `NO`, `NP`, `NZ`, `OM`, `PA`, `PE`, `PG`, `PH`, `PK`, `PL`, `PR`, `PS`, `PT`, `PY`, `QA`, `RO`, `RS`, `RU`, `RW`, `SA`, `SB`, `SC`, `SD`, `SE`, `SG`, `SI`, `SK`, `SL`, `SM`, `SN`, `SO`, `SR`, `SS`, `ST`, `SV`, `SY`, `SZ`, `TD`, `TG`, `TH`, `TJ`, `TL`, `TM`, `TN`, `TO`, `TR`, `TT`, `TW`, `TZ`, `UA`, `UG`, `US`, `UY`, `UZ`, `VA`, `VC`, `VE`, `VN`, `VU`, `WS`, `XK`, `YE`, `ZA`, `ZM`, `ZW`. | `US` |
| `limit` | `integer` | Maximum number of records to save per query seed. Leave empty to collect all available results for each seed. | – |

## Example Inputs

### Scenario: Product search discovery

```
{
  "queries": ["air purifier", "humidifier"],
  "shipping_to": "US",
  "country": ["CN", "VN"],
  "reviewScore": "4.5~",
  "ta": true,
  "enrich_data": false,
  "limit": 200
}
```

### Scenario: Supplier discovery and qualification

```
{
  "supplier_queries": ["stainless steel water bottle manufacturer"],
  "supplier_country": ["CN", "IN"],
  "supplier_rating": "4.5~",
  "supplier_years_on_alibaba": "~10",
  "supplier_tradeAssurance": true,
  "supplier_manufacturersOnly": true,
  "shipping_to": "US",
  "limit": 150
}
```

### Scenario: Targeted certified product sourcing

```
{
  "queries": ["portable power station"],
  "productAuthTag": ["CE", "ROHS", "FCC"],
  "min_price": 100,
  "max_price": 600,
  "moqt": 10,
  "categoryId": 141911,
  "shipping_to": "DE",
  "limit": 100
}
```

## Output

### 6.1 Output destination

The actor writes results to an Apify dataset as JSON records. And the dataset is designed for direct consumption by analytics tools, ETL pipelines, and downstream APIs without post-processing.

### 6.2 Record envelope (all items)

For downstream handling, normalize every record to this stable envelope:

- **type** *(string, required)*: Record kind. Use `product` for product results and `supplier` for supplier results.
- **id** *(number, required)*: Alibaba entity identifier. In raw dataset records, this is exposed through `metadata.id` and may be serialized as a numeric string.
- **url** *(string, required)*: Canonical entity URL. In raw dataset records, this is exposed through `metadata.url`.

Recommended idempotency key: `type + ":" + id`

Use this key to deduplicate repeated discoveries and perform idempotent upserts across recurring runs.

### 6.3 Examples

### Example: product (`type = "product"`)

```
{
  "title": "SOTO Y9 Household Air Purifier With UV Sterilizer LED Display High-Efficiency HEPA & Carbon Filters Smart Home Air Purifier",
  "imageUrl": "https://s.alicdn.com/@sc04/kf/H98cfbfceef3a4841a2f6600e9251dc4dm.jpg_300x300.jpg",
  "seedId": "e081a79514d7",
  "seedKind": "product",
  "pricing": {
    "price": "$480",
    "priceNumeric": 480,
    "currency": "$",
    "moq": "Min. order: 1 piece"
  },
  "product": {
    "productId": "1601389339655",
    "productUrl": "https://www.alibaba.com/product-detail/SOTO-Y9-Household-Air-Purifier-With_1601389339655.html?priceId=da1ed0dca5704cee9979265cf56e112d",
    "title": "SOTO Y9 Household Air Purifier With UV Sterilizer LED Display High-Efficiency HEPA & Carbon Filters Smart Home Air Purifier",
    "price": "$480",
    "moq": "Min. order: 1 piece",
    "isNewAd": false,
    "halfTrust": false,
    "tradeProduct": true,
    "isP4p": false
  },
  "product_supplier": {
    "companyName": "SOTO Air Purification Technology (Langfang) Co., Ltd.",
    "companyId": "268548017",
    "goldSupplierIcon": "https://sc01.alicdn.com/kf/H62868c75e7eb4fbba8f8eb600d749c2aR.png",
    "goldSupplierYears": "3 yrs",
    "reviewScore": "5.0",
    "reviewCount": "1",
    "chatToken": "RWRIaHZYd0dEaGQxU2FpNitNWmRqVUR1eWNoakxXcHdvS2d6TzdWY3B4VGJqL0U2cFY5eHU4a1oxUTBaOWFFRDMxQmZ6UmxoUmhrdXNMOGNpY2paTmFOVTFxNkt4QTVVTDVHM3RZYzVVNVBQZzdZNTBld2NvbjQwZFZ1UitmZnZjZGNrUlIwS2N1S20vRVAxRDl2UmlBPT0mdmVyc2lvbj0xLjAuMA==",
    "tmlid": "8pctgRBMALMPdwR1n+Nd3TfSw9tgrwHa6wdkfYSa+s4=",
    "supplierService": "5.0",
    "shippingScore": "5.0",
    "productScore": "5.0",
    "displayStarLevel": "0",
    "supplierHomePage": "https://cn1551366828mvvx.en.alibaba.com/",
    "supplierProfilePage": "https://cn1551366828mvvx.en.alibaba.com/company_profile.html",
    "supplierCountryCode": "CN"
  },
  "product_media": {
    "multiImage": [
      "https://s.alicdn.com/@sc04/kf/H98cfbfceef3a4841a2f6600e9251dc4dm.jpg_300x300.jpg",
      "https://s.alicdn.com/@sc04/kf/Hbe6b362c62cd43bfae78115994c95bd0T.jpg_300x300.jpg",
      "https://s.alicdn.com/@sc04/kf/Hadcd1ad2838e4a73a03bc68b3bf1f92eE.jpg_300x300.jpg",
      "https://s.alicdn.com/@sc04/kf/H88553528008c4a0aba52f1365ca7b4c3a.jpg_300x300.jpg",
      "https://s.alicdn.com/@sc04/kf/Hbbe8df138eec4b0dae5651a34a5d2fb0N.jpg_300x300.jpg",
      "https://s.alicdn.com/@sc04/kf/Hf190f15b8a634d30bc15b70769c0874am.jpg_300x300.jpg"
    ]
  },
  "product_selling_points": {
    "pcLoopSellingPoints": [
      {
        "loopType": "free_shipping",
        "prefixIcons": [
          {
            "url": "https://gw.alicdn.com/imgextra/i1/O1CN01AKovar1kB0OVaoU0M_!!6000000004644-2-tps-34-33.png"
          }
        ],
        "text": "$20 off shipping"
      },
      {
        "loopType": "delivery_by_date",
        "prefixIcons": [
          {
            "url": "https://gw.alicdn.com/imgextra/i2/O1CN01pZsS7S1RAZFleCw0N_!!6000000002071-2-tps-33-34.png"
          }
        ],
        "text": "Delivery by May 05"
      },
      {
        "loopType": "easy_return",
        "prefixIcons": [
          {
            "url": "https://gw.alicdn.com/imgextra/i4/O1CN01QUhXLX1lDaB0DYt9b_!!6000000004785-2-tps-34-34.png"
          }
        ],
        "text": "Easy Return"
      }
    ],
    "loopSellingPoints": [
      {
        "prefixIcons": [
          {
            "name": "CE",
            "url": "https://s.alicdn.com/@sc04/kf/Hdbbb6a106e8d4515be692063768d8fd4J.png_100x100.png"
          }
        ]
      }
    ],
    "marketingInfo": [
      {
        "loopType": "free_shipping",
        "prefixIcons": [
          {
            "url": "https://gw.alicdn.com/imgextra/i1/O1CN01AKovar1kB0OVaoU0M_!!6000000004644-2-tps-34-33.png"
          }
        ],
        "text": "$20 off shipping"
      },
      {
        "loopType": "delivery_by_date",
        "prefixIcons": [
          {
            "url": "https://gw.alicdn.com/imgextra/i2/O1CN01pZsS7S1RAZFleCw0N_!!6000000002071-2-tps-33-34.png"
          }
        ],
        "text": "Delivery by May 05"
      },
      {
        "loopType": "easy_return",
        "prefixIcons": [
          {
            "url": "https://gw.alicdn.com/imgextra/i4/O1CN01QUhXLX1lDaB0DYt9b_!!6000000004785-2-tps-34-34.png"
          }
        ],
        "text": "Easy Return"
      }
    ],
    "pvSellpointData": {
      "values": [
        {
          "text": "11% reorder rate"
        },
        {
          "text": "≤3h response time"
        }
      ],
      "title": "More capabilities"
    }
  },
  "product_badges": {
    "badges": []
  },
  "product_certifications": {
    "certifications": [
      {
        "prefixIcons": [
          {
            "name": "CE",
            "url": "https://s.alicdn.com/@sc04/kf/Hdbbb6a106e8d4515be692063768d8fd4J.png_100x100.png"
          }
        ]
      }
    ]
  },
  "product_ad": {
    "isShowAd": false
  },
  "product_tracking": {
    "traceCommonArgs": {
      "productId": "1601389339655",
      "requestGlobalId": "2101c49d17744378695732125e0d3f_icbu.search.ai_proSearch_prodList",
      "docType": "product_card",
      "docId": "b64559d868ea4d87a3df4e6c166d2076",
      "reRankType": "queryctry2i_US",
      "recallKeyWord": "air+purifier",
      "pid": "601_0000_1102",
      "showAd": "false",
      "enKeyword": "air+purifier",
      "oriKeyWord": "air+purifier",
      "companyId": 268548017,
      "product_type": "b",
      "rlt_rank": "21",
      "langident": "en",
      "traceInfoStr": "nbH9tMQ1V2XMpLTWqmzFbk/XfogkDscVLHYMDRw3DBturcpnBQkCepFrAotLL4AsKE23joEzLZZPI1VVuOXf5A0x5pJxXRIrhaUbIdCoH+UeiAW8FKb4XdzGMyA2f4Uu"
    },
    "eurl": "https://us-click.alibaba.com/ci_bb?ot=local&a=1589268663&e=Bi458LGj6EEn4WAlkp0aqyeOEsAid34JoDgudzupgtcCJOqO.d11wH2sol43yyHXruX3e86CDu1i8zDzg4PIPXlLx9O7v7fUSEiXIOaJUOGLSR8xZMveZnKAkw4W.7xpg0lX2HLWGGc2ndMwxko7Rhdkg015GizFWsGd9GgEgL0O2d-e3Wnzzq23M4SMaQTMEaECDHBB6Io9z5Tvq9F2KiODuBsKcMoZh50-sQ9TTwO93xehAko70D20BT055tN6VYh0i6-1X32BoP0cpkWAaQdGtcvsWJd4TZNnBgGxzsPC2lRiLgevJrxxeJ4E.qCnB9UHxfRsjFE9tAU9OebTeoy6qtJNAKqD3nPfsx6yjE58.s2RE.rNmWH3ix754Bh0773n92jDbe08uC8zBrAkdaCv2VYOOH76YLeLHaNpG5CyAhVT.GmEJlhJ42VGFuhjQI.hpVFDwnLNipXGEBANKZmbyjQUzvClJRA1.3JGIahA-KXQMhi2skALYHD7IFunw2PKGDF.HFGRkEQysI0DTSUQNf9yRiGonrqrIk9kitM2Br760gjctirF2pbx.QJSmtNqTeq-5fIl89p4w9OdPqCjtBI3KwVW7321k71LRruKGOMZRjIaIS7.vGHNFPO42cfQa3dzE.B8g5vsHz7ar1FHW7N1bqfyBMXWYDZ84Clu9Ma2zxbY0LJK9jOKjrNCMklqblDF.z5tsI5gpNZHGmuVecAaArgM2dWGjnqE.1X6p7rMQHMiEb3fF6ECSjvQPbQFPTnm03ocUyAZOVRgSW6Ya9ZNoIjAp1yVKOXfrbVGPgqujf3EdJKvMmO0P95nPbQFPTnm03onojwZXbhHH0Q5VHBHWjKXwjqkp176Czu9KVqXkDb2jMsxgeTIchgU38Ru4Con24ElEDX.ckYhqPMThlexhe3i7LcthVRRSElE2QoxUfrgEr3fF6ECSjvQPbQFPTnm03qLXO2bfREu7MFmfDiQuAIDrh0zSRXX1qOa02pN6r7l8iXz2njD050-3GiyGKCoc2upjPp1UZWbMRAE-TpRXx6WKZmz2kkPEmUaDOYBPrlJNl1MSydyk9Afbg2259T8uKxV.SD2itp7G68jH8qDO3lIk-J-EMfNjk2u21pTnM-uP8FSE-m5l3pPfVoGQej0uUBx73vTXgL-Ds6xJRdSAnI8Dtnfnt1p885YCEYPys5vjJWFvx5JL9XZtz6h1.Fcji5u9Ma2zxbY0DEidDgfnVrDeGK6WSu-j1iDCKqrcy6.JrJAIcywuPxnJRA1.3JGIagYXH88wJuudX3nKzc5DkB2tz6h1.Fcji5u9Ma2zxbY0KfObG5so-Y28l7JQaunO4qn5Tyoy.xcfKok8jR1e2JYPbQFPTnm03pViHSLr7VffYGg.RymRYBpLPz-xjhJDa9u9Ma2zxbY0ELNM9rCvrK4axpVtsKK8TWsxCV.QQN4LmvqL0jQz0XWbvTGts8W2NB1elnvp0MHUrZSDC-RHKDPOb1OL92x2qaxo8f9lkM5CHSGWHk-fobTDtnfnt1p885i5x-1eE.fKNtIxISU0YAItz6h1.Fcji5u9Ma2zxbY0L-NYfzxWHIJqagnmZMerfBo86W21HQ2GoKrgfLHBEARVhDxZKwJ2tUl89p4w9OdPmdcs64AEXbrP7M4au49m8ecdDm.u4p2bcQFpcX8apEnG27-2u9jm9pgt4sdo2kbkDbvw2J05hqNysDOBXDfhH9y03ElsAEv4U2TZwYBsc7DUHSydH7NwJbFSbPHbMPwm7WR4u-bOU37Fos-aB2HQW9CylUYdm2VrZGQRDKwjQNNJRA1.3JGIahz1CJ2bQHmt9Y4yyhSftB7jHzLCYZ6IccH.55k6tlIBYn0lZfgvNSJvd8XoQJKO9A9tAU9OebTevNPiWvlH2SWqtBqYFMVVFc3NKlpXDQIxCXz2njD050-4kp0aegUtlew6VBKEWx0kCC-jOyTOX7SeiHeIjBcBRjcumnI4ZgbVf-DR7PbyGZfXNxi8B9nma2vazxdlW1V1L64YK-mbH2jU8Ujpo1Vrj89tAU9OebTeqLEwCW6BH5-ZcMjtVovM7ZjdD0pmj3khJrTak3qvuXyJfPaeMPTnT76528D3sv.6dAbeBMZ9W3fcJ1gD7HV8vXbN-c4pOD77nS9w-g.QxKGPbQFPTnm03onojwZXbhHH5O2r-30HK0atgbmU7MleFFI1G3sxzQU4Jaj3qznvcp7osy0POto99i9BrhMRc7auCereYNfz4ioE3hgkq8sNfwHCag6p2wAXV-Eg9tgR47naQosUxMsi9uQk22bBJR4VgO-9q6x852VjVGTL1guckCyXURJwaDiYRCFh9Z6Cn9a8b0kBrzJ-yI-eLUvL1enR-AJSdUuphZDnyjSTCFhwvOJuxZH8v33RjGqn5HsIBNSgcYDCSDGhHmbWzBsV4DL.WkAsNy-UoD-50IrcxCNR0gS5.-ayxPtfovBxT0UU2VCJWlf2zmnMhaH5pVkNJfyfTezDMya2jOaagBBlnXUWBVb19zNa6iPCQdRfR6o23POoZmmEKqF-vDKVXqXaQgjvzoQTu-SBFE05GatB8WTDMB9yKdcp56AGsj.f5Id2b27FdTW-3XZvEr8VXwmUuf2zDal4lfxRsM2h4jdVMmZ0qQTMbMMa3md8uG6qjxSD-OpabClj58tgA-KqqqBNiHQw8XoIB68I1X9ZuTSAsMQ9slMp9dK5GVFILmdH-3Qjmc3TY7Ib5my9h6SDAGiHd4vlDD96t5X.fnSyCg-Ci.40gmjGOFIghcDNXp-69Poo-iDNCjTuVgkRqlYcD6G7EMOjDD96t5X.fnSZ7nZ.7wAoTIdgyDjk-yJmSOJH5HATxiA5aEH6bEwBQ6LVaGpLlE0XZecG0s8swmrHcKf3bVXq6TBS2ClcdmR9y9sWV2x0ua8e3B8to1JEHSayMBscx15UMO13HCNvTA50j1VvwsE.rAbB7afnd494Y-DK3SwhG5aohSw14P1SSJ71WbTa5ET2D90IUenq5R0gqyzcHFwgRYTpjGcd6Pj7XITbmFlHJ4NwEGsCU9RVIhOQpUrAwZZUj7bfHc-xBtM3aKrP6SxCFk-23x3PsQbTLJDIT9nEE6bUJaw27lH0iHyIjzOT9Ib08Wo8.vtOE7YM.milmVqRAwKHYPVq.mfZ2S0tMDBLphfRle8dH89EF9y3uxj0ynqmHKch-cqbcRw3wUmOpvjliGApopp9kwADWfayoxG804UFYkw0S2zoNOdG1RlhTqJ8Bs6EX60hL5bCrmC-CpEg-oGDkubjSNjy3fpPIvwUoo7rHI34t4df4L3fFWqOsWtjbfdGWMAM72o.KfUReRXPKYnVl-JWkeyNZVetxR146PqImXSFPuHoTXoAseUQ.GJLyd4Vcgs5..zJWK3t.i6V09X3mLfUJeYwhPoRuIoderZEg6iSwKCB53ldwnYFFkl89rPqikir9Z2BQXS7wBNr2EeCIQnqX2Tro5tGTBodp18FmEwbPlhrf8_&ap=19&rp=19"
  },
  "product_raw_offer": {
    "productId": "1601389339655",
    "productUrl": "https://www.alibaba.com/product-detail/SOTO-Y9-Household-Air-Purifier-With_1601389339655.html?priceId=da1ed0dca5704cee9979265cf56e112d",
    "multiImage": [
      "https://s.alicdn.com/@sc04/kf/H98cfbfceef3a4841a2f6600e9251dc4dm.jpg_300x300.jpg",
      "https://s.alicdn.com/@sc04/kf/Hbe6b362c62cd43bfae78115994c95bd0T.jpg_300x300.jpg",
      "https://s.alicdn.com/@sc04/kf/Hadcd1ad2838e4a73a03bc68b3bf1f92eE.jpg_300x300.jpg",
      "https://s.alicdn.com/@sc04/kf/H88553528008c4a0aba52f1365ca7b4c3a.jpg_300x300.jpg",
      "https://s.alicdn.com/@sc04/kf/Hbbe8df138eec4b0dae5651a34a5d2fb0N.jpg_300x300.jpg",
      "https://s.alicdn.com/@sc04/kf/Hf190f15b8a634d30bc15b70769c0874am.jpg_300x300.jpg"
    ],
    "pcLoopSellingPoints": [
      {
        "loopType": "free_shipping",
        "prefixIcons": [
          {
            "url": "https://gw.alicdn.com/imgextra/i1/O1CN01AKovar1kB0OVaoU0M_!!6000000004644-2-tps-34-33.png"
          }
        ],
        "text": "$20 off shipping"
      },
      {
        "loopType": "delivery_by_date",
        "prefixIcons": [
          {
            "url": "https://gw.alicdn.com/imgextra/i2/O1CN01pZsS7S1RAZFleCw0N_!!6000000002071-2-tps-33-34.png"
          }
        ],
        "text": "Delivery by May 05"
      },
      {
        "loopType": "easy_return",
        "prefixIcons": [
          {
            "url": "https://gw.alicdn.com/imgextra/i4/O1CN01QUhXLX1lDaB0DYt9b_!!6000000004785-2-tps-34-34.png"
          }
        ],
        "text": "Easy Return"
      }
    ],
    "badges": [],
    "certifications": [
      {
        "prefixIcons": [
          {
            "name": "CE",
            "url": "https://s.alicdn.com/@sc04/kf/Hdbbb6a106e8d4515be692063768d8fd4J.png_100x100.png"
          }
        ]
      }
    ],
    "title": "SOTO Y9 Household Air Purifier With UV Sterilizer LED Display High-Efficiency HEPA & Carbon Filters Smart Home Air Purifier",
    "price": "$480",
    "moq": "Min. order: 1 piece",
    "companyName": "SOTO Air Purification Technology (Langfang) Co., Ltd.",
    "companyId": "268548017",
    "supplierHomeHref": "https://cn1551366828mvvx.en.alibaba.com/",
    "supplierHref": "https://cn1551366828mvvx.en.alibaba.com/company_profile.html",
    "goldSupplierIcon": "https://sc01.alicdn.com/kf/H62868c75e7eb4fbba8f8eb600d749c2aR.png",
    "countryCode": "CN",
    "goldSupplierYears": "3 yrs",
    "reviewScore": "5.0",
    "reviewCount": "1",
    "chatToken": "RWRIaHZYd0dEaGQxU2FpNitNWmRqVUR1eWNoakxXcHdvS2d6TzdWY3B4VGJqL0U2cFY5eHU4a1oxUTBaOWFFRDMxQmZ6UmxoUmhrdXNMOGNpY2paTmFOVTFxNkt4QTVVTDVHM3RZYzVVNVBQZzdZNTBld2NvbjQwZFZ1UitmZnZjZGNrUlIwS2N1S20vRVAxRDl2UmlBPT0mdmVyc2lvbj0xLjAuMA==",
    "tmlid": "8pctgRBMALMPdwR1n+Nd3TfSw9tgrwHa6wdkfYSa+s4=",
    "traceCommonArgs": {
      "productId": "1601389339655",
      "requestGlobalId": "2101c49d17744378695732125e0d3f_icbu.search.ai_proSearch_prodList",
      "docType": "product_card",
      "docId": "b64559d868ea4d87a3df4e6c166d2076",
      "reRankType": "queryctry2i_US",
      "recallKeyWord": "air+purifier",
      "pid": "601_0000_1102",
      "showAd": "false",
      "enKeyword": "air+purifier",
      "oriKeyWord": "air+purifier",
      "companyId": 268548017,
      "product_type": "b",
      "rlt_rank": "21",
      "langident": "en",
      "traceInfoStr": "nbH9tMQ1V2XMpLTWqmzFbk/XfogkDscVLHYMDRw3DBturcpnBQkCepFrAotLL4AsKE23joEzLZZPI1VVuOXf5A0x5pJxXRIrhaUbIdCoH+UeiAW8FKb4XdzGMyA2f4Uu"
    },
    "loopSellingPoints": [
      {
        "prefixIcons": [
          {
            "name": "CE",
            "url": "https://s.alicdn.com/@sc04/kf/Hdbbb6a106e8d4515be692063768d8fd4J.png_100x100.png"
          }
        ]
      }
    ],
    "isNewAd": false,
    "supplierService": "5.0",
    "shippingScore": "5.0",
    "productScore": "5.0",
    "displayStarLevel": "0",
    "halfTrust": false,
    "tradeProduct": true,
    "eurl": "https://us-click.alibaba.com/ci_bb?ot=local&a=1589268663&e=Bi458LGj6EEn4WAlkp0aqyeOEsAid34JoDgudzupgtcCJOqO.d11wH2sol43yyHXruX3e86CDu1i8zDzg4PIPXlLx9O7v7fUSEiXIOaJUOGLSR8xZMveZnKAkw4W.7xpg0lX2HLWGGc2ndMwxko7Rhdkg015GizFWsGd9GgEgL0O2d-e3Wnzzq23M4SMaQTMEaECDHBB6Io9z5Tvq9F2KiODuBsKcMoZh50-sQ9TTwO93xehAko70D20BT055tN6VYh0i6-1X32BoP0cpkWAaQdGtcvsWJd4TZNnBgGxzsPC2lRiLgevJrxxeJ4E.qCnB9UHxfRsjFE9tAU9OebTeoy6qtJNAKqD3nPfsx6yjE58.s2RE.rNmWH3ix754Bh0773n92jDbe08uC8zBrAkdaCv2VYOOH76YLeLHaNpG5CyAhVT.GmEJlhJ42VGFuhjQI.hpVFDwnLNipXGEBANKZmbyjQUzvClJRA1.3JGIahA-KXQMhi2skALYHD7IFunw2PKGDF.HFGRkEQysI0DTSUQNf9yRiGonrqrIk9kitM2Br760gjctirF2pbx.QJSmtNqTeq-5fIl89p4w9OdPqCjtBI3KwVW7321k71LRruKGOMZRjIaIS7.vGHNFPO42cfQa3dzE.B8g5vsHz7ar1FHW7N1bqfyBMXWYDZ84Clu9Ma2zxbY0LJK9jOKjrNCMklqblDF.z5tsI5gpNZHGmuVecAaArgM2dWGjnqE.1X6p7rMQHMiEb3fF6ECSjvQPbQFPTnm03ocUyAZOVRgSW6Ya9ZNoIjAp1yVKOXfrbVGPgqujf3EdJKvMmO0P95nPbQFPTnm03onojwZXbhHH0Q5VHBHWjKXwjqkp176Czu9KVqXkDb2jMsxgeTIchgU38Ru4Con24ElEDX.ckYhqPMThlexhe3i7LcthVRRSElE2QoxUfrgEr3fF6ECSjvQPbQFPTnm03qLXO2bfREu7MFmfDiQuAIDrh0zSRXX1qOa02pN6r7l8iXz2njD050-3GiyGKCoc2upjPp1UZWbMRAE-TpRXx6WKZmz2kkPEmUaDOYBPrlJNl1MSydyk9Afbg2259T8uKxV.SD2itp7G68jH8qDO3lIk-J-EMfNjk2u21pTnM-uP8FSE-m5l3pPfVoGQej0uUBx73vTXgL-Ds6xJRdSAnI8Dtnfnt1p885YCEYPys5vjJWFvx5JL9XZtz6h1.Fcji5u9Ma2zxbY0DEidDgfnVrDeGK6WSu-j1iDCKqrcy6.JrJAIcywuPxnJRA1.3JGIagYXH88wJuudX3nKzc5DkB2tz6h1.Fcji5u9Ma2zxbY0KfObG5so-Y28l7JQaunO4qn5Tyoy.xcfKok8jR1e2JYPbQFPTnm03pViHSLr7VffYGg.RymRYBpLPz-xjhJDa9u9Ma2zxbY0ELNM9rCvrK4axpVtsKK8TWsxCV.QQN4LmvqL0jQz0XWbvTGts8W2NB1elnvp0MHUrZSDC-RHKDPOb1OL92x2qaxo8f9lkM5CHSGWHk-fobTDtnfnt1p885i5x-1eE.fKNtIxISU0YAItz6h1.Fcji5u9Ma2zxbY0L-NYfzxWHIJqagnmZMerfBo86W21HQ2GoKrgfLHBEARVhDxZKwJ2tUl89p4w9OdPmdcs64AEXbrP7M4au49m8ecdDm.u4p2bcQFpcX8apEnG27-2u9jm9pgt4sdo2kbkDbvw2J05hqNysDOBXDfhH9y03ElsAEv4U2TZwYBsc7DUHSydH7NwJbFSbPHbMPwm7WR4u-bOU37Fos-aB2HQW9CylUYdm2VrZGQRDKwjQNNJRA1.3JGIahz1CJ2bQHmt9Y4yyhSftB7jHzLCYZ6IccH.55k6tlIBYn0lZfgvNSJvd8XoQJKO9A9tAU9OebTevNPiWvlH2SWqtBqYFMVVFc3NKlpXDQIxCXz2njD050-4kp0aegUtlew6VBKEWx0kCC-jOyTOX7SeiHeIjBcBRjcumnI4ZgbVf-DR7PbyGZfXNxi8B9nma2vazxdlW1V1L64YK-mbH2jU8Ujpo1Vrj89tAU9OebTeqLEwCW6BH5-ZcMjtVovM7ZjdD0pmj3khJrTak3qvuXyJfPaeMPTnT76528D3sv.6dAbeBMZ9W3fcJ1gD7HV8vXbN-c4pOD77nS9w-g.QxKGPbQFPTnm03onojwZXbhHH5O2r-30HK0atgbmU7MleFFI1G3sxzQU4Jaj3qznvcp7osy0POto99i9BrhMRc7auCereYNfz4ioE3hgkq8sNfwHCag6p2wAXV-Eg9tgR47naQosUxMsi9uQk22bBJR4VgO-9q6x852VjVGTL1guckCyXURJwaDiYRCFh9Z6Cn9a8b0kBrzJ-yI-eLUvL1enR-AJSdUuphZDnyjSTCFhwvOJuxZH8v33RjGqn5HsIBNSgcYDCSDGhHmbWzBsV4DL.WkAsNy-UoD-50IrcxCNR0gS5.-ayxPtfovBxT0UU2VCJWlf2zmnMhaH5pVkNJfyfTezDMya2jOaagBBlnXUWBVb19zNa6iPCQdRfR6o23POoZmmEKqF-vDKVXqXaQgjvzoQTu-SBFE05GatB8WTDMB9yKdcp56AGsj.f5Id2b27FdTW-3XZvEr8VXwmUuf2zDal4lfxRsM2h4jdVMmZ0qQTMbMMa3md8uG6qjxSD-OpabClj58tgA-KqqqBNiHQw8XoIB68I1X9ZuTSAsMQ9slMp9dK5GVFILmdH-3Qjmc3TY7Ib5my9h6SDAGiHd4vlDD96t5X.fnSyCg-Ci.40gmjGOFIghcDNXp-69Poo-iDNCjTuVgkRqlYcD6G7EMOjDD96t5X.fnSZ7nZ.7wAoTIdgyDjk-yJmSOJH5HATxiA5aEH6bEwBQ6LVaGpLlE0XZecG0s8swmrHcKf3bVXq6TBS2ClcdmR9y9sWV2x0ua8e3B8to1JEHSayMBscx15UMO13HCNvTA50j1VvwsE.rAbB7afnd494Y-DK3SwhG5aohSw14P1SSJ71WbTa5ET2D90IUenq5R0gqyzcHFwgRYTpjGcd6Pj7XITbmFlHJ4NwEGsCU9RVIhOQpUrAwZZUj7bfHc-xBtM3aKrP6SxCFk-23x3PsQbTLJDIT9nEE6bUJaw27lH0iHyIjzOT9Ib08Wo8.vtOE7YM.milmVqRAwKHYPVq.mfZ2S0tMDBLphfRle8dH89EF9y3uxj0ynqmHKch-cqbcRw3wUmOpvjliGApopp9kwADWfayoxG804UFYkw0S2zoNOdG1RlhTqJ8Bs6EX60hL5bCrmC-CpEg-oGDkubjSNjy3fpPIvwUoo7rHI34t4df4L3fFWqOsWtjbfdGWMAM72o.KfUReRXPKYnVl-JWkeyNZVetxR146PqImXSFPuHoTXoAseUQ.GJLyd4Vcgs5..zJWK3t.i6V09X3mLfUJeYwhPoRuIoderZEg6iSwKCB53ldwnYFFkl89rPqikir9Z2BQXS7wBNr2EeCIQnqX2Tro5tGTBodp18FmEwbPlhrf8_&ap=19&rp=19",
    "isP4p": false,
    "isShowAd": false,
    "marketingInfo": [
      {
        "loopType": "free_shipping",
        "prefixIcons": [
          {
            "url": "https://gw.alicdn.com/imgextra/i1/O1CN01AKovar1kB0OVaoU0M_!!6000000004644-2-tps-34-33.png"
          }
        ],
        "text": "$20 off shipping"
      },
      {
        "loopType": "delivery_by_date",
        "prefixIcons": [
          {
            "url": "https://gw.alicdn.com/imgextra/i2/O1CN01pZsS7S1RAZFleCw0N_!!6000000002071-2-tps-33-34.png"
          }
        ],
        "text": "Delivery by May 05"
      },
      {
        "loopType": "easy_return",
        "prefixIcons": [
          {
            "url": "https://gw.alicdn.com/imgextra/i4/O1CN01QUhXLX1lDaB0DYt9b_!!6000000004785-2-tps-34-34.png"
          }
        ],
        "text": "Easy Return"
      }
    ],
    "pvSellpointData": {
      "values": [
        {
          "text": "11% reorder rate"
        },
        {
          "text": "≤3h response time"
        }
      ],
      "title": "More capabilities"
    }
  },
  "enriched_product": {
    "applicationProperty": "Home Office Hotel Bedroom",
    "boxMoq": 1,
    "canSeeNotCanBuy": false,
    "contentIndicators": [
      {
        "showIndex": true,
        "groupType": "photos",
        "name": "Photos"
      },
      {
        "showIndex": false,
        "groupType": "video",
        "name": "Video"
      },
      {
        "showIndex": false,
        "groupType": "attributes",
        "name": "Attributes"
      }
    ],
    "customPrice": {
      "batchNum": 1,
      "currencyRule": {
        "currencyPattern": "${0}",
        "decimalPoint": ".",
        "maximumFractionDigits": 2,
        "rate": 1,
        "roundingMode": 0,
        "thousandsSeparator": ","
      },
      "formatLadderPrice": "$360-480",
      "priceHarmonizationSwitch": true,
      "productLadderPrices": [
        {
          "dollarPrice": 480,
          "formatPrice": "$480",
          "localMax": "99",
          "localMin": "1",
          "max": 99,
          "min": 1,
          "price": 480
        },
        {
          "dollarPrice": 390,
          "formatPrice": "$390",
          "localMax": "499",
          "localMin": "100",
          "max": 499,
          "min": 100,
          "price": 390
        },
        {
          "dollarPrice": 360,
          "formatPrice": "$360",
          "localMax": "-1",
          "localMin": "500",
          "max": -1,
          "min": 500,
          "price": 360
        }
      ],
      "saleType": "normal",
      "unit": "piece",
      "unitEven": "pieces"
    },
    "customsMoq": 1,
    "deliverPlace": "CN",
    "fastCustoms": [
      {
        "customContentList": [
          {
            "customizeItemId": "5740",
            "moq": 300,
            "moqUnit": "piece",
            "oldCustomization": false,
            "title": "Hot Stamping",
            "uniqueId": 17172320
          }
        ],
        "customPropId": 379198062,
        "customType": "Logo/graphic design",
        "customTypeEn": "Logo/graphic design",
        "heatmaps": [
          {
            "backgroundImage": {
              "id": "Hc7ca7c41e5ed4d77881ec879072c2d92y.jpg",
              "imageUrl": "https://sc04.alicdn.com/kf/Hc7ca7c41e5ed4d77881ec879072c2d92y.jpg"
            },
            "customizableAreas": [
              {
                "shape": "ellipse",
                "rx": 35,
                "ry": 35,
                "x": 349,
                "y": 380
              }
            ],
            "extend": {
              "isImageValid": true
            },
            "height": 800,
            "previewImage": {
              "id": "Hd2ab76c9d1de4ede96314e665e76908dJ.jpg",
              "imageUrl": "https://sc04.alicdn.com/kf/Hd2ab76c9d1de4ede96314e665e76908dJ.jpg",
              "name": "Front"
            },
            "width": 800
          }
        ],
        "moq": 300
      }
    ],
    "firstLevelCateId": 6,
    "hasSPU": false,
    "isSpecificGoods": true,
    "logisticsBySku": false,
    "logisticsFtId": 2058100003,
    "logisticsFtType": "aliLogistics",
    "mediaExtendInfo": {
      "videoExtraInfo": {
        "disableAutoPlay": true
      }
    },
    "mediaItems": [
      {
        "bizType": "Product",
        "group": "photos",
        "imageUrl": {
          "big": "https://sc04.alicdn.com/kf/H98cfbfceef3a4841a2f6600e9251dc4dm.jpg",
          "normal": "https://sc04.alicdn.com/kf/H98cfbfceef3a4841a2f6600e9251dc4dm.jpg_120x120.jpg",
          "small": "https://sc04.alicdn.com/kf/H98cfbfceef3a4841a2f6600e9251dc4dm.jpg_350x350.jpg",
          "thumb": "https://sc04.alicdn.com/kf/H98cfbfceef3a4841a2f6600e9251dc4dm.jpg_50x50.jpg"
        },
        "type": "image"
      },
      {
        "bizType": "Product",
        "group": "photos",
        "imageUrl": {
          "big": "https://sc04.alicdn.com/kf/Hbe6b362c62cd43bfae78115994c95bd0T.jpg",
          "normal": "https://sc04.alicdn.com/kf/Hbe6b362c62cd43bfae78115994c95bd0T.jpg_120x120.jpg",
          "small": "https://sc04.alicdn.com/kf/Hbe6b362c62cd43bfae78115994c95bd0T.jpg_350x350.jpg",
          "thumb": "https://sc04.alicdn.com/kf/Hbe6b362c62cd43bfae78115994c95bd0T.jpg_50x50.jpg"
        },
        "type": "image"
      },
      {
        "bizType": "Product",
        "group": "photos",
        "imageUrl": {
          "big": "https://sc04.alicdn.com/kf/Hadcd1ad2838e4a73a03bc68b3bf1f92eE.jpg",
          "normal": "https://sc04.alicdn.com/kf/Hadcd1ad2838e4a73a03bc68b3bf1f92eE.jpg_120x120.jpg",
          "small": "https://sc04.alicdn.com/kf/Hadcd1ad2838e4a73a03bc68b3bf1f92eE.jpg_350x350.jpg",
          "thumb": "https://sc04.alicdn.com/kf/Hadcd1ad2838e4a73a03bc68b3bf1f92eE.jpg_50x50.jpg"
        },
        "type": "image"
      },
      {
        "bizType": "Product",
        "group": "photos",
        "imageUrl": {
          "big": "https://sc04.alicdn.com/kf/H88553528008c4a0aba52f1365ca7b4c3a.jpg",
          "normal": "https://sc04.alicdn.com/kf/H88553528008c4a0aba52f1365ca7b4c3a.jpg_120x120.jpg",
          "small": "https://sc04.alicdn.com/kf/H88553528008c4a0aba52f1365ca7b4c3a.jpg_350x350.jpg",
          "thumb": "https://sc04.alicdn.com/kf/H88553528008c4a0aba52f1365ca7b4c3a.jpg_50x50.jpg"
        },
        "type": "image"
      },
      {
        "bizType": "Product",
        "group": "photos",
        "imageUrl": {
          "big": "https://sc04.alicdn.com/kf/Hbbe8df138eec4b0dae5651a34a5d2fb0N.jpg",
          "normal": "https://sc04.alicdn.com/kf/Hbbe8df138eec4b0dae5651a34a5d2fb0N.jpg_120x120.jpg",
          "small": "https://sc04.alicdn.com/kf/Hbbe8df138eec4b0dae5651a34a5d2fb0N.jpg_350x350.jpg",
          "thumb": "https://sc04.alicdn.com/kf/Hbbe8df138eec4b0dae5651a34a5d2fb0N.jpg_50x50.jpg"
        },
        "type": "image"
      },
      {
        "bizType": "Product",
        "group": "photos",
        "imageUrl": {
          "big": "https://sc04.alicdn.com/kf/Hf190f15b8a634d30bc15b70769c0874am.jpg",
          "normal": "https://sc04.alicdn.com/kf/Hf190f15b8a634d30bc15b70769c0874am.jpg_120x120.jpg",
          "small": "https://sc04.alicdn.com/kf/Hf190f15b8a634d30bc15b70769c0874am.jpg_350x350.jpg",
          "thumb": "https://sc04.alicdn.com/kf/Hf190f15b8a634d30bc15b70769c0874am.jpg_50x50.jpg"
        },
        "type": "image"
      },
      {
        "bizType": "Product",
        "duration": 45,
        "fileSizeFormatStr": "3.11 MB",
        "group": "video",
        "height": 720,
        "type": "video",
        "videoCoverUrl": "https://sc04.alicdn.com/kf/H98cfbfceef3a4841a2f6600e9251dc4dm.jpg_120x120.jpg",
        "videoId": 6000305222157,
        "videoUrl": {
          "sd": {
            "bitrate": 990090,
            "cacheKey": "1abb473c82982a85fd718a07498dd4f5",
            "definition": "sd",
            "height": 540,
            "length": "5896706",
            "videoUrl": "https://gv.videocdn.alibaba.com/icbu_vod_video/video_target/gv98-17abc950-a1d01ea5-97e3d417-0201/trans/aidc/17bji7-h264-sd.mp4?bizCode=icbu_vod_video",
            "width": 960
          },
          "ld": {
            "bitrate": 555766,
            "cacheKey": "3c500df5fe421a2d629e4b42ba2e35ee",
            "definition": "ld",
            "height": 360,
            "length": "3447119",
            "videoUrl": "https://gv.videocdn.alibaba.com/icbu_vod_video/video_target/gv98-17abc950-a1d01ea5-97e3d417-0201/trans/aidc/nzl0xh-h264-ld.mp4?bizCode=icbu_vod_video",
            "width": 640
          },
          "sd_265": {
            "bitrate": 579094,
            "cacheKey": "e2ff1e823e7945a232e0fa5a9d9daba3",
            "definition": "sd_265",
            "height": 540,
            "length": "3578710",
            "videoUrl": "https://gv.videocdn.alibaba.com/icbu_vod_video/video_target/gv98-17abc950-a1d01ea5-97e3d417-0201/trans/aidc/wut3gz-h265-sd.mp4?bizCode=icbu_vod_video",
            "width": 960
          },
          "hd_265": {
            "bitrate": 873839,
            "cacheKey": "37ec601f3a7cc16496f47d744da5e867",
            "definition": "hd_265",
            "height": 720,
            "length": "5241075",
            "videoUrl": "https://gv.videocdn.alibaba.com/icbu_vod_video/video_target/gv98-17abc950-a1d01ea5-97e3d417-0201/trans/aidc/epvsc0-h265-hd.mp4?bizCode=icbu_vod_video",
            "width": 1280
          },
          "hd": {
            "bitrate": 1367536,
            "cacheKey": "9fe1d6b20b96b82dddc1028cdce9b9fe",
            "definition": "hd",
            "height": 720,
            "length": "8025503",
            "videoUrl": "https://gv.videocdn.alibaba.com/icbu_vod_video/video_target/gv98-17abc950-a1d01ea5-97e3d417-0201/trans/aidc/csikso-h264-hd.mp4?bizCode=icbu_vod_video",
            "width": 1280
          }
        },
        "width": 1280
      },
      {
        "attributeData": {
          "attributeCoverUrl": "https://sc01.alicdn.com/kf/Hcf709c539e4a4b658f806a0cdeb7fac9V.png",
          "attributeTitle": "Attributes",
          "keyAttributes": [
            {
              "attributeName": "application",
              "attributeValue": "Hotel, Office, Commercial, Household, Hospital"
            },
            {
              "attributeName": "type",
              "attributeValue": "Activated Carbon Air Filter"
            },
            {
              "attributeName": "pm cadr",
              "attributeValue": "Other"
            },
            {
              "attributeName": "gaseous pollutant cadr",
              "attributeValue": "780m³/h"
            },
            {
              "attributeName": "Noise",
              "attributeValue": "≤ 70 dB"
            },
            {
              "attributeName": "installation",
              "attributeValue": "Portable"
            }
          ],
          "otherAttributes": [
            {
              "attributeName": "air quality display",
              "attributeValue": "Yes"
            },
            {
              "attributeName": "place of origin",
              "attributeValue": "Hebei, China"
            },
            {
              "attributeName": "app-controlled",
              "attributeValue": "Yes"
            },
            {
              "attributeName": "Control Type",
              "attributeValue": "Touch Control"
            },
            {
              "attributeName": "Material",
              "attributeValue": "Plastic"
            },
            {
              "attributeName": "recommended room size（square feet）",
              "attributeValue": "> 400 sq ft"
            },
            {
              "attributeName": "Brand",
              "attributeValue": "SOTO"
            },
            {
              "attributeName": "after-sales service provided",
              "attributeValue": "Overseas Call Centers"
            },
            {
              "attributeName": "capacity (cfm)",
              "attributeValue": "Other"
            },
            {
              "attributeName": "dimensions (l x w x h (inches)",
              "attributeValue": "14.17*14.17*39.37"
            },
            {
              "attributeName": "Feature",
              "attributeValue": "Sleep Mode, Activated Carbon Filter, HEPA Filter, Remote Control"
            },
            {
              "attributeName": "featured function",
              "attributeValue": "UV sterilization"
            },
            {
              "attributeName": "operating language",
              "attributeValue": "English"
            },
            {
              "attributeName": "packaging types",
              "attributeValue": "Corrugated Box"
            },
            {
              "attributeName": "Power (w)",
              "attributeValue": "120W"
            },
            {
              "attributeName": "power source",
              "attributeValue": "Electric"
            },
            {
              "attributeName": "private mold",
              "attributeValue": "Yes"
            },
            {
              "attributeName": "timer",
              "attributeValue": "No"
            },
            {
              "attributeName": "warranty",
              "attributeValue": "1 Year"
            },
            {
              "attributeName": "model number",
              "attributeValue": "SOTO-Y9"
            },
            {
              "attributeName": "Application",
              "attributeValue": "Home Office Hotel Bedroom"
            },
            {
              "attributeName": "Product name",
              "attributeValue": "Air Purifier Home"
            },
            {
              "attributeName": "Function",
              "attributeValue": "Clean Air"
            },
            {
              "attributeName": "Keyword",
              "attributeValue": "Air Prurifier"
            },
            {
              "attributeName": "Feature",
              "attributeValue": "Large Room"
            },
            {
              "attributeName": "Filter",
              "attributeValue": "Pre-filter + HEPA + Activated Carbon"
            },
            {
              "attributeName": "Material",
              "attributeValue": "Plastic ABS"
            },
            {
              "attributeName": "Usage",
              "attributeValue": "Public . Home . Office . Hospital .Market"
            },
            {
              "attributeName": "Color",
              "attributeValue": "White"
            },
            {
              "attributeName": "Control Type",
              "attributeValue": "Voice Control"
            }
          ],
          "showMoreText": "Show more"
        },
        "bizType": "Product",
        "group": "attributes",
        "id": 1774437877244,
        "type": "attribute"
      }
    ],
    "moq": 1,
    "noImportCharge": false,
    "notShowRts": false,
    "notShowSample": true,
    "overseaGoods": false,
    "price": {
      "batchNum": 1,
      "currencyRule": {
        "currencyPattern": "${0}",
        "decimalPoint": ".",
        "maximumFractionDigits": 2,
        "rate": 1,
        "roundingMode": 0,
        "thousandsSeparator": ","
      },
      "formatLadderPrice": "$360-480",
      "priceHarmonizationSwitch": true,
      "productLadderPrices": [
        {
          "dollarPrice": 480,
          "formatPrice": "$480",
          "localMax": "99",
          "localMin": "1",
          "max": 99,
          "min": 1,
          "price": 480
        },
        {
          "dollarPrice": 390,
          "formatPrice": "$390",
          "localMax": "499",
          "localMin": "100",
          "max": 499,
          "min": 100,
          "price": 390
        },
        {
          "dollarPrice": 360,
          "formatPrice": "$360",
          "localMax": "-1",
          "localMin": "500",
          "max": -1,
          "min": 500,
          "price": 360
        }
      ],
      "saleType": "normal",
      "unit": "piece",
      "unitEven": "pieces"
    },
    "productCategoryId": 201345407,
    "productEncryptId": "IDX1gmQb1QDmHOgzMAMtQZzgtilACvW4qn75EmEr8tg_IQiPWzsTHj8IMgHoUmXo_m2G",
    "productId": 1601389339655,
    "productIsExhibition": false,
    "productIsHang": false,
    "productIsMarketGoods": false,
    "productIsPersonal": false,
    "productLeafId": 201345407,
    "productLightCustomizationList": [],
    "quantityUnit": 4,
    "semiHosted": false,
    "semiLightCustomization": false,
    "sevenDaySampleDelivery": true,
    "skuFeature": {
      "showBigPictureDefault": true
    },
    "sourcingTradeAvailable": true,
    "subject": "SOTO Y9 Household Air Purifier With UV Sterilizer LED Display High-Efficiency HEPA & Carbon Filters Smart Home Air Purifier",
    "supplyChainService": [],
    "supportFastCustomization": true,
    "supportLightCustomization": false,
    "tariffIncluded": false,
    "threeDayImageDesign": true,
    "tradable": true,
    "tradeAvailable": true,
    "video": {
      "cover": "https://sc01.alicdn.com/kf/Hb85d0a16aecc4c98a9f36c0ba1054591N.jpg",
      "videoId": 6000292606266
    }
  },
  "enriched_seller": {
    "accountFirstName": "Jesse",
    "accountGender": "F",
    "accountIsCgsMember": true,
    "accountIsGoldPlusSupplier": true,
    "accountIsLeaderSupplier": false,
    "accountIsPaidMember": true,
    "accountLastName": "Lee",
    "accountPortraitImage": {
      "60x60": "https://sc04.alicdn.com/kf/H311f7d393bb64f2d864568ad9d6ed805C.jpg_80x80.jpg",
      "120x120": "https://sc04.alicdn.com/kf/H311f7d393bb64f2d864568ad9d6ed805C.jpg_120x120.jpg",
      "original": "https://sc04.alicdn.com/kf/H311f7d393bb64f2d864568ad9d6ed805C.jpg",
      "200x200": "https://sc04.alicdn.com/kf/H311f7d393bb64f2d864568ad9d6ed805C.jpg_200x200.jpg"
    },
    "aliId": 2213979196048,
    "aliMemberEncryptId": "IDX1PUkOimMhelfGFY9__WDUawh-9K0ChfLMXwxGZZxZXYe5_0LyqBPlfcXiEhwtt7Ba",
    "aliMemberId": 261511416,
    "authCards": {
      "fieldName": "authCards",
      "value": {
        "authGroupInfoList": [
          {
            "authGroup": "basicCapacity",
            "authInfoList": [
              {
                "authDataShowType": "keyValue",
                "authDataType": "authOnline",
                "authDesc": "The store’s overall rating, based on feedback from other buyers",
                "authKey": "storeScore",
                "authName": "Store rating",
                "authRedirectUrl": "https://cn1551366828mvvx.en.alibaba.com/company_profile/feedback.html",
                "authValue": "5.0/5",
                "canSelected": true,
                "defaultSelected": true,
                "maxNumber": 0,
                "recommended": false,
                "selected": true
              },
              {
                "authDataShowType": "keyValue",
                "authDataType": "authOnline",
                "authDesc": "The supplier's average on-time shipment rate on Alibaba.com",
                "authKey": "onTimeDeliveryRate",
                "authName": "On-time delivery rate",
                "authValue": "100.0%",
                "canSelected": true,
                "defaultSelected": true,
                "maxNumber": 0,
                "recommended": false,
                "selected": true
              },
              {
                "authDataShowType": "keyValue",
                "authDataType": "authOnline",
                "authDesc": "The average response time of the supplier on Alibaba.com",
                "authKey": "responseTime",
                "authName": "Response time",
                "authValue": "≤3h",
                "canSelected": true,
                "defaultSelected": true,
                "maxNumber": 0,
                "recommended": false,
                "selected": true
              },
              {
                "authDataShowType": "keyValue",
                "authDataType": "authOnline",
                "authDesc": "Online revenue refers to the total amount of the supplier's transactions conducted on Alibaba.com over the last 180 days",
                "authKey": "onlineExportRevenue",
                "authName": "Online revenue",
                "authNameForBuyer": "Online revenue",
                "authValue": "US$10,000+",
                "canSelected": true,
                "defaultSelected": true,
                "maxNumber": 0,
                "recommended": false,
                "selected": true
              },
              {
                "authDataShowType": "keyValue",
                "authDataType": "authOnline",
                "authDescForMerchant": "Display Online revenue for main markets based on online GMV; the Strength Card is displayed on the product detail page only when the buyer's shipping country is one of your TOP 5 export countries. When Main Market is also selected, only the main export country data will be displayed. It is recommended that you choose one of the two to configure.",
                "authKey": "onlineShipToCountry",
                "authName": "Online revenue for main markets",
                "authNameForBuyer": "Online revenue for main markets",
                "authValue": "-",
                "canSelected": true,
                "defaultSelected": true,
                "maxNumber": 0,
                "recommended": false,
                "selected": true
              },
              {
                "authDataShowType": "keyValue",
                "authDataType": "authReport",
                "authDesc": "Floorspace data is sourced from the latest on-site inspection reports, verified by third-party agencies",
                "authKey": "companyBuildingTotalLandSize",
                "authName": "Floorspace",
                "authValue": "6475m²",
                "canSelected": true,
                "defaultSelected": false,
                "maxNumber": 0,
                "recommended": true,
                "selected": true
              },
              {
                "authDataShowType": "keyValue",
                "authDataType": "authReport",
                "authDesc": "The supplier's primary export markets",
                "authKey": "exportCapacityMarketDistribution",
                "authName": "Main markets",
                "authRedirectUrl": "https://cn1551366828mvvx.en.alibaba.com/company_profile.html",
                "authValue": "North America,Southeast Asia,South America",
                "canSelected": true,
                "defaultSelected": false,
                "maxNumber": 0,
                "recommended": true,
                "selected": true
              }
            ]
          },
          {
            "authGroup": "productionServiceCapacity",
            "authInfoList": [
              {
                "authDataShowType": "string",
                "authDataType": "authTag",
                "authDesc": "The supplier supports customization based on design drawings",
                "authKey": "customizeSrvcTypeDesignCustom",
                "authName": "Drawing-based customization",
                "authValue": "Drawing-based customization",
                "canSelected": true,
                "defaultSelected": false,
                "maxNumber": 0,
                "recommended": true,
                "selected": true,
                "tagIdentify": "customize_srvc_type_design_custom"
              },
              {
                "authDataShowType": "string",
                "authDataType": "authTag",
                "authDesc": "The supplier provides custom design and production based on specified requirements",
                "authKey": "customizeSrvcTypeFullCustom",
                "authName": "Full customization",
                "authValue": "Full customization",
                "canSelected": true,
                "defaultSelected": false,
                "maxNumber": 0,
                "recommended": true,
                "selected": true,
                "tagIdentify": "customize_srvc_type_full_custom"
              }
            ]
          },
          {
            "authGroup": "qualityAssuranceCapability",
            "authInfoList": [
              {
                "authDataShowType": "string",
                "authDataType": "authTag",
                "authDesc": "The supplier conducts final inspection on all finished products",
                "authKey": "productInspection",
                "authName": "Finished product inspection",
                "authValue": "Finished product inspection",
                "canSelected": true,
                "defaultSelected": false,
                "maxNumber": 0,
                "recommended": false,
                "selected": true,
                "tagIdentify": "product_inspection"
              },
              {
                "authDataShowType": "string",
                "authDataType": "authTag",
                "authDesc": "The supplier conducts inspections on the raw materials used in this product",
                "authKey": "onsiteMaterialInspection",
                "authName": "Completed raw material inspection",
                "authValue": "Completed raw material inspection",
                "canSelected": true,
                "defaultSelected": false,
                "maxNumber": 0,
                "recommended": false,
                "selected": true,
                "tagIdentify": "onsite_material_inspection"
              }
            ]
          },
          {
            "authGroup": "qualificationCertificate",
            "authInfoList": [
              {
                "authDataShowType": "cert",
                "authDataType": "cert",
                "authDesc": "Details of certificates held by the supplier",
                "authKey": "certList",
                "authName": "Certificates",
                "authSubInfoList": [
                  {
                    "authDataShowType": "cert",
                    "authDataType": "cert",
                    "authKey": "management_ISO 9001",
                    "authName": "ISO 9001",
                    "authPhoto": "https://sc04.alicdn.com/kf/H1f4b08eba716475a8e1a31bc6491e400e.png",
                    "authValue": "ISO 9001",
                    "canSelected": true,
                    "defaultSelected": false,
                    "recommended": false,
                    "selected": true
                  },
                  {
                    "authDataShowType": "cert",
                    "authDataType": "cert",
                    "authKey": "product_CE",
                    "authName": "CE",
                    "authPhoto": "https://sc04.alicdn.com/kf/Hdbbb6a106e8d4515be692063768d8fd4J.png",
                    "authValue": "CE",
                    "canSelected": true,
                    "defaultSelected": false,
                    "recommended": false,
                    "selected": true
                  },
                  {
                    "authDataShowType": "cert",
                    "authDataType": "cert",
                    "authKey": "product_ETL",
                    "authName": "ETL",
                    "authPhoto": "https://sc04.alicdn.com/kf/H7faf689f25d943fe9ed54c28b132d555o.png",
                    "authValue": "ETL",
                    "canSelected": true,
                    "defaultSelected": false,
                    "recommended": false,
                    "selected": true
                  },
                  {
                    "authDataShowType": "cert",
                    "authDataType": "cert",
                    "authKey": "product_Declaration of Conformity",
                    "authName": "Declaration of Conformity",
                    "authPhoto": "https://sc04.alicdn.com/kf/H048f1cf3022140f7b70c88e3a19e30a48.png",
                    "authValue": "Declaration of Conformity",
                    "canSelected": true,
                    "defaultSelected": false,
                    "recommended": false,
                    "selected": true
                  },
                  {
                    "authDataShowType": "cert",
                    "authDataType": "cert",
                    "authKey": "product_KC",
                    "authName": "KC",
                    "authPhoto": "https://sc04.alicdn.com/kf/H596128eb363e482ba36ff8abd33a06428.png",
                    "authValue": "KC",
                    "canSelected": true,
                    "defaultSelected": false,
                    "recommended": false,
                    "selected": true
                  }
                ],
                "canSelected": true,
                "defaultSelected": false,
                "maxNumber": 6,
                "recommended": false,
                "selected": true
              }
            ]
          },
          {
            "authGroup": "other",
            "authInfoList": [
              {
                "authDataShowType": "other",
                "authDataType": "showroom3d",
                "authDesc": "Buyers can explore the supplier’s showroom, production lines, and other facilities via a virtual tour",
                "authKey": "showroom3d",
                "authName": "VR showroom",
                "authRedirectUrl": "https://cn1551366828mvvx.en.alibaba.com/view/showroom/immersed.htm?_aplus_page_enable=true&ali_id=2213979196048&member_id=261511416&model=ailab&model_id=7276010&model_source=ailab&vaccount_id=268548017&wx_navbar_transparent=true",
                "canSelected": true,
                "defaultSelected": false,
                "maxNumber": 0,
                "recommended": false,
                "selected": true
              }
            ]
          }
        ],
        "identityInfo": {
          "identityDesc": "The result of enterprise type certification is Manufacturer or Combined",
          "identityFrontDesc": "For buyers looking for products with high customization and specialization, Custom Manufacturers provide dedicated production lines and custom design capabilities with an emphasis on meeting quality, delivery, and after-sales service requirements.",
          "identityFrontTitle": "What are Custom Manufacturers?",
          "identityFrontVideoCover": "https://gw.alicdn.com/imgextra/i2/O1CN01lR2MXB1M5ux9T7Rwj_!!6000000001384-2-tps-1272-716.png",
          "identityFrontVideoUrl": "https://cloud.video.taobao.com/play/u/null/p/1/e/6/t/1/387079046751.mp4?SBizCode=xiaoer",
          "identityKey": "strengthFactory",
          "identityName": "Custom Manufacturer"
        }
      }
    },
    "baoAccountAmount": "10,000",
    "baoAccountIsDisplayAssurance": true,
    "baoAccountIsService": true,
    "bgImg": "https://img.alicdn.com/imgextra/i4/O1CN01JZ9fAH1lJ4nNzWtQI_!!6000000004797-2-tps-2250-1791.png",
    "companyBusinessType": "Manufacturer,Trading Company",
    "companyEncryptId": "IDX1ufH9QRUA5S_9kmMz-mkmZfx8TmTz-qLakrx73ShqwVPzNzVdK5qSNicm-ldWRn7E",
    "companyHasPassAssessment": false,
    "companyId": 268548017,
    "companyJoinYears": "3",
    "companyLogoFileUrlSmall": "https://sc04.alicdn.com/kf/H330a4d06fe1240649ad47e9a717a1545W.png_80x80.png",
    "companyName": "SOTO Air Purification Technology (Langfang) Co., Ltd.",
    "companyProfileUrl": "https://cn1551366828mvvx.en.alibaba.com/company_profile.html",
    "companyRegisterCountry": "CN",
    "companyVideoPath": "6000319572045",
    "companyVideoUrl": "https://cn1551366828mvvx.en.alibaba.com/company_profile/video_introdution.html",
    "contactEncryptId": "8pctgRBMALMPdwR1n+Nd3TfSw9tgrwHa6wdkfYSa+s4=",
    "contactName": "Ms. Lee",
    "employeesCount": "51-100",
    "encryptAliMemberIdForEsite": "ID1cXQONIsP_5ZZbryxvKpCsteQKhsmGiTHo2Zt659vHVI*",
    "feedbackUrl": "https://cn1551366828mvvx.en.alibaba.com/company_profile/feedback.html",
    "hasVideoChat": false,
    "homeUrl": "https://cn1551366828mvvx.en.alibaba.com/index.html?from=detail&productId=1601389339655",
    "isAuthCustomCapacities": true,
    "isCompanyBusinessTypeAuth": true,
    "isDispatchGuaranteed": true,
    "isShowComplaintsInfo": false,
    "jobTitle": "Sales Manager",
    "localCompanyJoinYears": "3 yrs",
    "medalIcon": "https://img.alicdn.com/imgextra/i3/O1CN014rvHb41nmVTfR2qiu_!!6000000005132-2-tps-153-39.png",
    "overseaBrand": false,
    "ownerLoginId": "cn1551366828mvvx",
    "ownerMemberSeq": 261511416,
    "protectionWithText": "Protection with",
    "responseTimeText": "≤3h",
    "sellerSelfOperated": false,
    "showCompanyHighLight": true,
    "subDomain": "cn1551366828mvvx.en.alibaba.com",
    "supplierOnTimeDeliveryRate": "100.0%",
    "supplierRatingReviews": {
      "averageStar": "5.0",
      "latitudeScoreDTOList": [
        {
          "latitudeAverageScore": "5.0",
          "latitudeType": "supplierServices",
          "scoreScatterDTOList": [
            {
              "scatterCount": 0,
              "scatterPercentage": 0,
              "scatterValue": 1
            },
            {
              "scatterCount": 0,
              "scatterPercentage": 0,
              "scatterValue": 2
            },
            {
              "scatterCount": 0,
              "scatterPercentage": 0,
              "scatterValue": 3
            },
            {
              "scatterCount": 0,
              "scatterPercentage": 0,
              "scatterValue": 4
            },
            {
              "scatterCount": 1,
              "scatterPercentage": 100,
              "scatterValue": 5
            }
          ]
        },
        {
          "latitudeAverageScore": "5.0",
          "latitudeType": "shippingTime",
          "scoreScatterDTOList": [
            {
              "scatterCount": 0,
              "scatterPercentage": 0,
              "scatterValue": 1
            },
            {
              "scatterCount": 0,
              "scatterPercentage": 0,
              "scatterValue": 2
            },
            {
              "scatterCount": 0,
              "scatterPercentage": 0,
              "scatterValue": 3
            },
            {
              "scatterCount": 0,
              "scatterPercentage": 0,
              "scatterValue": 4
            },
            {
              "scatterCount": 1,
              "scatterPercentage": 100,
              "scatterValue": 5
            }
          ]
        },
        {
          "latitudeAverageScore": "5.0",
          "latitudeType": "productQuality",
          "scoreScatterDTOList": [
            {
              "scatterCount": 0,
              "scatterPercentage": 0,
              "scatterValue": 1
            },
            {
              "scatterCount": 0,
              "scatterPercentage": 0,
              "scatterValue": 2
            },
            {
              "scatterCount": 0,
              "scatterPercentage": 0,
              "scatterValue": 3
            },
            {
              "scatterCount": 0,
              "scatterPercentage": 0,
              "scatterValue": 4
            },
            {
              "scatterCount": 1,
              "scatterPercentage": 100,
              "scatterValue": 5
            }
          ]
        }
      ],
      "maxScore": "5.0",
      "maxStar": 5,
      "totalReviewOrderCount": 1
    },
    "taIcon": "https://sc01.alicdn.com/kf/H84599ac94bf7424ca5a3ba928ec7580a8.png",
    "tradeHalfYear": {
      "ordAmt": "10,000+",
      "ordAmt6m": 11976.19,
      "ordCnt6m": 16
    },
    "tradeHistoryUrl": "https://cn1551366828mvvx.en.alibaba.com/company_profile/trade_history.html",
    "tradeIsView": false,
    "transactionLevelUrl": "https://cn1551366828mvvx.en.alibaba.com/company_profile/transaction_level.html",
    "trustPassProfileAssessmentUrl": "https://cn1551366828mvvx.en.alibaba.com/company_profile/trustpass_profile.html?certification_type=intl_assessment",
    "verifiedManufactruers": {
      "icon": "https://sc01.alicdn.com/kf/H99e427c9965d4ed882700c6668bcb380b.png",
      "explain": "Custom Manufacturers are service-specific Verified Suppliers who are third-party verified to provide dedicated production lines and customization capabilities that help Alibaba.com buyers transform their ideas into actual products.",
      "text": "Verified as Custom Manufacturer"
    }
  },
  "enriched_review": {
    "storeReview": {
      "averageStar": 5,
      "reviewRatingText": "Store rating:",
      "totalReviewCount": 1
    }
  },
  "enriched_description": {
    "details": [
      {
        "text": "LED Display: Provides real-time air quality monitoring.",
        "type": "text"
      },
      {
        "text": "High-Efficiency Filters: Combines HEPA and Activated Carbon for superior purification.",
        "type": "text"
      },
      {
        "text": "UV Sterilization: Kills bacteria and viruses for enhanced cleanliness.",
        "type": "text"
      },
      {
        "text": "Quiet Operation: Operates at ≤ 70 dB for peaceful use.",
        "type": "text"
      },
      {
        "text": "Compact Design: Easy to place in small spaces like bedrooms.",
        "type": "text"
      },
      {
        "text": "Voice and hand gesture control",
        "type": "text"
      },
      {
        "text": "UV-Photo catalyst system and plasma destroy pathogens",
        "type": "text"
      },
      {
        "text": "Concealed medical caster design",
        "type": "text"
      },
      {
        "text": "High density plasma",
        "type": "text"
      },
      {
        "text": "Operation by mobile APP",
        "type": "text"
      },
      {
        "mainSimilarity": 0.8,
        "resolutionType": "medium",
        "type": "image",
        "url": "https://sc04.alicdn.com/kf/Hca8df4c2a63542199f5ad2cbc7fd94076.jpg",
        "isContainMainBody": false,
        "traceInfo": {
          "name": "Ai_Spec_Image",
          "param": {}
        },
        "width": 800,
        "height": 800
      },
      {
        "mainSimilarity": 0.8,
        "resolutionType": "medium",
        "type": "image",
        "url": "https://sc04.alicdn.com/kf/H4c0b5a8ae4284a5e83f4cf61afa1bbb65.jpg",
        "isContainMainBody": false,
        "traceInfo": {
          "name": "Ai_Spec_Image",
          "param": {}
        },
        "width": 800,
        "height": 800
      },
      {
        "mainSimilarity": 0.8,
        "resolutionType": "medium",
        "type": "image",
        "url": "https://sc04.alicdn.com/kf/H6fee0fea9baa45cdb3ee0a09e57af3f3A.jpg",
        "isContainMainBody": false,
        "traceInfo": {
          "name": "Ai_Spec_Image",
          "param": {}
        },
        "width": 800,
        "height": 800
      },
      {
        "mainSimilarity": 0.8,
        "resolutionType": "medium",
        "type": "image",
        "url": "https://sc04.alicdn.com/kf/Hd31d2606e2ff45ab959f48f74fdb64c1e.jpg",
        "isContainMainBody": false,
        "traceInfo": {
          "name": "Ai_Spec_Image",
          "param": {}
        },
        "width": 800,
        "height": 800
      },
      {
        "mainSimilarity": 0.8,
        "resolutionType": "medium",
        "type": "image",
        "url": "https://sc04.alicdn.com/kf/Hb0f43725e15b4facbf3f9f63431d4d75Q.jpg",
        "isContainMainBody": false,
        "traceInfo": {
          "name": "Ai_Spec_Image",
          "param": {}
        },
        "width": 800,
        "height": 800
      },
      {
        "mainSimilarity": 0.8,
        "resolutionType": "medium",
        "type": "image",
        "url": "https://sc04.alicdn.com/kf/H5f51b98893b6440dac67de202d70701ao.jpg",
        "isContainMainBody": false,
        "traceInfo": {
          "name": "Ai_Spec_Image",
          "param": {}
        },
        "width": 800,
        "height": 800
      },
      {
        "mainSimilarity": 0.8,
        "resolutionType": "medium",
        "type": "image",
        "url": "https://sc04.alicdn.com/kf/H18d1e4ab355b44e997b73c09d601d3c2l.jpg",
        "isContainMainBody": false,
        "traceInfo": {
          "name": "Ai_Spec_Image",
          "param": {}
        },
        "width": 800,
        "height": 800
      },
      {
        "mainSimilarity": 0.8,
        "resolutionType": "medium",
        "type": "image",
        "url": "https://sc04.alicdn.com/kf/Hc9292fe1734c42ec891f46c34c556e7eW.jpg",
        "isContainMainBody": false,
        "traceInfo": {
          "name": "Ai_Spec_Image",
          "param": {}
        },
        "width": 800,
        "height": 800
      },
      {
        "mainSimilarity": 0.8,
        "resolutionType": "medium",
        "type": "image",
        "url": "https://sc04.alicdn.com/kf/H041d6fa7a4834cb28b6b119655c0ba66k.jpg",
        "isContainMainBody": false,
        "traceInfo": {
          "name": "Ai_Spec_Image",
          "param": {}
        },
        "width": 800,
        "height": 800
      }
    ],
    "videoId": 6000292606266,
    "title": "Product Description"
  },
  "enriched_product_basic_properties": [
    {
      "attrName": "air quality display",
      "attrNameId": 235523408,
      "attrValue": "Yes",
      "attrValueId": 3354152
    },
    {
      "attrName": "pm cadr",
      "attrNameId": 235502399,
      "attrValue": "Other"
    },
    {
      "attrName": "type",
      "attrNameId": 191284008,
      "attrValue": "Activated Carbon Air Filter",
      "attrValueId": 351868
    },
    {
      "attrName": "Brand",
      "attrNameId": 2,
      "attrValue": "SOTO"
    },
    {
      "attrName": "place of origin",
      "attrNameId": 1,
      "attrValue": "Hebei, China"
    },
    {
      "attrName": "after-sales service provided",
      "attrNameId": 100008387,
      "attrValue": "Overseas Call Centers",
      "attrValueId": 190063383
    },
    {
      "attrName": "app-controlled",
      "attrNameId": 235505890,
      "attrValue": "Yes",
      "attrValueId": 3354152
    },
    {
      "attrName": "application",
      "attrNameId": 210194274,
      "attrValue": "Hotel, Office, Commercial, Household, Hospital",
      "attrValueId": 3413080
    },
    {
      "attrName": "capacity (cfm)",
      "attrNameId": 19189,
      "attrValue": "Other"
    },
    {
      "attrName": "Control Type",
      "attrNameId": 210242117,
      "attrValue": "Touch Control, Voice Control",
      "attrValueId": 73263985
    },
    {
      "attrName": "dimensions (l x w x h (inches)",
      "attrNameId": 19208,
      "attrValue": "14.17*14.17*39.37"
    },
    {
      "attrName": "Feature",
      "attrNameId": 373265001,
      "attrValue": "Sleep Mode, Activated Carbon Filter, HEPA Filter, Remote Control, Large Room",
      "attrValueId": 190092465
    },
    {
      "attrName": "featured function",
      "attrNameId": 235508558,
      "attrValue": "UV sterilization",
      "attrValueId": 1879466993
    },
    {
      "attrName": "gaseous pollutant cadr",
      "attrNameId": 235506193,
      "attrValue": "780m³/h(27545.44ft3/h)"
    },
    {
      "attrName": "installation",
      "attrNameId": 191284165,
      "attrValue": "Portable",
      "attrValueId": 3528036
    },
    {
      "attrName": "Material",
      "attrNameId": 390873113,
      "attrValue": "Plastic, Plastic ABS",
      "attrValueId": 3954276
    },
    {
      "attrName": "Noise",
      "attrNameId": 210190120,
      "attrValue": "≤ 70 dB",
      "attrValueId": 190092207
    },
    {
      "attrName": "operating language",
      "attrNameId": 200499263,
      "attrValue": "English",
      "attrValueId": 7258764
    },
    {
      "attrName": "packaging types",
      "attrNameId": 379223711,
      "attrValue": "Corrugated Box",
      "attrValueId": 1449369374
    },
    {
      "attrName": "Power (w)",
      "attrNameId": 19261,
      "attrValue": "120W(0.16hp)"
    },
    {
      "attrName": "power source",
      "attrNameId": 210196802,
      "attrValue": "Electric",
      "attrValueId": 190063384
    },
    {
      "attrName": "private mold",
      "attrNameId": 250018576,
      "attrValue": "Yes",
      "attrValueId": 3354152
    },
    {
      "attrName": "recommended room size（square feet）",
      "attrNameId": 235512239,
      "attrValue": "> 400 sq ft",
      "attrValueId": 190074311
    },
    {
      "attrName": "timer",
      "attrNameId": 210190706,
      "attrValue": "No",
      "attrValueId": 3262824
    },
    {
      "attrName": "warranty",
      "attrNameId": 100008447,
      "attrValue": "1 Year",
      "attrValueId": 54411378
    },
    {
      "attrName": "model number",
      "attrNameId": 3,
      "attrValue": "SOTO-Y9"
    },
    {
      "attrName": "Application",
      "attrValue": "Home Office Hotel Bedroom"
    },
    {
      "attrName": "Product name",
      "attrValue": "Air Purifier Home"
    },
    {
      "attrName": "Function",
      "attrValue": "Clean Air"
    },
    {
      "attrName": "Keyword",
      "attrValue": "Air Prurifier"
    },
    {
      "attrName": "Filter",
      "attrValue": "Pre-filter + HEPA + Activated Carbon"
    },
    {
      "attrName": "Usage",
      "attrValue": "Public . Home . Office . Hospital .Market"
    },
    {
      "attrName": "Color",
      "attrValue": "White"
    }
  ],
  "enriched_product_other_properties": [
    {
      "attrName": "place of origin",
      "attrNameId": 1,
      "attrValue": "Hebei, China"
    },
    {
      "attrName": "app-controlled",
      "attrNameId": 235505890,
      "attrValue": "Yes",
      "attrValueId": 3354152
    },
    {
      "attrName": "Control Type",
      "attrNameId": 210242117,
      "attrValue": "Touch Control",
      "attrValueId": 73263985
    },
    {
      "attrName": "Material",
      "attrNameId": 390873113,
      "attrValue": "Plastic",
      "attrValueId": 3954276
    },
    {
      "attrName": "Noise",
      "attrNameId": 210190120,
      "attrValue": "≤ 70 dB",
      "attrValueId": 190092207
    },
    {
      "attrName": "recommended room size（square feet）",
      "attrNameId": 235512239,
      "attrValue": "> 400 sq ft",
      "attrValueId": 190074311
    },
    {
      "attrName": "Brand",
      "attrNameId": 2,
      "attrValue": "SOTO"
    },
    {
      "attrName": "after-sales service provided",
      "attrNameId": 100008387,
      "attrValue": "Overseas Call Centers",
      "attrValueId": 190063383
    },
    {
      "attrName": "application",
      "attrNameId": 210194274,
      "attrValue": "Hotel, Office, Commercial, Household, Hospital",
      "attrValueId": 3413080
    },
    {
      "attrName": "capacity (cfm)",
      "attrNameId": 19189,
      "attrValue": "Other"
    },
    {
      "attrName": "dimensions (l x w x h (inches)",
      "attrNameId": 19208,
      "attrValue": "14.17*14.17*39.37"
    },
    {
      "attrName": "Feature",
      "attrNameId": 373265001,
      "attrValue": "Sleep Mode, Activated Carbon Filter, HEPA Filter, Remote Control",
      "attrValueId": 190092465
    },
    {
      "attrName": "featured function",
      "attrNameId": 235508558,
      "attrValue": "UV sterilization",
      "attrValueId": 1879466993
    },
    {
      "attrName": "gaseous pollutant cadr",
      "attrNameId": 235506193,
      "attrValue": "780m³/h(27545.44ft3/h)"
    },
    {
      "attrName": "installation",
      "attrNameId": 191284165,
      "attrValue": "Portable",
      "attrValueId": 3528036
    },
    {
      "attrName": "operating language",
      "attrNameId": 200499263,
      "attrValue": "English",
      "attrValueId": 7258764
    },
    {
      "attrName": "packaging types",
      "attrNameId": 379223711,
      "attrValue": "Corrugated Box",
      "attrValueId": 1449369374
    },
    {
      "attrName": "Power (w)",
      "attrNameId": 19261,
      "attrValue": "120W(0.16hp)"
    },
    {
      "attrName": "power source",
      "attrNameId": 210196802,
      "attrValue": "Electric",
      "attrValueId": 190063384
    },
    {
      "attrName": "private mold",
      "attrNameId": 250018576,
      "attrValue": "Yes",
      "attrValueId": 3354152
    },
    {
      "attrName": "timer",
      "attrNameId": 210190706,
      "attrValue": "No",
      "attrValueId": 3262824
    },
    {
      "attrName": "warranty",
      "attrNameId": 100008447,
      "attrValue": "1 Year",
      "attrValueId": 54411378
    },
    {
      "attrName": "model number",
      "attrNameId": 3,
      "attrValue": "SOTO-Y9"
    },
    {
      "attrName": "Application",
      "attrValue": "Home Office Hotel Bedroom"
    },
    {
      "attrName": "Product name",
      "attrValue": "Air Purifier Home"
    },
    {
      "attrName": "Function",
      "attrValue": "Clean Air"
    },
    {
      "attrName": "Keyword",
      "attrValue": "Air Prurifier"
    },
    {
      "attrName": "Feature",
      "attrValue": "Large Room"
    },
    {
      "attrName": "Filter",
      "attrValue": "Pre-filter + HEPA + Activated Carbon"
    },
    {
      "attrName": "Material",
      "attrValue": "Plastic ABS"
    },
    {
      "attrName": "Usage",
      "attrValue": "Public . Home . Office . Hospital .Market"
    },
    {
      "attrName": "Color",
      "attrValue": "White"
    },
    {
      "attrName": "Control Type",
      "attrValue": "Voice Control"
    }
  ],
  "enriched_product_key_industry_properties": [
    {
      "attrName": "air quality display",
      "attrNameId": 235523408,
      "attrValue": "Yes",
      "attrValueId": 3354152
    },
    {
      "attrName": "pm cadr",
      "attrNameId": 235502399,
      "attrValue": "Other"
    },
    {
      "attrName": "type",
      "attrNameId": 191284008,
      "attrValue": "Activated Carbon Air Filter",
      "attrValueId": 351868
    }
  ],
  "enriched_sku": {
    "firstSkuId": 11000981677844,
    "skuAttrs": [
      {
        "id": 210190015,
        "name": "color",
        "type": "COLOR",
        "values": [
          {
            "color": "#ffffff",
            "hotIconUrl": "https://sc01.alicdn.com/kf/Hd58a2101f24141a0ae490d8f57a0c169c.png",
            "hotSkuAttr": false,
            "id": 3331185,
            "name": "White",
            "selected": true,
            "type": "COLOR",
            "usable": true
          }
        ]
      },
      {
        "id": 19283,
        "name": "Voltage (V)",
        "type": "TEXT",
        "values": [
          {
            "hotIconUrl": "https://sc01.alicdn.com/kf/Hd58a2101f24141a0ae490d8f57a0c169c.png",
            "hotSkuAttr": false,
            "id": -2,
            "name": "110V/220V",
            "selected": true,
            "type": "TEXT",
            "usable": true
          }
        ]
      },
      {
        "id": 200009209,
        "name": "plug type",
        "type": "TEXT",
        "values": [
          {
            "hotIconUrl": "https://sc01.alicdn.com/kf/Hd58a2101f24141a0ae490d8f57a0c169c.png",
            "hotSkuAttr": false,
            "id": 3496622,
            "name": "US",
            "selected": false,
            "type": "TEXT",
            "usable": true
          },
          {
            "hotIconUrl": "https://sc01.alicdn.com/kf/Hd58a2101f24141a0ae490d8f57a0c169c.png",
            "hotSkuAttr": false,
            "id": 3237107,
            "name": "AU",
            "selected": true,
            "type": "TEXT",
            "usable": true
          },
          {
            "hotIconUrl": "https://sc01.alicdn.com/kf/Hd58a2101f24141a0ae490d8f57a0c169c.png",
            "hotSkuAttr": false,
            "id": 3247091,
            "name": "UK",
            "selected": false,
            "type": "TEXT",
            "usable": true
          },
          {
            "hotIconUrl": "https://sc01.alicdn.com/kf/Hd58a2101f24141a0ae490d8f57a0c169c.png",
            "hotSkuAttr": false,
            "id": 3353807,
            "name": "EU",
            "selected": false,
            "type": "TEXT",
            "usable": true
          }
        ]
      }
    ],
    "skuInfoMap": {
      "210190015:3331185;19283:-2;200009209:3247091;": {
        "id": 11000981677845
      },
      "210190015:3331185;19283:-2;200009209:3496622;": {
        "id": 11000981677847
      },
      "210190015:3331185;19283:-2;200009209:3237107;": {
        "id": 11000981677844
      },
      "210190015:3331185;19283:-2;200009209:3353807;": {
        "id": 11000981677846
      }
    },
    "skuSummaryAttrs": [
      {
        "id": 210190015,
        "name": "color",
        "type": "COLOR",
        "values": [
          {
            "color": "#ffffff",
            "hotIconUrl": "https://sc01.alicdn.com/kf/Hd58a2101f24141a0ae490d8f57a0c169c.png",
            "hotSkuAttr": false,
            "id": 3331185,
            "name": "White",
            "selected": true,
            "type": "COLOR",
            "usable": true
          }
        ]
      },
      {
        "id": 200009209,
        "name": "plug type",
        "type": "TEXT",
        "values": [
          {
            "hotIconUrl": "https://sc01.alicdn.com/kf/Hd58a2101f24141a0ae490d8f57a0c169c.png",
            "hotSkuAttr": false,
            "id": 3496622,
            "name": "US",
            "selected": false,
            "type": "TEXT",
            "usable": true
          },
          {
            "hotIconUrl": "https://sc01.alicdn.com/kf/Hd58a2101f24141a0ae490d8f57a0c169c.png",
            "hotSkuAttr": false,
            "id": 3237107,
            "name": "AU",
            "selected": true,
            "type": "TEXT",
            "usable": true
          },
          {
            "hotIconUrl": "https://sc01.alicdn.com/kf/Hd58a2101f24141a0ae490d8f57a0c169c.png",
            "hotSkuAttr": false,
            "id": 3247091,
            "name": "UK",
            "selected": false,
            "type": "TEXT",
            "usable": true
          },
          {
            "hotIconUrl": "https://sc01.alicdn.com/kf/Hd58a2101f24141a0ae490d8f57a0c169c.png",
            "hotSkuAttr": false,
            "id": 3353807,
            "name": "EU",
            "selected": false,
            "type": "TEXT",
            "usable": true
          }
        ]
      },
      {
        "id": 19283,
        "name": "Voltage (V)",
        "type": "TEXT",
        "values": [
          {
            "hotIconUrl": "https://sc01.alicdn.com/kf/Hd58a2101f24141a0ae490d8f57a0c169c.png",
            "hotSkuAttr": false,
            "id": -2,
            "name": "110V/220V",
            "selected": true,
            "type": "TEXT",
            "usable": true
          }
        ]
      }
    ]
  },
  "metadata": {
    "id": "1601389339655",
    "url": "https://www.alibaba.com/product-detail/SOTO-Y9-Household-Air-Purifier-With_1601389339655.html?priceId=da1ed0dca5704cee9979265cf56e112d",
    "sourceUrl": "https://www.alibaba.com/search/page?SearchScene=proSearch&SearchText=air+purifier&from=pcHomeContent&page=1&pro=true",
    "seedId": "e081a79514d7",
    "seedType": "query",
    "seedValue": "air purifier",
    "scrapedTime": "2026-03-25T11:24:32Z",
    "fingerprint": "97c8b1d324c19c4253ad",
    "pageIndex": 1,
    "domain": "alibaba.com"
  }
}
```

### Example: supplier (`type = "supplier"`)

```
{
  "title": "SOTO Air Purification Technology (Langfang) Co., Ltd.",
  "imageUrl": "https://sc02.alicdn.com/kf/H330a4d06fe1240649ad47e9a717a1545W.png",
  "seedId": "f1f719868849",
  "seedKind": "supplier",
  "supplier_identity": {
    "action": "https://cn1551366828mvvx.en.alibaba.com/company_profile.html",
    "companyId": "268548017",
    "companyName": "SOTO Air Purification Technology (Langfang) Co., Ltd.",
    "companyTitle": "SOTO Air Purification Technology (Langfang) Co., Ltd.",
    "companyTitleTags": [
      "https://img.alicdn.com/imgextra/i4/O1CN01ZQqlCv1icMsN1gizu_!!6000000004433-2-tps-172-64.png"
    ]
  },
  "supplier_capacity": {
    "areaNumber": "6,400+",
    "staffNumber": "60+",
    "countryCode": "CN",
    "city": "Hebei Province"
  },
  "supplier_performance": {
    "reviewScore": "5.0",
    "reviewCount": 1,
    "reviewLink": "https://cn1551366828mvvx.en.alibaba.com/company_profile/feedback.html",
    "onTimeDelivery": "100%",
    "replyAvgTime": "≤3h",
    "reorderRate": "<15%",
    "onlineRevenue": "$11.9K+"
  },
  "supplier_products": {
    "mainProducts": [
      {
        "name": "Household Air Purifiers"
      },
      {
        "name": "Commercial Air Purifiers"
      },
      {
        "name": "Car Air Purifiers"
      },
      {
        "name": "Air Purifier Parts"
      }
    ],
    "productList": [
      {
        "action": "https://www.alibaba.com/product-detail/SOTO-Y8-Portable-Electric-Plastic-HEPA_1601622282201.html",
        "productId": "1601622282201",
        "productImg": "https://s.alicdn.com/@sc04/kf/H2eff342a11f243c5a2ce984c39361958V.png_300x300.png",
        "price": "$215-260",
        "moq": "Min. order: 1 unit",
        "traceCommonArgs": {
          "productId": "1601622282201",
          "requestGlobalId": "2101c49d17744383468971226e0eec_icbu.search.ai_supplierSearch_prodList",
          "docType": "supplier_card",
          "docId": "ad5425f37dc04597ad11575b4d8576b8",
          "recallKeyWord": "air%2C+purifier",
          "pid": "601_0000_8919",
          "showAd": "false",
          "enKeyword": "air+purifier",
          "oriKeyWord": "air+purifier",
          "companyId": 268548017,
          "rlt_rank": "0",
          "langident": "en",
          "traceInfoStr": "K6zN2aqbCx1nsIk0AZErRLeSxwchML7cdj4rnVPH0ya6XWoONuQ9g+8HqIXWv6Zl"
        },
        "cateId": "201345407"
      },
      {
        "action": "https://www.alibaba.com/product-detail/SOTO-Y6-Portable-Home-Air-Purifier_1601389440575.html",
        "productId": "1601389440575",
        "productImg": "https://s.alicdn.com/@sc04/kf/H8a905245e474482a9ad3e1b2d0281a71W.jpg_300x300.jpg",
        "price": "$405",
        "moq": "Min. order: 1 unit",
        "traceCommonArgs": {
          "productId": "1601389440575",
          "requestGlobalId": "2101c49d17744383468971226e0eec_icbu.search.ai_supplierSearch_prodList",
          "docType": "supplier_card",
          "docId": "ad5425f37dc04597ad11575b4d8576b8",
          "recallKeyWord": "air%2C+purifier",
          "pid": "601_0000_8919",
          "showAd": "false",
          "enKeyword": "air+purifier",
          "oriKeyWord": "air+purifier",
          "companyId": 268548017,
          "rlt_rank": "1",
          "langident": "en",
          "traceInfoStr": "K6zN2aqbCx1nsIk0AZErRLeSxwchML7cdj4rnVPH0ya6XWoONuQ9g+8HqIXWv6Zl"
        },
        "cateId": "201345407"
      },
      {
        "action": "https://www.alibaba.com/product-detail/SOTO-YM-Electrostatic-Air-Purifier-HEPA_1601354378856.html",
        "productId": "1601354378856",
        "productImg": "https://s.alicdn.com/@sc04/kf/H3a2e8c588a7e4d05905c0c010e35b9f0H.jpg_300x300.jpg",
        "price": "$520-690",
        "moq": "Min. order: 1 piece",
        "traceCommonArgs": {
          "productId": "1601354378856",
          "requestGlobalId": "2101c49d17744383468971226e0eec_icbu.search.ai_supplierSearch_prodList",
          "docType": "supplier_card",
          "docId": "ad5425f37dc04597ad11575b4d8576b8",
          "recallKeyWord": "air%2C+purifier",
          "pid": "601_0000_8919",
          "showAd": "false",
          "enKeyword": "air+purifier",
          "oriKeyWord": "air+purifier",
          "companyId": 268548017,
          "rlt_rank": "2",
          "langident": "en",
          "traceInfoStr": "K6zN2aqbCx1nsIk0AZErRLeSxwchML7cdj4rnVPH0ya6XWoONuQ9g+8HqIXWv6Zl"
        },
        "cateId": "201345407"
      },
      {
        "action": "https://www.alibaba.com/product-detail/SOTO-Y9-Portable-Smart-Air-Purifier_1601389344642.html",
        "productId": "1601389344642",
        "productImg": "https://s.alicdn.com/@sc04/kf/H7bdfca98966d4f7a8b2f42583bb45e3e4.jpg_300x300.jpg",
        "price": "$432",
        "moq": "Min. order: 1 piece",
        "traceCommonArgs": {
          "productId": "1601389344642",
          "requestGlobalId": "2101c49d17744383468971226e0eec_icbu.search.ai_supplierSearch_prodList",
          "docType": "supplier_card",
          "docId": "ad5425f37dc04597ad11575b4d8576b8",
          "recallKeyWord": "air%2C+purifier",
          "pid": "601_0000_8919",
          "showAd": "false",
          "enKeyword": "air+purifier",
          "oriKeyWord": "air+purifier",
          "companyId": 268548017,
          "rlt_rank": "3",
          "langident": "en",
          "traceInfoStr": "K6zN2aqbCx1nsIk0AZErRLeSxwchML7cdj4rnVPH0ya6XWoONuQ9g+8HqIXWv6Zl"
        },
        "cateId": "201345407"
      },
      {
        "action": "https://www.alibaba.com/product-detail/SOTO-Y6-Home-Air-Purifier-CADR_1601372971994.html",
        "productId": "1601372971994",
        "productImg": "https://s.alicdn.com/@sc04/kf/H80aab06e9d6943c4aaa596b8e7a50427g.jpg_300x300.jpg",
        "price": "$310-450",
        "moq": "Min. order: 1 unit",
        "traceCommonArgs": {
          "productId": "1601372971994",
          "requestGlobalId": "2101c49d17744383468971226e0eec_icbu.search.ai_supplierSearch_prodList",
          "docType": "supplier_card",
          "docId": "ad5425f37dc04597ad11575b4d8576b8",
          "recallKeyWord": "air%2C+purifier",
          "pid": "601_0000_8919",
          "showAd": "false",
          "enKeyword": "air+purifier",
          "oriKeyWord": "air+purifier",
          "companyId": 268548017,
          "rlt_rank": "4",
          "langident": "en",
          "traceInfoStr": "K6zN2aqbCx1nsIk0AZErRLeSxwchML7cdj4rnVPH0ya6XWoONuQ9g+8HqIXWv6Zl"
        },
        "cateId": "201345407"
      }
    ]
  },
  "supplier_media": {
    "companyIcon": "https://sc02.alicdn.com/kf/H330a4d06fe1240649ad47e9a717a1545W.png",
    "companyImage": [
      "https://s.alicdn.com/@sc04/kf/H0194c990647442d69dc4b447527b1205p.jpg_640x640.jpg",
      "https://s.alicdn.com/@sc04/kf/H08eb7d95c287471686d3dd44a161fa60L.jpg_640x640.jpg",
      "https://s.alicdn.com/@sc04/kf/H1ef34df382b449d8928c73328447d7c3h.jpg_640x640.jpg",
      "https://s.alicdn.com/@sc04/kf/H49bf06d1e98e484cb403895fb450fc10A.jpg_640x640.jpg",
      "https://s.alicdn.com/@sc04/kf/Hbc8e53eb9db14aa9951c6ea2d3735fccJ.jpg_640x640.jpg",
      "https://s.alicdn.com/@sc04/kf/Hbe598918d0af4d2ba8f09daa0abb73a5e.jpg_640x640.jpg",
      "https://s.alicdn.com/@sc04/kf/Hcc73ab5d9b934857b3c5c9144d0d1593z.jpg_640x640.jpg",
      "https://s.alicdn.com/@sc04/kf/Hd49b4e37c0e54465a4c23d43bf8d33348.jpg_640x640.jpg",
      "https://s.alicdn.com/@sc04/kf/Hda928cfddc1a4de2987791bbbc8efb85b.jpg_640x640.jpg",
      "https://s.alicdn.com/@sc04/kf/He452df23d4294f97abe4a641d296b5d0j.jpg_640x640.jpg",
      "https://s.alicdn.com/@sc04/kf/He683a963c481402f9cd76acc161d1ef9c.jpg_640x640.jpg",
      "https://s.alicdn.com/@sc04/kf/Hf42d8400db6f4cb39b7bf89f994ca21d2.jpg_640x640.jpg",
      "https://s.alicdn.com/@sc04/kf/H06b0c9bbe5de4a749fd4bbe974355729f.jpg_640x640.jpg",
      "https://s.alicdn.com/@sc04/kf/H0c7ca24ae98c46d8bff88cae20bc5db6D.jpg_640x640.jpg",
      "https://s.alicdn.com/@sc04/kf/H11a41d9cf1ff4faa8a9fb74dcfaaa71dw.jpg_640x640.jpg",
      "https://s.alicdn.com/@sc04/kf/H1d20260d2b574858abde9a69fa9783591.jpg_640x640.jpg",
      "https://s.alicdn.com/@sc04/kf/H23c24c85ac0a4b54ad5151951d3e40b63.jpg_640x640.jpg",
      "https://s.alicdn.com/@sc04/kf/H2425159cb18e4f4486b1b54bf1136b35K.jpg_640x640.jpg",
      "https://s.alicdn.com/@sc04/kf/H29a88b1744b744868d2c1fad95703443I.jpg_640x640.jpg",
      "https://s.alicdn.com/@sc04/kf/H3a00bbe13564413cb71cbf3d9ac22abeR.jpg_640x640.jpg",
      "https://s.alicdn.com/@sc04/kf/H3ec3b9758c774df3919f8b92775b3da51.jpg_640x640.jpg",
      "https://s.alicdn.com/@sc04/kf/H478a92ccb39944dc9f073ba9810d0301r.jpg_640x640.jpg",
      "https://s.alicdn.com/@sc04/kf/H4b3c2396f7544e30bd3b4c5ba0c46f4f7.jpg_640x640.jpg",
      "https://s.alicdn.com/@sc04/kf/H55f7df7f9007457294f1346c84de2607w.jpg_640x640.jpg",
      "https://s.alicdn.com/@sc04/kf/H5c8cb18a53ee41efbeddc210b6c11ffdp.jpg_640x640.jpg",
      "https://s.alicdn.com/@sc04/kf/H6356faabb06642f4a400ac033ba292ffX.jpg_640x640.jpg",
      "https://s.alicdn.com/@sc04/kf/H669bb6bae7344594a2d6a5baa029ad0en.jpg_640x640.jpg",
      "https://s.alicdn.com/@sc04/kf/H6c78bc2bd909407cb855a4deff5c66c7S.jpg_640x640.jpg",
      "https://s.alicdn.com/@sc04/kf/H72f5f153c28541da9eca0f152f0e5891a.jpg_640x640.jpg",
      "https://s.alicdn.com/@sc04/kf/H735ae9e75a454f2389ab112f7d40b4eag.jpg_640x640.jpg",
      "https://s.alicdn.com/@sc04/kf/H740896f38a47463d9b01f5a222a7a1e16.jpg_640x640.jpg",
      "https://s.alicdn.com/@sc04/kf/H76d696880f0b42e09cf891266c00d62fE.jpg_640x640.jpg",
      "https://s.alicdn.com/@sc04/kf/H7eaaa44b8335408abac82ad85de338741.jpg_640x640.jpg",
      "https://s.alicdn.com/@sc04/kf/H956e621d725c42018796f4bbb1a41628F.jpg_640x640.jpg",
      "https://s.alicdn.com/@sc04/kf/Hb402430feaa349ac9c1c81806ae6a76cK.jpg_640x640.jpg",
      "https://s.alicdn.com/@sc04/kf/Hb5547e63e7294e729c1ff3934e18e50bP.jpg_640x640.jpg",
      "https://s.alicdn.com/@sc04/kf/Hbb43cc4b8809451dac94a03d33116eecW.jpg_640x640.jpg",
      "https://s.alicdn.com/@sc04/kf/Hbcab2330f508465ba73d2b40af93db3bd.jpg_640x640.jpg",
      "https://s.alicdn.com/@sc04/kf/Hbd365f345ed9426b89aa5661276db659P.jpg_640x640.jpg",
      "https://s.alicdn.com/@sc04/kf/Hc2734090a00a4ffabc153315db7e35665.jpg_640x640.jpg",
      "https://s.alicdn.com/@sc04/kf/Hc4e3a0b1d53a48fe8982b8a901da76e1O.jpg_640x640.jpg",
      "https://s.alicdn.com/@sc04/kf/Hd3472da7e51c4e7cbd525d051d9402e7E.jpg_640x640.jpg",
      "https://s.alicdn.com/@sc04/kf/Hd3e9ec72916b4599bc9344b755265219w.jpg_640x640.jpg",
      "https://s.alicdn.com/@sc04/kf/Hec4f94bdcf26494a961c0a3ff33d07f0K.jpg_640x640.jpg",
      "https://s.alicdn.com/@sc04/kf/Hf721a0511ef34837bc440f4befb7c6e72.jpg_640x640.jpg",
      "https://s.alicdn.com/@sc04/kf/Hf72997262d954a8b8391f6a669d3ac42I.jpg_640x640.jpg"
    ],
    "videoUrl": "https://play.video.alibaba.com/global/play/6000319476620.mp4",
    "videoPoster": "https://sc04.alicdn.com/kf/H5a985bc785744f688066d06ad1427bf2e.jpg",
    "vrUrl": "https://cn1551366828mvvx.en.alibaba.com/view/showroom/immersed.htm?_aplus_page_enable=true&ali_id=2213979196048&member_id=261511416&model=ailab&model_id=7276010&model_source=ailab&vaccount_id=268548017&wx_navbar_transparent=true"
  },
  "supplier_customization": {
    "customizationOptions": [
      "color",
      "material",
      "size",
      "logo",
      "packaging",
      "label",
      "graphic"
    ]
  },
  "supplier_badges": {
    "tagList": [
      "Finished product inspection",
      "Full customization",
      "Minor customization",
      "ODM service available",
      "Patents awarded (1)",
      "Warranty available",
      "Supplier assessment procedures"
    ],
    "factoryCertificationType": "strengthFactory",
    "factoryCertificationLabel": "Custom Manufacturer",
    "verifiedSupplier": true,
    "verifiedSupplierPro": false,
    "isFactory": true,
    "goldYears": "3 yrs",
    "goldYearsNumber": "3",
    "newAd": false
  },
  "supplier_certifications": {
    "certIconList": [
      {
        "name": "CE",
        "image": "https://sc04.alicdn.com/kf/Hdbbb6a106e8d4515be692063768d8fd4J.png_100x100.png"
      },
      {
        "name": "ISO",
        "image": "https://sc04.alicdn.com/kf/H01375944c6664afb8afb2740672583e7H.png_100x100.png"
      },
      {
        "name": "KC",
        "image": "https://sc04.alicdn.com/kf/H596128eb363e482ba36ff8abd33a06428.png_100x100.png"
      }
    ]
  },
  "supplier_tracking": {
    "traceCommonArgs": {
      "companyId": "268548017",
      "isManufacture": "1",
      "requestGlobalId": "2101c49d17744383468971226e0eec_icbu.search.ai_supplierSearch_prodList",
      "docType": "supplier_card",
      "docId": "ad5425f37dc04597ad11575b4d8576b8",
      "rank": 0,
      "pid": "601_0000_8919",
      "traceInfoStr": "K6zN2aqbCx1nsIk0AZErRG+fMrcCfxdk00rCtLgYUx4="
    }
  },
  "supplier_contact": {
    "contactSupplier": "https://message.alibaba.com/msgsend/contact.htm?action=contact_action&appForm=s_en&chatToken=RWRIaHZYd0dEaGQxU2FpNitNWmRqVUR1eWNoakxXcHdvS2d6TzdWY3B4VGJqL0U2cFY5eHU4a1oxUTBaOWFFRFNaMzNzN283QnJNMlAraG5IeE9RcVhrSUJXS2NsUGJ3dFVYS3IvVUpGTzlLVEg5bjhlcEVxcUV5UUFwSHMzRU5jZGNrUlIwS2N1S20vRVAxRDl2UmlBPT0mdmVyc2lvbj0xLjAuMA%3D%3D&chkProductIds=1601622282201&chkProductIds_f=IDX1QElo4-YbnBCnax2qBgcv16jYXb00qqDc3dhXmajLJWm4Pbm682v1OS15V9X26ds7&mloca=main_en_search_list&tracelog=contactOrg",
    "tmlid": "8pctgRBMALMPdwR1n+Nd3TfSw9tgrwHa6wdkfYSa+s4=",
    "chatToken": "RWRIaHZYd0dEaGQxU2FpNitNWmRqVUR1eWNoakxXcHdvS2d6TzdWY3B4VGJqL0U2cFY5eHU4a1oxUTBaOWFFRFNaMzNzN283QnJNMlAraG5IeE9RcVhrSUJXS2NsUGJ3dFVYS3IvVUpGTzlLVEg5bjhlcEVxcUV5UUFwSHMzRU5jZGNrUlIwS2N1S20vRVAxRDl2UmlBPT0mdmVyc2lvbj0xLjAuMA=="
  },
  "supplier_flags": {
    "isRfqPushed": false
  },
  "metadata": {
    "id": "268548017",
    "url": "https://cn1551366828mvvx.en.alibaba.com/company_profile.html",
    "sourceUrl": "https://www.alibaba.com/search/page?SearchScene=suppliers&SearchText=air+purifier&from=pcHomeContent&page=1",
    "seedId": "f1f719868849",
    "seedType": "query",
    "seedValue": "air purifier",
    "scrapedTime": "2026-03-25T11:32:28Z",
    "fingerprint": "5063b91978617f79828a",
    "pageIndex": 1,
    "domain": "alibaba.com"
  }
}
```

## Field reference

### Product fields (`type = "product"`)

- **title** *(string, required)*: Product title shown in results.
- **imageUrl** *(string, optional)*: Primary image URL.
- **seedId** *(string, required)*: Identifier for the originating query seed.
- **seedKind** *(string, required)*: Record family for the seed, here `product`.
- **pricing.price** *(string, optional)*: Display price text.
- **pricing.priceNumeric** *(number, optional)*: Numeric price when available.
- **pricing.currency** *(string, optional)*: Currency symbol or code.
- **pricing.moq** *(string, optional)*: Minimum order quantity text.
- **product.productId** *(string, required)*: Product identifier.
- **product.productUrl** *(string, required)*: Canonical product URL.
- **product.title** *(string, required)*: Product title.
- **product.price** *(string, optional)*: Product price as displayed.
- **product.moq** *(string, optional)*: Product MOQ as displayed.
- **product.isNewAd** *(boolean, optional)*: Whether the listing is flagged as new advertising content.
- **product.halfTrust** *(boolean, optional)*: Trust-related indicator when provided.
- **product.tradeProduct** *(boolean, optional)*: Trade-product flag.
- **product.isP4p** *(boolean, optional)*: Sponsored placement flag when available.
- **product_supplier.companyName** *(string, optional)*: Supplier company name.
- **product_supplier.companyId** *(string, optional)*: Supplier company identifier.
- **product_supplier.goldSupplierIcon** *(string, optional)*: Supplier badge image URL.
- **product_supplier.goldSupplierYears** *(string, optional)*: Years shown for supplier membership.
- **product_supplier.reviewScore** *(string, optional)*: Supplier review score.
- **product_supplier.reviewCount** *(string, optional)*: Supplier review count.
- **product_supplier.chatToken** *(string, optional)*: Contact token when exposed in public data.
- **product_supplier.tmlid** *(string, optional)*: Supplier tracking/contact identifier.
- **product_supplier.supplierService** *(string, optional)*: Supplier service score.
- **product_supplier.shippingScore** *(string, optional)*: Shipping score.
- **product_supplier.productScore** *(string, optional)*: Product score.
- **product_supplier.displayStarLevel** *(string, optional)*: Display star level value.
- **product_supplier.supplierHomePage** *(string, optional)*: Supplier storefront URL.
- **product_supplier.supplierProfilePage** *(string, optional)*: Supplier profile URL.
- **product_supplier.supplierCountryCode** *(string, optional)*: Supplier country code.
- **product_media.multiImage** *(array[string], optional)*: Product image gallery URLs.
- **product_selling_points.pcLoopSellingPoints** *(array[object], optional)*: Selling points shown on desktop listing cards.
- **product_selling_points.loopSellingPoints** *(array[object], optional)*: Badge-style selling points.
- **product_selling_points.marketingInfo** *(array[object], optional)*: Promotional selling points.
- **product_selling_points.pvSellpointData** *(object, optional)*: Capability and performance highlights.
- **product_badges.badges** *(array, optional)*: Listing badges.
- **product_certifications.certifications** *(array[object], optional)*: Certification markers and icons.
- **product_ad.isShowAd** *(boolean, optional)*: Ad visibility flag.
- **product_tracking.traceCommonArgs** *(object, optional)*: Trace and ranking metadata.
- **product_tracking.eurl** *(string, optional)*: Tracking URL surfaced in the listing payload.
- **product_raw_offer** *(object, optional)*: Raw listing offer payload as collected.
- **enriched_product** *(object, optional)*: Detailed product-page payload including media, pricing ladders, logistics, and attributes.
- **enriched_seller** *(object, optional)*: Detailed seller and company profile payload.
- **enriched_review** *(object, optional)*: Review summary payload.
- **enriched_description** *(object, optional)*: Product description content, including text and images when available.
- **enriched_product_basic_properties** *(array[object], optional)*: Basic product attributes.
- **enriched_product_other_properties** *(array[object], optional)*: Additional product attributes.
- **enriched_product_key_industry_properties** *(array[object], optional)*: Key industry-specific attributes.
- **enriched_sku** *(object, optional)*: SKU attribute, option, and mapping data.
- **metadata.id** *(string, required)*: Stable Alibaba product identifier in raw output.
- **metadata.url** *(string, required)*: Canonical product URL in raw output.
- **metadata.sourceUrl** *(string, required)*: Search result page that produced the record.
- **metadata.seedId** *(string, required)*: Seed identifier.
- **metadata.seedType** *(string, required)*: Seed origin, such as `query`.
- **metadata.seedValue** *(string, required)*: Original