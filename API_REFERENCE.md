# Etsy API Reference

## Overview
The Etsy API provides a way for users to interact programmatically with Etsy's extensive data.

## Authentication
Before using the API, you need to authenticate. This is done via OAuth.

### Getting Started
1. **Create an Etsy account**.
2. **Register your application** in the Etsy Developer portal.
3. **Obtain API keys**.

## Endpoint Reference

### 1. Get Shop Information
- **Endpoint:** `GET /shops/:shop_id`
- **Description:** Retrieves shop information for a given shop ID.
- **Parameters:**
  - `shop_id` (required): The ID of the shop you want to retrieve.
- **Response Example:**
  ```json
  {
      "shop_id": 12345,
      "shop_name": "My Etsy Shop",
      "currency_code": "USD",
      "creation_tsz": "2012-05-01T14:56:45Z"
  }
  ```

### 2. List Listings in a Shop
- **Endpoint:** `GET /shops/:shop_id/listings"
- **Description:** Retrieves a list of all listings in a specified shop.
- **Parameters:**
  - `shop_id` (required): The ID of the shop.
  - `limit` (optional): Limit the number of results returned.
- **Response Example:**
  ```json
  [
      {
          "listing_id": 98765,
          "title": "Handmade Necklace",
          "price": "25.00",
          "currency_code": "USD"
      }
  ]
  ```

### 3. Get Shop Policies
- **Endpoint:** `GET /shops/:shop_id/policies`
- **Description:** Obtains the shop policies for a particular shop.
- **Response Example:**
  ```json
  {
      "return_policy": "Full refunds accepted for 30 days.",
      "shipping_policy": "Ships to U.S. only."
  }
  ```

## Rate Limits
- The API imposes rate limits. Make sure to check the response headers to comply with these limits.

## Error Handling
- All errors are represented as JSON objects. Ensure to handle various error responses appropriately.

### Common Error Responses
- 400 Bad Request: The request was invalid.
- 404 Not Found: The requested resource was not found.
- 401 Unauthorized: Authentication failed.

## Conclusion
This documentation provides a reference on how to interact with the Etsy API effectively. For additional information, visit the [Etsy Developer Portal](https://developers.etsy.com).