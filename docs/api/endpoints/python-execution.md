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

# **Python Execution API**

Execute a Python script within the SGX enclave over the sealed data pool. The script is fetched from GitHub and its SHA256 must match the hash committed on-chain when the DRT was created.

## Endpoint

```sh
POST /execute_python
```

## Headers

Content-Type: `application/json`

## Request Body

The redemption envelope from the [API Overview](../overview.md). There is no `payload` — the data is already sealed in the pool. Instead the code identity is named, and must match what the redemption transaction committed to:

```json
{
    "signed_transaction": "base64 of the signed legacy transaction",
    "github_url": "URL to the Python script on GitHub",
    "code_hash": "SHA256 of the script",
    "ephemeral_pubkey": "base58 Ed25519 public key",
    "ephemeral_signature": "base64 signature over the transaction signature"
}
```

The enclave downloads the script, hashes it, and refuses to run anything that does not match. The DRT is burned by the redemption either way, so publishing a stale hash costs the caller their token.

## Response

**Success Response:**

Status Code: `200 OK`

Content:

```json
{
    "result": {
        "Column_1": "computed_value1",
        "Column_2": "computed_value2"
    }
}
```

## Error Response

**In case of server issues:**

Status Code: `500 Internal Server Error`

Content:

```sh
"error": "Error message details"
```