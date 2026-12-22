# Ubuntu 26.04 LTS dev container for the MM0 repository.
#
# The Rust and Node.js toolchains are installed by the devcontainer features in
# devcontainer.json. This image adds the system tools the repo's build and test
# scripts need:
#   - gcc/binutils for mm0-c and the spec-x86 harness
#   - qemu-user for the emulated x86 runtime oracle
#   - python3 for the test generators and mm0-js/tools/serve.py
#   - stack for mm0-hs
#   - wasm-pack for m0e
FROM mcr.microsoft.com/devcontainers/base:ubuntu26.04

# System packages need root; the devcontainer feature scripts switch back to
# the vscode user themselves, and the final USER restores the base image's.
USER root

ARG WASM_PACK_VERSION=0.15.2
ARG STACK_VERSION=3.11.1

# On amd64, `gcc` and `binutils` already provide x86_64-linux-gnu-gcc and
# x86_64-linux-gnu-objdump. On arm64 the x86 tests need the cross packages.
# With --no-install-recommends the cross libc headers must be named too, so
# that `-static` works for the qemu emulated oracle.
RUN apt-get update \
    && export DEBIAN_FRONTEND=noninteractive \
    && apt-get install -y --no-install-recommends \
        build-essential \
        gcc \
        binutils \
        qemu-user \
        python3 \
        ca-certificates \
        curl \
        xz-utils \
        libgmp-dev \
        libnuma-dev \
        libncurses-dev \
        zlib1g-dev \
        libffi-dev \
        pkg-config \
        $(if [ "$(dpkg --print-architecture)" != amd64 ]; then echo gcc-x86-64-linux-gnu binutils-x86-64-linux-gnu libc6-dev-amd64-cross; fi) \
    && rm -rf /var/lib/apt/lists/*

# tests/spec-x86/check_disasm.py invokes plain `objdump` and expects it to
# understand x86-64. On arm64 the host objdump only knows aarch64, so point
# `objdump` at the cross binutils when needed.
RUN if ! objdump --info | grep -q 'x86-64'; then \
        printf '#!/bin/sh\nexec x86_64-linux-gnu-objdump "$@"\n' > /usr/local/bin/objdump \
        && chmod +x /usr/local/bin/objdump; \
    fi

# wasm-pack builds m0e (mm0-rs compiled to WebAssembly).
RUN set -eux; \
    arch="$(dpkg --print-architecture)"; \
    case "$arch" in \
        amd64) wasm_arch=x86_64 ;; \
        arm64) wasm_arch=aarch64 ;; \
        *) echo "unsupported architecture: $arch" >&2; exit 1 ;; \
    esac; \
    tarball="wasm-pack-v${WASM_PACK_VERSION}-${wasm_arch}-unknown-linux-musl"; \
    curl -fsSL "https://github.com/wasm-bindgen/wasm-pack/releases/download/v${WASM_PACK_VERSION}/${tarball}.tar.gz" \
        | tar -xz -C /usr/local/bin --strip-components=1 "${tarball}/wasm-pack"; \
    wasm-pack --version

# stack builds mm0-hs (deprecated, but still holds the translators and tests).
RUN set -eux; \
    arch="$(dpkg --print-architecture)"; \
    case "$arch" in \
        amd64) stack_arch=x86_64 ;; \
        arm64) stack_arch=aarch64 ;; \
        *) echo "unsupported architecture: $arch" >&2; exit 1 ;; \
    esac; \
    asset="stack-${STACK_VERSION}-linux-${stack_arch}-bin"; \
    base_url="https://github.com/commercialhaskell/stack/releases/download/v${STACK_VERSION}"; \
    curl -fsSL -o /usr/local/bin/stack "${base_url}/${asset}"; \
    echo "$(curl -fsSL "${base_url}/${asset}.sha256" | cut -d' ' -f1)  /usr/local/bin/stack" | sha256sum -c -; \
    chmod +x /usr/local/bin/stack; \
    stack --version

USER vscode
