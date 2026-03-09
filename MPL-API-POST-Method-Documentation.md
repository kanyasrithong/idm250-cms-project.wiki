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

### SKU Details Structure

If the provided SKU does not already exist in the WMS, the `sku_details` object must be included to automatically create the SKU.

The object must include the following fields (matching the SKU table columns except `id`):

| Field | Type | Description |
|------|------|-------------|
| ficha | string | Internal product reference number |
| sku | string | SKU code |
| description | string | Product description |
| uom_primary | string | Unit of measure (`PALLET` or `BUNDLE`) |
| piece_count | integer | Number of pieces in the unit |
| length_inches | number | Length in inches |
| width_inches | number | Width in inches |
| height_inches | number | Height in inches |
| weight_lbs | number | Weight in pounds |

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

### Example Request With New SKU Creation (PHP)

If the SKU does not already exist in the WMS, the request must include `sku_details`.

```php
$mpl_data = [
    'reference_number' => 'MPL-1002',
    'trailer_number' => 'TR-446',
    'expected_arrival' => '2026-03-02',
    'items' => [
        [
            'unit_number' => 'UNIT-2001',
            'sku' => '1720816-0199',
            'quantity_shipped' => 75,
            'sku_details' => [
                'ficha' => 555,
                'sku' => '1720816-0199',
                'description' => 'MAPLE HARDWOOD KD 8FT',
                'uom_primary' => 'BUNDLE',
                'piece_count' => 180,
                'length_inches' => 96,
                'width_inches' => 40,
                'height_inches' => 30,
                'weight_lbs' => 3600
            ]
        ]
    ]
];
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