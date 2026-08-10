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

# **Overview**

The MVP provides a REST API for interacting with the SGX enclave and performing secure data operations. All endpoints are served over HTTPS and support remote attestation (RA-TLS).

## Base URL

```
https://127.0.0.1:8080
```

The enclave binds `127.0.0.1:8080`. Under Docker the same port is published on the host through a `socat` bridge — see the [Docker Deployment Guide](../installation/docker-deployment.md).

## Authorisation

There is no API key. Authorisation is on-chain: every endpoint except `/health` requires a **redemption envelope** proving that the caller burned a Digital Right Token for this exact operation.

The envelope carries the caller's own signed Solana transaction. The enclave verifies that signature itself, and separately asks the [oracle](../deployment/keys-and-secrets.md) to confirm the transaction is finalised and to report the event it emitted. The oracle's reply is a compact JWS checked against an Ed25519 public key measured into MRENCLAVE, so a compromised oracle cannot forge authorisation, and the operation's memo commitment is covered by the wallet's own signature, so it cannot substitute a payload or a program either.

Requests that cannot be verified are rejected. Each redemption is single-use — a replay ledger in sealed state rejects the second attempt.

The envelope is identical across endpoints:

| Field | Required | Meaning |
|-------|----------|---------|
| `signed_transaction` | always | Base64 of the serialized, signed legacy transaction |
| `ephemeral_pubkey` | always | Base58 Ed25519 key committed in the memo |
| `ephemeral_signature` | always | Proof of possession over the transaction signature |
| `payload` | append operations | The JSON document as a string, hashed byte-for-byte |
| `github_url` | compute operations | Code identity committed on-chain |
| `code_hash` | compute operations | SHA256 of that code, committed on-chain |

`payload` is a *string*, not an object: it is hashed exactly as sent, so any re-serialisation between signing and sending breaks the match.

## Transport

All endpoints are served over HTTPS using RA-TLS. The certificate embeds an SGX quote, so a client can verify what it is talking to during the handshake instead of trusting the endpoint. See the [Attestation Client Setup](../attestation/client-setup.md).

## Response Format

Responses are JSON, with the exception of `/health`, which returns plain text.

```json
{
    "result": {}, // Success response data
    "error": ""   // Error message if applicable
}
```

## Common HTTP Status Codes

* `200 OK`: Request successful
* `400 Bad Request`: Invalid request parameters, or the redemption could not be verified
* `500 Internal Server Error`: Server-side error

## API Endpoints

| Endpoint         | Method | Envelope | Description                |
|------------------|--------|----------|----------------------------|
| `/health`        | GET    | no       | Health check endpoint      |
| `/create_data_pool` | POST | yes    | Create a new data pool     |
| `/append_data`   | POST   | yes      | Append data to existing pool |
| `/execute_python`| POST   | yes      | Execute Python script      |
| `/execute_wasm`  | POST   | yes      | Execute WASM binary        |
| `/view_data`     | GET    | no       | Debug only; slated for removal |