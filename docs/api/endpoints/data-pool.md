<!--
Nautilus Trusted Compute  
Copyright (C) 2025 Nautilus  

This program is free software: you can redistribute it and/or modify  
it under the terms of the GNU Affero General Public License as published  
by the Free Software Foundation, either version 3 of the License, or  
(at your option) any later version.  

This program is distributed in the hope that it will be useful,  
but WITHOUT ANY WARRANTY; without even the implied warranty of  
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the  
GNU Affero General Public License for more details.  

You should have received a copy of the GNU Affero General Public License  
along with this program. If not, see <https://www.gnu.org/licenses/>.  
-->

# **Data Pool APIs**

The Data Pool APIs allow you to create and manage data pools within the SGX enclave.

Both endpoints take the redemption envelope described in the [API Overview](../overview.md) — the data itself travels in `payload` as a JSON *string*, hashed byte-for-byte against the commitment in the redemption transaction's memo.

## Create Data Pool

Creates a new data pool, authorised by an on-chain pool creation.

### Endpoint

```sh
POST /create_data_pool
```

### Headers

Content-Type: `application/json`

### Request Body

```json
{
    "signed_transaction": "base64 of the signed legacy transaction",
    "payload": "{\"Column_1\":[\"value1\",\"value2\"],\"Column_2\":[\"valueA\",\"valueB\"]}",
    "ephemeral_pubkey": "base58 Ed25519 public key",
    "ephemeral_signature": "base64 signature over the transaction signature"
}
```

!!! warning "`payload` is hashed exactly as sent"
    Serialize the JSON once, commit its hash on chain, and send those same bytes. Re-serializing in between — different key order, different whitespace — changes the hash and the enclave rejects the request.

### Response

**Success Response:**

Status Code: `200 OK`

Content:

```sh
Data sealed and saved successfully
```

### Error Response

**In case of server issues:**

Status Code: `500 Internal Server Error`

Content:

```sh
"error": "Error message details"
```

---

## Append Data Pool

Appends new data to an existing data pool, authorised by redeeming an append DRT. The redemption is single-use.

### Endpoint

```sh
POST /append_data
```

### Headers

Content-Type: `application/json`

### Request Body

```json
{
    "signed_transaction": "base64 of the signed legacy transaction",
    "payload": "{\"Column_1\":[\"new_value1\"],\"Column_2\":[\"new_valueA\"]}",
    "ephemeral_pubkey": "base58 Ed25519 public key",
    "ephemeral_signature": "base64 signature over the transaction signature"
}
```

### Response

**Success Response:**

Status Code: `200 OK`

Content:

```sh
Data merged, sealed, and saved successfully
```

### Error Response

**In case of server issues:**

Status Code: `500 Internal Server Error`

Content:

```sh
"error": "Error message details"
```