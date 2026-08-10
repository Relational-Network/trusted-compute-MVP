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

# **Docker Deployment Guide**

This guide explains how to build and run SGX MVP using Docker containers.

## Prerequisites

Before deploying SGX MVP with Docker, ensure your system meets the following requirements:

### System Requirements

* Ubuntu 20.04
* Intel CPU with SGX support
* Docker installed
* Support for DCAP attestation

### Required Components

1. **Docker Environment**
    - Docker Engine
    - SGX device drivers mounted

    ```sh
    # Verify Docker installation
    docker --version
    
    # Check SGX devices
    ls /dev/sgx*
    ```

2. **Signing Key Setup**

    Generate a development signing key:

    ```sh
    gramine-sgx-gen-private-key /keys/enclave-key.pem
    chmod 400 /keys/enclave-key.pem
    ```

    !!! warning "Production Environment"
        For production environments, use your production signing key instead of generating a new one.


### Build Instructions

All of the following are run from `sgx-mvp/`.

1. **Build the Image**

    ```sh
    make docker-build
    ```

    Wraps `docker/build.sh ubuntu20`, passing the enclave signing key in as a BuildKit secret so it never lands in an image layer. The build refuses to start unless the oracle trust anchors are set — see [SGX MVP Installation](sgx-mvp.md) and [Keys and Secrets](../deployment/keys-and-secrets.md).

    Unlike the native build, this uses `docker/sgx-mvp.manifest.template`, which hardcodes `sgx.debug = false`.

2. **Run the Container**

    ```sh
    make docker-run
    ```

    Passes through `/dev/sgx_enclave` and `/dev/sgx_provision`, and mounts the host `data/` directory at `/data`. Override the location with `make docker-run DATA_DIR=/path`.

    !!! warning "`/data` is sealed to the measurement"
        That directory is an encrypted mount keyed by MRENCLAVE. Any change that moves the measurement — a dependency bump, a new oracle key — leaves existing pool data unreadable.

3. **Stop the Container**

    ```sh
    make docker-stop
    ```

### Verifying the Build

The image is built deterministically, so its measurement can be reproduced from source rather than trusted.

1. **Read the Measurement**

    ```sh
    make docker-sigstruct
    ```

    Extracts the SIGSTRUCT from the built image and prints the `[enclave]` block — MRENCLAVE, MRSIGNER, ISV_PROD_ID, ISV_SVN and the debug flag — in the form used by `measurements.toml`.

2. **Check It Against the Committed Value**

    ```sh
    make verify-mrenclave
    ```

    Rebuilds with `--no-cache` and fails if the resulting MRENCLAVE differs from the one recorded in `sgx-mvp/measurements.toml`. CI runs this on every push.

    `measurements.toml` is what makes that reproducible: it pins the base image by digest, the Ubuntu apt snapshot, the Gramine and Rust versions, and a fixed SIGSTRUCT date so the measurement does not drift from one day to the next. `make docker-pins` prints resolved apt versions when those pins need refreshing.

### Runtime Checks

1. **Check Container Status**

    ```sh
    docker ps
    ```

2. **Verify Service Health**

    ```sh
    curl -k https://localhost:8080/health ; echo
    ```

3. **AESM Service**

    The container automatically handles the AESM service startup through the `/restart_aesm.sh` script, so no manual verification is needed.


## Configuration

### Port Mappings

The enclave binds `127.0.0.1:8080` inside Gramine. A `socat` bridge in the container listens on `8081` and forwards to it, and `make docker-run` publishes that as host port `8080`.

```text
host 8080  →  container 8081 (socat)  →  enclave 127.0.0.1:8080
```