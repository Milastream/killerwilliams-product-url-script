[Killerwilliams Product URL Script](https://apify.com/hello.datawizards/killerwilliams-product-url-script?fpr=data)

---

# 🏡 Killerwilliams Product URL Script — Apify Actor

### High-Performance Real Estate Listing Scraper for Keller Williams Property URLs

The **Killerwilliams Product URL Script** is a powerful and SEO-optimized Apify Actor built to scrape **Keller Williams property listing URLs** and return rich, structured real-estate metadata. Designed for speed, reliability, and enterprise-grade accuracy, this actor is ideal for developers, data analysts, real-estate platforms, investment tools, and automation workflows.

Whether you're gathering listing insights, analyzing market trends, or building real-estate lead-generation systems, this scraper delivers clean, consistent, and high-value property data — all in JSON format.

---

## 🚀 Key Features

- ✔️ Scrapes **Keller Williams property URLs** with precision
- ✔️ Extracts full structured real-estate metadata
- ✔️ Supports **Apify Residential Proxy** for maximum stability
- ✔️ Automatically resolves listing details, media, pricing, property facts & more
- ✔️ Returns **image arrays** containing high-resolution listing photos
- ✔️ Perfect for automations, pipelines, and real-estate intelligence tools

---

## 🛠️ Input Configuration

Configure your actor input as follows:

```
{
    "proxyConfiguration": {
        "useApifyProxy": true,
        "apifyProxyGroups": [
            "RESIDENTIAL"
        ]
    }
}
```

This ensures stable, low-block scraping performance when accessing Keller Williams pages.

---

## 📤 Output Example

The actor returns a **clean JSON array** with detailed listing information like:

```
[
  {
    "url": "https://kw.com/property/51-Delta-Drive-Windham-ME-04062/1924328476800128",
    "source": "Keller Williams",
    "listing_id": "1924328476800128",
    "title": "51 Delta Drive, Windham, ME 04062 | Keller Williams",
    "property_type": "Single Family Residence",
    "price": "925000.0 USD",
    "bedrooms": "5 Beds",
    "bathrooms": "4 Baths",
    "square_footage": "sq ft",
    "year_built": "2017",
    "street_address": "51 Delta Drive",
    "city": "Windham",
    "state": "ME",
    "zip_code": "04062",
    "parking_spaces": "No",
    "HOA_fees": "0 USD",
    "property_tax": "0 USD",
    "image_urls": [ ... 60+ high-resolution images ... ]
  }
]
```

---

## 📚 What Data You Get

This actor extracts comprehensive property details, including:

### 🔹 Listing Identity

- Listing ID
- Source website
- Canonical URL
- Page title

### 🔹 Property Information

- Property type
- Year built
- Bedrooms & bathrooms
- Square footage
- Lot characteristics
- Parking availability
- HOA fees
- Property taxes

### 🔹 Location Details

- Full address
- City
- State
- ZIP code

### 🔹 Pricing

- Current price (numeric + currency)

### 🔹 Media

- Array of **all available images** (full resolution)

---

## 🧩 Use Cases

- 🏘️ Real-estate market intelligence
- 🏗️ Property investment platforms
- 📊 Automated data pipelines
- 🔍 Lead scoring & CRM enrichment
- 🌐 SEO-optimized real-estate content generation
- 📦 Data warehousing for analytics

---

## ⚙️ How It Works

1. Actor fetches the Keller Williams page via Apify proxy
2. Extracts structured listing metadata
3. Collects all image URLs
4. Normalizes and formats the output
5. Returns a clean JSON object ready for processing

---

## 🔒 Notes

- Always enable **Residential proxies** to avoid blocking
- This actor is optimized for **single listing URLs**
- Bulk URL scraping is supported via dataset linking or key-value store batching

---

## 🏁 Start Scraping Keller Williams Property URLs Now

Unlock accurate, complete, real-estate listing data from Keller Williams with a fast, reliable, and automation-friendly Apify Actor.