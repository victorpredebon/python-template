# Development container: Ubuntu with git and make, plus a pinned uv. uv installs the
# Python version in .python-version and the locked dependencies (postCreateCommand).
FROM ghcr.io/astral-sh/uv:0.13.14@sha256:c27ad011934a5ce853963fef628d402706dac38f6621bf9ccdae416e8fb225e8 AS uv

FROM mcr.microsoft.com/devcontainers/base:noble@sha256:88171bb581e19bbb45db77a16a3a5475e2f9ddce025b044c2e5a69a6a1e24fa1
COPY --from=uv /uv /uvx /usr/local/bin/
