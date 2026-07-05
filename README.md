[Alibaba Scraper](https://apify.com/saswave/alibaba-scraper?fpr=data)

## Alibaba Scraper – Fast & Advanced Alibaba Product Data Extractor

A powerful and reliable Alibaba scraper that extracts detailed product listings directly from any Alibaba search URL.
Collect complete product information including pricing, images, reviews, supplier details, badges, logistic information, and promotional data — all in structured, ready-to-use format.

Perfect for market research, price comparison, supplier sourcing, e-commerce analysis, and bulk procurement workflows.

## ⭐ What This Alibaba Scraper Extracts

The scraper collects a rich set of fields from Alibaba product results, including:

### 🛍️ Product Details

Product title

Main image & image gallery

Product ID and URL

Price & promotion price

MOQ (Minimum Order Quantity)

Review count & rating

Sold order counts

Badges, certifications & product labels

Shipping score & service score

### 🏷️ Marketing & Ranking Information

Top-rank labels (e.g., “#1 Best Seller”)

Promotion badges

180-day lowest price info

Logistics information (shipping time, guarantees, etc.)

### 🧑‍🏭 Supplier & Company Data

Supplier name

Company ID

Supplier profiles

Gold Supplier years

Trust indicators

Contact supplier URL

### 🔍 Miscellaneous Insights

Display star level

Discount percentage

Location (country code)

TrackInfo metadata

Whether the product is an ad or organic listing

## 🧠 Why Use This Alibaba Scraper?

- Extracts more fields than most Alibaba scrapers
- Outputs clean, structured JSON ready for analysis or automation
- Ideal for sourcing agents, e-com businesses & market research
- Supports all Alibaba search result URLs
- Easily export to CSV, JSON, Excel, or API

## 📥 How to Use

Provide one Alibaba search URLs.

The scraper crawls each search results page.

It extracts a comprehensive dataset for every visible listing.

Download or connect the data to your workflow (Zapier, Make, API, webhooks).

```
{
  "url":"",
  "max_page":0,
  "proxyConfiguration":{"useApifyProxy": true,"apifyProxyGroups": ["RESIDENTIAL"],"apifyProxyCountry": "US"}
}
```

## Ouput example

```
{
  "badges": [
    {
      "prefixIcons": [
        {
          "disableBorder": true,
          "url": "https://sc01.alicdn.com/kf/Hdbac61a2fce04421bb714a28e201ead6R.png"
        }
      ],
      "textBold": false
    }
  ],
  "certifications": [],
  "chatToken": "RWRIaHZYd0dEaGQxU2FpNitNWmRqZHlLZHVDU0pkWGlyNWZrZTF1WjBiUS9HMGNsMVA2YktVRWlraGUwVmVwd2Z0R3VQVjhBRmZZaHZDRjQwNjBOV1dYVUtZZDRzWkZpSEJlS0V0emRUZHpFNElWRHhZbE43K2k4ckNERmFDcVImdmVyc2lvbj0xLjAuMA==",
  "companyId": "239820049",
  "companyName": "Xiamen Tongsiyuan Trading Co., Ltd.",
  "contactSupplier": "//message.alibaba.com/msgsend/contact.htm?action=contact_action&appForm=s_en&chkProductIds=1600981574830&chkProductIds_f=IDX1es7knxhKGyur0SKpBrkzMR7OMxE1kbWugq2RvMO62WTj-u6zlfJOZEivstzk36TP&tracelog=contactOrg&mloca=main_en_search_list&chatToken=RWRIaHZYd0dEaGQxU2FpNitNWmRqZHlLZHVDU0pkWGlyNWZrZTF1WjBiUS9HMGNsMVA2YktVRWlraGUwVmVwd2Z0R3VQVjhBRmZZaHZDRjQwNjBOV1dYVUtZZDRzWkZpSEJlS0V0emRUZHh0bGZBVFVnSUdsbzZjS1JrRm1sL2smdmVyc2lvbj0xLjAuMA%3D%3D",
  "countryCode": "CN",
  "customGroup": "",
  "discount": "-11%",
  "displayStarLevel": "2",
  "eurl": "",
  "goldSupplierYears": "4 Ans",
  "halfTrust": true,
  "id": 1600981574830,
  "isNewAd": false,
  "isP4P": false,
  "isShowAd": false,
  "loopSellingPoints": [
    {
      "loopType": "promotion_lowest_price_180_days",
      "prefixIcons": [
        {
          "disableBorder": true,
          "intervalSpace": 1,
          "url": "https://sc01.alicdn.com/kf/He15f3630b6674cb697c45c43f49fc3752.png"
        }
      ],
      "text": "Prix inférieur à celui des produits similaires",
      "textBold": false,
      "textColor": "#F7421E"
    },
    {
      "loopType": "logistics",
      "prefixIcons": [
        {
          "disableBorder": true,
          "url": "https://gw.alicdn.com/imgextra/i2/O1CN01pZsS7S1RAZFleCw0N_!!6000000002071-2-tps-33-34.png"
        }
      ],
      "text": "Expédition en 5 jours",
      "textBold": false,
      "textColor": "#22891F"
    },
    {
      "loopType": "logistics",
      "prefixIcons": [
        {
          "disableBorder": true,
          "url": "https://gw.alicdn.com/imgextra/i2/O1CN01pZsS7S1RAZFleCw0N_!!6000000002071-2-tps-33-34.png"
        }
      ],
      "text": "Garantie de remboursement",
      "textBold": false,
      "textColor": "#22891F"
    },
    {
      "loopType": "top_rank",
      "prefixIcons": [
        {
          "disableBorder": true,
          "intervalSpace": 1,
          "url": "https://gw.alicdn.com/imgextra/i1/O1CN01pyA5Wp1sHtDbeiDOB_!!6000000005742-2-tps-33-35.png"
        }
      ],
      "text": "#1 des meilleures ventes dans Vestes pour hommes",
      "textBold": false,
      "textColor": "#AF795A"
    }
  ],
  "lyb": false,
  "mainImage": "https://s.alicdn.com/@sc04/kf/Hb656910c025d4f5a8a10518711b73effz.jpg_300x300.jpg",
  "moq": "Quantité min. : 1 pièce",
  "moqV2": "Quantité min. : 1 pièce",
  "multiImage": [
    "https://s.alicdn.com/@sc04/kf/Hb656910c025d4f5a8a10518711b73effz.jpg_300x300.jpg",
    "https://s.alicdn.com/@sc04/kf/H28de507f08334c3f9fd4424521dd9d99O.jpg_300x300.jpg",
    "https://s.alicdn.com/@sc04/kf/H1c2fb77e2b7946bda597a482595fd6edJ.jpg_300x300.jpg",
    "https://s.alicdn.com/@sc04/kf/H0e3d720b1e814d37815b2429fab034b5l.jpg_300x300.jpg",
    "https://s.alicdn.com/@sc04/kf/Hb2044675b61a43fc9e4757f25e2da2f6w.jpg_300x300.jpg",
    "https://s.alicdn.com/@sc04/kf/H47c090fcf24d4e4db0148557f774c7726.jpg_300x300.jpg"
  ],
  "pcLoopSellingPoints": [
    {
      "loopType": "promotion_lowest_price_180_days",
      "prefixIcons": [
        {
          "disableBorder": true,
          "intervalSpace": 1,
          "url": "https://sc01.alicdn.com/kf/He15f3630b6674cb697c45c43f49fc3752.png"
        }
      ],
      "text": "Prix inférieur à celui des produits similaires",
      "textBold": false,
      "textColor": "#F7421E"
    },
    {
      "loopType": "logistics",
      "prefixIcons": [
        {
          "disableBorder": true,
          "url": "https://gw.alicdn.com/imgextra/i2/O1CN01pZsS7S1RAZFleCw0N_!!6000000002071-2-tps-33-34.png"
        }
      ],
      "text": "Expédition en 5 jours",
      "textBold": false,
      "textColor": "#22891F"
    },
    {
      "loopType": "logistics",
      "prefixIcons": [
        {
          "disableBorder": true,
          "url": "https://gw.alicdn.com/imgextra/i2/O1CN01pZsS7S1RAZFleCw0N_!!6000000002071-2-tps-33-34.png"
        }
      ],
      "text": "Garantie de remboursement",
      "textBold": false,
      "textColor": "#22891F"
    },
    {
      "loopType": "top_rank",
      "prefixIcons": [
        {
          "disableBorder": true,
          "intervalSpace": 1,
          "url": "https://gw.alicdn.com/imgextra/i1/O1CN01pyA5Wp1sHtDbeiDOB_!!6000000005742-2-tps-33-35.png"
        }
      ],
      "text": "#1 des meilleures ventes dans Vestes pour hommes",
      "textBold": false,
      "textColor": "#AF795A"
    }
  ],
  "price": "9,40 $US",
  "productId": "1600981574830",
  "productScore": "4.3",
  "productUrl": "//www.alibaba.com/product-detail/RNSHANGER-Autumn-Casual-Solid-Fashion-Slim_1600981574830.html?selectedCarrierCode=SEMI_MANAGED_STANDARD%40%40STANDARD&priceId=776004479e444c9f916a980023d3b35c",
  "promotionIcon": "https://s.alicdn.com/@img/imgextra/i1/O1CN01FN0HTW1XwYWfDM0iS_!!6000000002988-2-tps-207-84.png",
  "promotionPrice": "8,37 $US",
  "rankScoreInfo": "",
  "reviewCount": "295",
  "reviewScore": "4.4",
  "shippingScore": "4.5",
  "soldOrder": "37 vendus",
  "supplierHomeHref": "//cn1520239894ffby.en.alibaba.com/fr_FR/",
  "supplierHref": "//cn1520239894ffby.en.alibaba.com/fr_FR/company_profile.html",
  "supplierService": "4.4",
  "supplierServiceScore": "4.4",
  "title": "RNSHANGER Automne Casual Solide Mode Slim Bomber Veste Taille M-6XL Hommes Pardessus Nouvelle Arrivée Baseball Vestes Hommes Veste",
  "tmlid": "8pctgRBMALPjR67eCMik/Cugt9E5/2XW6wdkfYSa+s4=",
  "trackInfo": "pageid:a3ecc5754e454f5aa19f0741d3b3cdb4@@core_properties:@@item_type:topid@@skuIntentionTag:0@@originalFileName:Hb656910c025d4f5a8a10518711b73effz.jpg@@skuImgReplace:false@@queryFirstCateId:3@@pc_actionstate:Hb656910c025d4f5a8a10518711b73effz.jpg%2C601_0000_0101%5E127734135**V3%2C%3A%3Afalse%2C%2Cnull%2C0.0_0.0_0.0_0.0_0.0_0.0%2CEMPTY%2C@@pid:601_0000_0101@@product_id:1600981574830@@page_number:1@@rlt_rank:0@@brand_abs_pos:48@@product_type:topid@@company_id:239820049@@p4pid:ebb7488db4904381bfb79e9c5f61cde6@@country_id:US@@is_live:false@@prod_image_show:null@@cate_ext_mode:18@@cate_ext_id:127734135@@FPPosChangeIndicator:1@@dynamic_tag:pidgroup=pc;testgroup=comp;testgroupFp=newpro@@searchType:multilang_main_search_product_keyword@@openSceneId:18@@isPay:0@@language:fr@@oriKeyWord:Men%27s+Jackets@@isMl:true@@langident:en@@mlType:aib@@null@@adMaterialsId:Hb656910c025d4f5a8a10518711b73effz.jpg@@adMaterialsSource:posting@@adCreativeId:@@adgroupId:null@@videoType:@@imageCreativeType:EMPTY@@",
  "tradeProduct": true
}
```

## 🧩 Use Cases

E-commerce product research

Supplier scouting & sourcing

Pricing intelligence

Competitor analysis

Market & trend monitoring

Dropshipping and private-label research

Identifying high-rating, high-demand products

## ▶️ Start Scraping Alibaba Today

Extract thousands of product listings, supplier details, and pricing insights from Alibaba instantly.

## 🛟 SUPPORT

Share your runs with the developer team and create issues on error to help us improve actor quality.

You might discover edge case we didn't test yet

We stay available anytime