FROM mcr.microsoft.com/devcontainers/base:ubuntu26.04

RUN apt-get update \
    && apt-get install -y --no-install-recommends build-essential libudev1 \
    && rm -rf /var/lib/apt/lists/*

USER vscode
ENV USER=vscode
ENV PATH="/home/vscode/.cargo/bin:$PATH"
RUN curl -sSf https://sh.rustup.rs | sh -s -- -y --profile minimal \
        --target thumbv6m-none-eabi --component rustfmt,clippy,llvm-tools \
    && cargo install flip-link cargo-binutils cargo-generate --locked \
    && curl -sSLf https://github.com/probe-rs/probe-rs/releases/latest/download/probe-rs-tools-installer.sh | sh \
    && rm -rf ~/.cargo/registry
