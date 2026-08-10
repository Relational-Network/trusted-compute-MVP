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

# **Documentation**

The project runs analysis over pooled data inside an Intel SGX enclave, where the right to run that analysis is granted on-chain rather than by whoever operates the enclave.

## Overview

A request passes through three components:

1. **Solana program (`drt-manager`)** — data pools and their Digital Right Tokens (DRTs) live on devnet. Redeeming a DRT burns it and emits the event that authorises exactly one operation: appending data, or running a specific Python or WebAssembly computation.
2. **Oracle** — a stateless service that reads the finalised transaction and returns a signed (Ed25519 JWS) assertion of what happened on chain. It holds no state and fails closed.
3. **SGX enclave (`sgx-mvp`)** — verifies the caller's own transaction signature, checks the oracle's assertion against a public key baked into its measurement, then executes the workload over the sealed data pool.

Two properties follow from that arrangement:

* The oracle URL and public key are part of MRENCLAVE, so attesting the measurement tells a client which oracle the enclave will trust. See the [Attestation Guide](attestation/guide.md).
* Pool data lives in an encrypted mount keyed by that same measurement, so it is readable only by the exact enclave that wrote it.

The production image is built deterministically, which means the measurement can be rebuilt from source and compared rather than taken on trust — see `sgx-mvp/measurements.toml` and the [Docker Deployment Guide](installation/docker-deployment.md).

## Next Steps

* Follow the [Installation Guide](installation/sgx-mvp.md) to set up your environment
* Learn about our [API endpoints](api/overview.md)
* Understand [attestation capabilities](attestation/guide.md)

## License


This project is licensed under the GNU Affero General Public License v3.0 (AGPL-3.0).

The full license can be found in the [**LICENSE**](https://github.com/Relational-Network/trusted-compute-MVP/blob/main/LICENSE) file in the repository.