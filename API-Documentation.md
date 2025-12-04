API Documentation

## Purpose
This page documents the external API used by SipSmart AI. The app uses the Barcode Lookup to retrieve product details when a user scans a drink barcode. The API provides information such as drink name, brand, size, images, and descriptions.

---

## API Endpoint

SipSmart uses the following endpoint:

https://api.barcodelookup.com/v3/products?barcode=9780140157376&formatted=y&key=555jm6uhtd3xo4jxdbirneh79vu8n7

### Method  
`GET`

### Query Parameters
| Parameter | Description |
|----------|-------------|
| `barcode` | UPC/EAN code scanned by the camera |
| `formatted` | Whether the response is formatted (optional) |
| `key` | Your API key stored securely in FlutterFlow |

### Headers  
No special headers required unless you add them.

---

## Response Format

The API returns JSON with product information. Example:

```json
{
  "products": [
    {
      "title": "Modelo Especial Beer",
      "brand": "Modelo",
      "manufacturer": "Constellation Brands",
      "category": "Beer",
      "images": ["https://example.com/modelo.jpg"],
      "description": "A smooth pilsner-style lager with a crisp taste.",
      "size": "355 ml"
    }
  ]
}

## How SipSmart Uses This Data

When a drink is scanned, the app extracts:
- Title - drink name
- Brand
- Size (converted to mL)
- Description
- Category
- Image URL


## Authentication
SipSmart uses an API key stored in FlutterFlow

## Error Handling

SipSmart displays fallback options if:
- Barcode not found  
- API returns empty  
- User has no internet  
- API limit is reached  

The user can still enter drinks manually.
