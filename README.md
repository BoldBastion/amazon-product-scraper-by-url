[Amazon Product Scraper By URL](https://apify.com/scrapingshark/amazon-product-scraper-by-url?fpr=data)

# 🛒 Amazon Product Scraper (By URL)

Easily extract rich and structured data from **Amazon product page** by providing the product URL(s).

This actor scrapes essential product information including **title, pricing, seller, brand, availability, images, and much more**

ready for use in your apps, analytics dashboards, or competitor monitoring workflows.

---

## 🚀 What This Actor Does

The **Amazon Product Scraper (By URL)** is designed to fetch **comprehensive and structured product data**

from the given Amazon product urls (supports multiple marketplaces like `.in`, `.com`, etc.).

Whether you're building an Amazon price tracker, market research tool, dropshipping platform,

or just need to analyze products in bulk - This actor will deliver consistent, accurate results.

---

## 🔍 Features

- ✅ Extracts **title**, **brand**, **description**, and **features**
- 💲 Grabs **initial price**, **final price**, **currency**, and **discount**
- 🛒 Fetches **availability**, **delivery info**, and **seller name**
- 🌟 Includes **rating**, **number of reviews**, **ASIN**, and **answered questions**
- 🖼️ Provides **all product images** and **videos** links (if available)
- 🧾 Captures **product specifications**, **categories**, and **model numbers**
- 🌐 Works with Amazon domains like `.com`, `.in`, `.co.uk`, etc.

---

## 🧾 Sample Output

Here's a sample of the structured data you get:

```
{
    "title": "AMD RYZEN 7 9800X3D 8-Core, 16-Thread Desktop Processor",
    "sellerName": "Amazon.com",
    "brand": "AMD",
    "description": "About this item The world’s fastest gaming processor, built on AMD ‘Zen5’ technology and Next Gen 3D V-Cache. 8 cores and 16 threads, delivering +~16% IPC uplift and great power efficiency 96MB L3 cache with better thermal performance vs. previous gen and allowing higher clock speeds, up to 5.2GHz Drop-in ready for proven Socket AM5 infrastructure Cooler not included › See more product details",
    "currency": "USD",
    "reviewsCount": 1951,
    "categories": [
      "Electronics",
      "Computers & Accessories",
      "Computer Components",
      "Internal Components",
      "CPU Processors"
    ],
    "parentAsin": "B0F7CBCHXM",
    "asin": "B0DKFMSMYK",
    "buyboxSeller": "Amazon.com",
    "numberOfSellers": 1,
    "rootBsRank": null,
    "answeredQuestions": 0,
    "domain": "https://www.amazon.com/",
    "imagesCount": 3,
    "url": "https://www.amazon.com/AMD-9800X3D-16-Thread-Desktop-Processor/dp/B0DKFMSMYK?th=1&psc=1&language=en_US&currency=USD",
    "videoCount": 6,
    "imageUrl": "https://m.media-amazon.com/images/I/71aHvYUgX1L._AC_SL1500_.jpg",
    "rating": 4.7,
    "sellerId": "ATVPDKIKX0DER",
    "modelNumber": "Ryzen 7",
    "department": "Electronics",
    "plusContent": false,
    "video": true,
    "finalPriceHigh": null,
    "variations": [
      {
        "name": "Processor",
        "asin": "B0DKFMSMYK",
        "price": null,
        "currency": "USD",
        "unitPrice": null,
        "image": null,
        "color": null,
        "size": null
      }
    ],
    "features": [
      "The world’s fastest gaming processor, built on AMD ‘Zen5’ technology and Next Gen 3D V-Cache.",
      "8 cores and 16 threads, delivering +~16% IPC uplift and great power efficiency",
      "96MB L3 cache with better thermal performance vs. previous gen and allowing higher clock speeds, up to 5.2GHz",
      "Drop-in ready for proven Socket AM5 infrastructure",
      "Cooler not included"
    ],
    "buyboxPrices": {
      "unitPrice": null
    },
    "boughtPastMonth": 8000,
    "isAvailable": false,
    "rootBsCategory": null,
    "bsCategory": null,
    "bsRank": null,
    "badge": "Amazon's  Choice",
    "subcategoryRank": null,
    "amazonChoice": true,
    "images": [
      "https://m.media-amazon.com/images/I/71aHvYUgX1L._AC_SL1500_.jpg",
      "https://m.media-amazon.com/images/I/715fCWT5GgL._AC_SL1500_.jpg",
      "https://m.media-amazon.com/images/I/51hqa6lM54L._AC_SL1500_.jpg"
    ],
    "productDetails": [
      {
        "type": "Brand",
        "value": "AMD"
      },
      {
        "type": "CPU Manufacturer",
        "value": "AMD"
      },
      {
        "type": "CPU Model",
        "value": "Ryzen 7"
      },
      {
        "type": "CPU Speed",
        "value": "4.7 GHz"
      },
      {
        "type": "CPU Socket",
        "value": "Socket AM5"
      }
    ],
    "pricesBreakdown": {
      "typicalPrice": null,
      "listPrice": null,
      "dealType": null
    },
    "countryOfOrigin": null,
    "fromTheBrand": null,
    "productDescription": null,
    "sellerUrl": "https://www.amazon.com/sp?ie=UTF8&seller=ATVPDKIKX0DER&asin=B0DKFMSMYK",
    "sustainabilityFeatures": null,
    "climatePledgeFriendly": false,
    "videos": [
      "https://www.amazon.com/vdp/05b85d92b53646708cb2997d41869aee",
      "https://www.amazon.com/vdp/07a1147196044d87882ddacbc112b03e",
      "https://www.amazon.com/vdp/0fa2d80d3c7542bcbf5f7922752c57eb",
      "https://www.amazon.com/vdp/09d1a35ec85649298451e7f53dd6ce60",
      "https://www.amazon.com/vdp/07f5a9ab565240b299c842cc7341e5cc",
      "https://www.amazon.com/vdp/0eb35d934b8e4727847eb1134d07f398"
    ],
    "otherSellersPrices": [
      {
        "price": 479.99,
        "pricePerUnit": null,
        "unit": null,
        "delivery": "FREE delivery August 4 - 21. Or fastest delivery August 4 - 18",
        "sellerName": "Platinum Micro, Inc.",
        "sellerUrl": "https://www.amazon.com/gp/aag/main?ie=UTF8&seller=A23NVCSO4PYH3S&isAmazonFulfilled=1&asin=B0DKFMSMYK&ref_=olp_merch_name_51",
        "sellerRating": 4.5,
        "shipsFrom": "Amazon.com",
        "numOfRatings": 62625
      },
      {
        "price": 532.53,
        "pricePerUnit": null,
        "unit": null,
        "delivery": "$12.72 delivery July 28 - 29. Details. Or fastest delivery Wednesday, July 23. Details",
        "sellerName": "Galaxy Tech Shop (S/N Recorded)✅",
        "sellerUrl": "https://www.amazon.com/gp/aag/main?ie=UTF8&seller=AHJZ1A60LWT6M&isAmazonFulfilled=0&asin=B0DKFMSMYK&ref_=olp_merch_name_52",
        "sellerRating": 4,
        "shipsFrom": "Galaxy Tech Shop (S/N Recorded)✅",
        "numOfRatings": 368
      },
      {
        "price": 556.74,
        "pricePerUnit": null,
        "unit": null,
        "delivery": "FREE delivery July 30 - August 1. Details. Or fastest delivery Wednesday, July 23. Details",
        "sellerName": "Altius Tech",
        "sellerUrl": "https://www.amazon.com/gp/aag/main?ie=UTF8&seller=A21DG895G6QGEV&isAmazonFulfilled=0&asin=B0DKFMSMYK&ref_=olp_merch_name_53",
        "sellerRating": 3.5,
        "shipsFrom": "Altius Tech",
        "numOfRatings": 117
      }
    ],
    "downloadableVideos": [
      "https://m.media-amazon.com/images/S/vse-vms-transcoding-artifact-us-east-1-prod/d33a899c-13bc-42f1-ae3d-53d9c47c19c7/default.vertical.jobtemplate.hls.m3u8",
      "https://m.media-amazon.com/images/S/vse-vms-transcoding-artifact-us-east-1-prod/93c23283-8866-406c-a92c-983c0da9bafa/default.jobtemplate.hls.m3u8",
      "https://m.media-amazon.com/images/S/vse-vms-transcoding-artifact-us-east-1-prod/671acc18-9888-4b99-b50b-c0e21686336e/default.jobtemplate.hls.m3u8",
      "https://m.media-amazon.com/images/S/vse-vms-transcoding-artifact-us-east-1-prod/c79fbf04-35b9-49b7-8781-b9a78f78c660/default.jobtemplate.hls.m3u8",
      "https://m.media-amazon.com/images/S/vse-vms-transcoding-artifact-us-east-1-prod/f66848fd-a869-4812-9055-b094095c9132/default.jobtemplate.hls.m3u8",
      "https://m.media-amazon.com/images/S/vse-vms-transcoding-artifact-us-east-1-prod/3faa24c9-03b3-41f5-b788-f63e8c25c006/default.jobtemplate.hls.m3u8"
    ],
    "editorialReviews": null,
    "aboutTheAuthor": null,
    "zipcode": "37217",
    "sponsered": false,
    "storeUrl": "https://www.amazon.com/stores/AdvancedMicroDevices/page/8D05F933-0F55-46A5-A940-3711A335A383?lp_asin=B0DKFMSMYK&ref_=ast_bln&store_ref=bl_ast_dp_brandLogo_sto",
    "shipsFrom": "Amazon.com",
    "customersSay": {
      "text": null,
      "keywords": {
        "positive": null,
        "negative": null,
        "mixed": null
      }
    },
    "maxQuantityAvailable": 4,
    "variationsValues": [
      {
        "variantName": "Style",
        "values": [
          "Processor"
        ]
      }
    ],
    "returnPolicy": "30-day refund/replacement",
    "inactiveBuyBox": {
      "price": null
    }
  }
```

## 📬 Contact Us

Need additional features or help to solve your specific scraping problem?

📧 **[scrapingshark@gmail.com](mailto:scrapingshark@gmail.com)**