# Development container: Ubuntu with git and make, plus a pinned uv. uv installs the
# Python version in .python-version and the locked dependencies (postCreateCommand).
FROM ghcr.io/astral-sh/uv:0.13.10@sha256:a3ea1357342c1a4bf9a0c53a3deb1b55379aefa037338d8113d5771efa01774f AS uv

FROM mcr.microsoft.com/devcontainers/base:noble@sha256:88171bb581e19bbb45db77a16a3a5475e2f9ddce025b044c2e5a69a6a1e24fa1
COPY --from=uv /uv /uvx /usr/local/bin/
