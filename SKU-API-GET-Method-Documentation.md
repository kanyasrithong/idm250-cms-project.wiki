# SKU API GET Method Documentation

## Overview
The SKU API allows the Content Management System (CMS) to retrieve SKU records from the Warehouse Management System (WMS).

## Base URL

https://digmstudents.westphal.drexel.edu/~ks4264/idm250-cms-project/api/skus.php 

## Authentication
All requests require an API key passed in the request header.
Requests without a valid API key will return a 401 Unauthorized response.

| Header     | Required | Description              |
|------------|----------|--------------------------|
| X-API-KEY  | Yes      | API key for authentication. Value: `mkmwms` |

---

## Response Format

All successful responses follow this format:

```json
{
  "success": true,
  "data": {...}
}
```

Errors follow this format:

```json
{
  "error": "Error message",
  "message": "Additional details"
}
```

---

## GET /api/skus.php
### Get All SKUs
Retrieves all SKUs in the system.

### Example Request (PHP)
```php
$api_url = 'https://digmstudents.westphal.drexel.edu/~ks4264/idm250-cms-project/api/skus.php';

$options = [
    'http' => [
        'method' => 'GET',
        'header' => "X-API-KEY: mkmwms\r\n" .
                    "Content-Type: application/json\r\n"
    ]
];

$context  = stream_context_create($options);
$response = file_get_contents($api_url, false, $context);
$result   = json_decode($response, true);
```

### Response (201 Created)
Returns a list of all SKU records in the system.
```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "ficha": 724,
      "sku": "1720813-0132",
      "description": "MDF ST LX C2-- 2465X1245X05.7MM P/EF/132",
      "uom_primary": "BUNDLE",
      "piece_count": 250,
      "length_inches": 96,
      "width_inches": 39,
      "height_inches": 29.65,
      "weight_lbs": 3945.22
    },
    {
      "id": 2,
      "ficha": 987,
      "sku": "1720814-0248",
      "description": "PINE CLR VG 2X4X8FT KD SELECT",
      "uom_primary": "BUNDLE",
      "piece_count": 200,
      "length_inches": 96,
      "width_inches": 42,
      "height_inches": 36.00,
      "weight_lbs": 2850.50
    },
    {
      "id": 3,
      "ficha": 337,
      "sku": "1720815-0156",
      "description": "OAK RED FAS 4/4 RGH KD 8-12FT",
      "uom_primary": "PALLET",
      "piece_count": 150,
      "length_inches": 120,
      "width_inches": 48,
      "height_inches": 42.00,
      "weight_lbs": 4125.75
    }
  ]
}
```

## GET /api/skus.php/{id}
The SKU ID is appended to the endpoint path.
Example: https://digmstudents.westphal.drexel.edu/~ks4264/idm250-cms-project/api/skus.php/1
### Get Single SKU
Retrieves one SKU by its ID.
```php
$response = file_get_contents(
    'https://digmstudents.westphal.drexel.edu/~ks4264/idm250-cms-project/api/skus.php/1',
    false,
    $context
);
```

### Response (200 OK)
```json
{
  "success": true,
  "data": {
    "id": 1,
    "ficha": 724,
    "sku": "1720813-0132",
    "description": "MDF ST LX C2-- 2465X1245X05.7MM P/EF/132",
    "uom_primary": "BUNDLE",
    "piece_count": 250,
    "length_inches": 96,
    "width_inches": 39,
    "height_inches": 29.65,
    "weight_lbs": 3945.22
  }
}
```

### Error Response (404 Not Found)
```json
{
  "error": "Product not found",
  "message": "Number of available SKUs: {count}"
}
```