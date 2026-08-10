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

# **SGX MVP Installation Guide**

## Prerequisites

Before installing SGX MVP, ensure your system meets the following requirements:

### System Requirements

* Ubuntu 20.04
* Intel CPU with SGX support
* Support for DCAP attestation (e.g. Azure)

### Required Software

1. **Python Environment**
    - Python 3.8
    - Python development packages

    ```sh
    sudo apt-get update
    sudo apt-get install libffi-dev
    sudo apt-get install python3.8-dev
    sudo apt-get install python3-numpy python3-scipy
    ```

    !!! note "3.8 is pinned deliberately"
        The enclave links `libpython3.8` and the manifest lists the 3.8 paths as trusted files. Moving to a newer Python changes MRENCLAVE and requires updating `sgx-mvp.manifest.template` to match.

2. **Gramine**

    Follow the instructions in the [Gramine Installation Guide](https://gramine.readthedocs.io/en/stable/installation.html#install-gramine-packages-1) under "Install Gramine packages" and [Prepare a signing key](https://gramine.readthedocs.io/en/stable/quickstart.html#prepare-a-signing-key).

    ```sh
    gramine-sgx-gen-private-key keys/enclave-key.pem
    chmod 400 keys/enclave-key.pem
    ```

3. **Rust Environment**

    ```sh
    # Install Rust using rustup
    curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
    source $HOME/.cargo/env
    ```

    The toolchain version is pinned by `sgx-mvp/rust-toolchain.toml` and rustup honours it automatically. It must match the version recorded in `sgx-mvp/measurements.toml`, since the compiler is an input to the enclave measurement.

4. **General Dependencies**

    ```sh
    sudo apt-get update
    sudo apt-get install -y libssl-dev ca-certificates
    ```

5. **Install Azure DCAP Attestation dependancies**

    ```sh
    wget -qO- https://packages.microsoft.com/keys/microsoft.asc | sudo apt-key add
    sudo add-apt-repository "deb [arch=amd64] https://packages.microsoft.com/ubuntu/`lsb_release -rs`/prod `lsb_release -cs` main"
    sudo apt install az-dcap-client

    sudo apt update
    sudo apt-get install pkg-config
    sudo apt install sgx-aesm-service libsgx-aesm-ecdsa-plugin libsgx-aesm-quote-ex-plugin
    ```

    The AESM service should be up and running. To confirm that, use:

    ```sh
    sudo systemctl status aesmd.service
    ```

    Setup Azure DCAP:

    ```sh
    export AZDCAP_COLLATERAL_VERSION=v4
    export AZDCAP_DEBUG_LOG_LEVEL=Info
    export RA_TLS_ALLOW_DEBUG_ENCLAVE_INSECURE=1
    export RA_TLS_ALLOW_OUTDATED_TCB_INSECURE=1
    export RA_TLS_ALLOW_HW_CONFIG_NEEDED=1
    export RA_TLS_ALLOW_SW_HARDENING_NEEDED=1
    ```

    Make sure to always restart the `aesmd.service` after updating the configuration:

    ```sh
    sudo systemctl restart aesmd.service
    ```

### Verification Steps

1. **Check Python Version**

    ```sh
    python3 --version  # Should show 3.8.x
    ```

2. **Verify Rust installation**

    ```sh
    rustc --version
    cargo --version
    ```

3. **Check SGX compatibility (Gramine)**

    [Gramine docs](https://gramine.readthedocs.io/en/stable/manpages/is-sgx-available.html#cmdoption-is-sgx-available-quiet)

    ```sh
    is-sgx-available
    ```

## SGX Setup

Ensure you have a [Gramine signing key](https://gramine.readthedocs.io/en/stable/quickstart.html#prepare-a-signing-key)

1. **Manifest Configuration**

    Check the paths in `sgx-mvp.manifest.template` and modify if necessary.

2. **Oracle Trust Anchors**

    The manifest bakes the oracle URL and Ed25519 public key, the Solana cluster and the DRT program ID into MRENCLAVE. Committed defaults live in `sgx-mvp/deploy.mk`; the two oracle values are deliberately left empty there and supplied by `sgx-mvp/deploy.local.mk`, which is gitignored and included first so it wins.

    The build fails closed — without `ORACLE_URL` and a 64-character lowercase hex `ORACLE_PUBKEY_HEX`, the manifest is never generated. See [Keys and Secrets](../deployment/keys-and-secrets.md).

3. **Build Instructions**

    ```sh
    make SGX=1
    ```

    Builds `sgx-mvp.manifest`, `sgx-mvp.manifest.sgx` and `sgx-mvp.sig`. `RA_TYPE` defaults to `dcap`.

4. **Run NTLS MVP**

    ```sh
    make SGX=1 start-sgx-mvp
    ```

5. **Read the Measurements**

    ```sh
    make show-measurements
    ```

    Prints MRENCLAVE, MRSIGNER, ISV_PROD_ID and ISV_SVN from `sgx-mvp.sig` — the values the [attestation client](../attestation/client-setup.md) is given.

    !!! note "This build is for development"
        The root `sgx-mvp.manifest.template` sets `sgx.debug = true`. Deployable images are built with the Docker workflow, which uses a separate template with debug hardcoded off — see the [Docker Deployment Guide](docker-deployment.md).

## Working Without SGX

The `oracle-verify` crate — transaction parsing, oracle assertion checks, replay state — builds and tests on any machine, with no Gramine or SGX hardware. The enclave binary itself links `libpython3.8` and only builds in the Gramine environment.

```sh
make dev-check   # fast compile check
make dev-build   # host dev build
make dev-test    # cargo test
```

Run `make help` for the full target list.
