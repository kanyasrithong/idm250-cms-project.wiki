# SKU API GET Method Documentation

## Overview
The SKU API allows clients to retrieve SKU records from the Warehouse Management System (WMS).

## Base URL

https://digmstudents.westphal.drexel.edu/~ks4264/idm250-cms-project/api/skus.php 

## Authentication
All requests require an API key passed in the request header.

| Header     | Required | Description              |
|------------|----------|--------------------------|
| X-API-KEY  | Yes      | API key for authentication |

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
        'header' => "X-API-KEY: your-api-key\r\n" .
                    "Content-Type: application/json\r\n"
    ]
];

$context  = stream_context_create($options);
$response = file_get_contents($api_url, false, $context);
$result   = json_decode($response, true);
```

### Response (200 OK)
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
    }
  ]
}
```