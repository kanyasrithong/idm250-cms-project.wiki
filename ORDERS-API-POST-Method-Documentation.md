# ORDERS API POST Method Documentation

## Overview
The Orders API allows the Content Management System (CMS) to create new order records in the Warehouse Management System (WMS).

## Base URL

https://digmstudents.westphal.drexel.edu/~ks4264/idm250-cms-project/api/orders.php

## Authentication
All requests require an API key passed in the request header.

| Header     | Required | Description |
|------------|----------|-------------|
| X-API-KEY  | Yes      | API key for authentication. Value: `mkmwms` |

Requests without a valid API key will return a **401 Unauthorized** response.

---

## Response Format

All successful responses follow this format:

```json
{
  "success": true,
  "message": "...",
  "order_id": number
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

## POST /api/orders.php

### Create Order Record
Creates a new order record in the system.

---

## Required Body Parameters

| Field | Type | Description |
|------|------|-------------|
| order_number | string | Unique order reference number |
| ship_to_company | string | Destination company name |
| ship_to_street | string | Shipping street address |
| ship_to_city | string | Shipping city |
| ship_to_state | string | Shipping state |
| ship_to_zip | string | Shipping ZIP code |
| items | array | List of units included in the order |

---

## Items Array Structure

Each object inside `items` must contain:

| Field | Type | Description |
|------|------|-------------|
| unit_number | string | Unique unit identifier from WMS inventory |

---

## Example Request (PHP)

```php
$api_url = 'https://digmstudents.westphal.drexel.edu/~ks4264/idm250-cms-project/api/orders.php';

$order_data = [
    'order_number' => 'ORD-1001',
    'ship_to_company' => 'Acme Lumber',
    'ship_to_street' => '123 Wood St',
    'ship_to_city' => 'Philadelphia',
    'ship_to_state' => 'PA',
    'ship_to_zip' => '19104',
    'items' => [
        [
            'unit_number' => 'UNIT-1001'
        ]
    ]
];

$options = [
    'http' => [
        'method' => 'POST',
        'header' => "X-API-KEY: mkmwms\r\n" .
                    "Content-Type: application/json\r\n",
        'content' => json_encode($order_data)
    ]
];

$context  = stream_context_create($options);
$response = file_get_contents($api_url, false, $context);
$result   = json_decode($response, true);
```

---

## Response (201 Created)

```json
{
  "success": true,
  "message": "Order received successfully",
  "order_id": 123
}
```

---

## Error Response (400 Bad Request)

```json
{
  "error": "Bad request",
  "details": "Missing required order fields"
}
```

---

## Error Response (400 Bad Request – Missing Inventory Units)

```json
{
  "error": "Bad Request",
  "details": "Units not in WMS inventory: UNIT-1001, UNIT-1002"
}
```

---

## Error Response (409 Conflict)

```json
{
  "error": "Conflict",
  "details": "Order with this reference number already exists"
}
```

---

## Error Response (500 Server Error)

```json
{
  "error": "Server Error"
}
```

---

## Error Response (405 Method Not Allowed)

```json
{
  "error": "Method not allowed"
}
```