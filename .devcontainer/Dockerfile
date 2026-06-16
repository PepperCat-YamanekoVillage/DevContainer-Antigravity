FROM mcr.microsoft.com/devcontainers/python:3.12

RUN apt-get update \
    && apt-get install -y --no-install-recommends curl ca-certificates \
    && rm -rf /var/lib/apt/lists/*

USER vscode

RUN curl -fsSL https://antigravity.google/cli/install.sh | bash

ENV PATH="/home/vscode/.local/bin:${PATH}"

RUN python --version \
    && agy --version