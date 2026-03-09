# MPL API POST Method Documentation

## Overview
The MPL API allows the Content Management System (CMS) to create new MPL records in the Warehouse Management System (WMS).

## Base URL

https://digmstudents.westphal.drexel.edu/~ks4264/idm250-cms-project/api/mpls.php 

## Authentication
All requests require an API key passed in the request header.

| Header     | Required | Description              |
|------------|----------|--------------------------|
| X-API-KEY  | Yes      | API key for authentication. Value: `mkmwms` |

Requests without a valid API key will return a 401 Unauthorized response.

---

## Response Format

All successful responses follow this format:

```json
{
  "success": true,
  "message": "...",
  "mpl_id": number
}
```

Errors follow this format:

```json
{
  "error": "Error message",
  "details": "Additional details"
}
```

---

## POST /api/mpls.php
### Create MPL Record
Creates a new MPL record in the system.

### Required Body Parameters

| Field              | Type    | Description |
|-------------------|---------|------------|
| reference_number  | string  | Unique MPL reference number |
| trailer_number    | string  | Trailer identifier |
| expected_arrival  | string  | Expected arrival date (YYYY-MM-DD) |
| items             | array   | List of items included in the MPL |

### Items Array Structure

Each object inside `items` must contain:

| Field | Type | Description |
|------|------|------|
| unit_number | string | Unique unit identifier |
| sku | string | SKU code |
| quantity_shipped | integer | Quantity contained in the unit |
| sku_details | object | Full SKU details (required only if the SKU does not already exist in WMS) |

### Example Request (PHP)
```php
$api_url = 'https://digmstudents.westphal.drexel.edu/~ks4264/idm250-cms-project/api/mpls.php';

$mpl_data = [
    'reference_number' => 'MPL-1001',
    'trailer_number' => 'TR-445',
    'expected_arrival' => '2026-03-01',
    'items' => [
        [
            'unit_number' => 'UNIT-1001',
            'sku' => '1720813-0132',
            'quantity_shipped' => 50
        ]
    ]
];

$options = [
    'http' => [
        'method' => 'POST',
        'header' => "X-API-KEY: mkmwms\r\n" .
                    "Content-Type: application/json\r\n",
        'content' => json_encode($mpl_data)
    ]
];

$context  = stream_context_create($options);
$response = file_get_contents($api_url, false, $context);
$result   = json_decode($response, true);
```

### Response (201 Created)
```json
{
  "success": true,
  "message": "MPL received successfully",
  "mpl_id": 123
}
```

### Error Response (400 Bad Request)
```json
{
  "error": "Bad request",
  "details": "Missing required MPL fields"
}
```

### Error Response (400 Bad Request – Missing SKU Details)
```json
{
  "error": "Bad Request",
  "details": "Missing SKUs in WMS: SKU1, SKU2. Provide full SKU details to auto-create."
}
```

### Error Response (409 Conflict)
```json
{
  "error": "Conflict",
  "details": "MPL with this reference number already exists"
}
```

### Error Response (500 Server Error)
```json
{
  "error": "Server Error"
}
```

### Error Response (405 Method Not Allowed)
```json
{
  "error": "Method not allowed"
}
```