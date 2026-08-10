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

# **Remote Attestation Guide**

This guide explains the Remote Attestation (RA) process in the MVP using Intel SGX and Azure DCAP.

## Overview

Remote Attestation allows a remote party to verify that:

1. The application is running in a genuine Intel SGX enclave
2. The code hasn't been tampered with
3. The platform can be trusted

## Key Components

1. **SGX Quote**
    - Contains enclave measurements (MRENCLAVE, MRSIGNER)
    - Platform security version numbers

2. **Azure DCAP**
    - Provides attestation collateral
    - Verifies platform TCB status
    - Manages quote generation

3. **Measurements**
    - MRENCLAVE: Unique identity of code and data
    - MRSIGNER: Identity of enclave signer
    - ISV_PROD_ID: Product ID
    - ISV_SVN: Security version number

## What MRENCLAVE Covers Here

MRENCLAVE is a hash of the enclave's initial contents, and that includes the environment fixed by the manifest. In this system those values are the deployment's trust anchors:

* `ORACLE_URL` and `ORACLE_ED25519_PUBKEY_HEX` — which oracle the enclave will consult, and the key its assertions must verify against
* `EXPECTED_CLUSTER` and `EXPECTED_PROGRAM_ID` — which chain and which `drt-manager` deployment count as authoritative

So verifying MRENCLAVE does more than prove the code is untampered: it pins *who the enclave trusts*. An operator cannot silently repoint a running enclave at an oracle they control without changing the measurement, and the change is visible to every client that checks.

The same measurement keys the encrypted `/data` mount. That is a deliberate trade: sealed pool data is readable only by the exact enclave that wrote it, and any change to the code or the trust anchors makes existing data unreadable.

## Expected Values

Measurements are not written by hand into these docs, because they change with every dependency bump. Get them from the build:

```sh
make show-measurements   # native build, from sgx-mvp.sig
make docker-sigstruct    # production image
```

The values for the current deployment are committed in `sgx-mvp/measurements.toml`, alongside the pins that make them reproducible. `make verify-mrenclave` rebuilds from scratch and fails if they no longer agree.

See [Attestation Client Setup](client-setup.md) for verifying a running enclave against them.
