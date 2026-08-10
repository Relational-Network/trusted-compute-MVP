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

# **Attestation Client Setup**

This guide covers the setup and configuration of the attestation client for verifying SGX enclaves.

## Environment Setup

1. **Azure DCAP Configuration**

    ```sh
    # Set DCAP version
    export AZDCAP_COLLATERAL_VERSION=v4

    # Set log level
    export AZDCAP_DEBUG_LOG_LEVEL=ERROR

    # Development flags, see Gramine documentation for more information
    export RA_TLS_ALLOW_DEBUG_ENCLAVE_INSECURE=1
    export RA_TLS_ALLOW_OUTDATED_TCB_INSECURE=1
    export RA_TLS_ALLOW_HW_CONFIG_NEEDED=1
    export RA_TLS_ALLOW_SW_HARDENING_NEEDED=1
    ```

    !!! warning "Development only"
        Each `RA_TLS_ALLOW_*` flag switches off a check that exists for a reason — `DEBUG_ENCLAVE_INSECURE` in particular accepts enclaves whose memory can be inspected. Do not set them when verifying a production image, which is built with debug off.

2. **AESM Service**

    ```sh
    # Check service status
    sudo systemctl status aesmd.service

    # Restart service if needed
    sudo systemctl restart aesmd.service
    ```

## Building the Client

```sh
make attest
```


## Client Usage

1. **Get the Expected Measurements**

    ```sh
    make show-measurements
    ```

    Reads `sgx-mvp.sig` and prints MRENCLAVE, MRSIGNER, ISV_PROD_ID and ISV_SVN. For a deployed image, use `make docker-sigstruct`, or take the committed values from `sgx-mvp/measurements.toml`.

    !!! note "Measurements are not listed in these docs on purpose"
        They change with every dependency or trust-anchor change. Always read them from the build you intend to verify, and compare against `measurements.toml` rather than against a value copied out of a document.

2. **Verify a Running Enclave**

    ```sh
    [APPLICATION_PORT=... APPLICATION_HOST=...] ./attest dcap <mrenclave> <mrsigner> <isv_prod_id> <isv_svn>
    ```

    For a locally running enclave:

    ```sh
    APPLICATION_HOST=127.0.0.1 APPLICATION_PORT=8080 \
        ./attest dcap "$MRENCLAVE" "$MRSIGNER" 0 0
    ```

    The client opens an RA-TLS connection, validates the quote embedded in the certificate against the measurements you supplied, then issues `GET /health` over the attested channel. Expected output:

    ```text
    [ using our own SGX-measurement verification callback (via command line options) ]
      - ignoring ISV_PROD_ID
      - ignoring ISV_SVN

      . Seeding the random number generator... ok
      . Connecting to tcp/127.0.0.1/8080... ok
      . Setting up the SSL/TLS structure... ok
      . Setting certificate verification mode for RA-TLS... ok
      . Installing RA-TLS callback ... ok
      . Performing the SSL/TLS handshake... Allowing quote status SW_HARDENING_NEEDED
      . Handshake completed... ok
      . Verifying peer X.509 certificate... ok
      > Write to server: 46 bytes written

    GET /health HTTP/1.1
    Host: 127.0.0.1:8080

      < Read from server: 119 bytes read

    HTTP/1.1 200 OK
    content-length: 17
    content-type: text/plain

    Server is running
    Connection closed by server after receiving data
    ```

    A mismatch fails the handshake — there is no partial success to interpret.


## Docker Container Attestation

1. **Build the Image**

    See the [Docker Deployment Guide](../installation/docker-deployment.md) for the full workflow.

    ```sh
    make docker-build
    ```

2. **Read Its Measurements**

    ```sh
    make docker-sigstruct
    ```

    Prints the `[enclave]` block in the same form as `measurements.toml`. `make verify-mrenclave` rebuilds `--no-cache` and confirms it still matches the committed value.

3. **Verify the Running Container**

    ```sh
    ./attest dcap <mrenclave> <mrsigner> <isv_prod_id> <isv_svn>
    ```

    Note that a production image is built with `sgx.debug = false`, so `RA_TLS_ALLOW_DEBUG_ENCLAVE_INSECURE` should not be set when verifying it.
