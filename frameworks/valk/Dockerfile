FROM ubuntu:24.04 AS build

ARG VALK_VERSION=0.10.2
ARG VALK_SHA256_X64=6b5632f8c8089f9ae245b91f11471fb7b8e88b30bfea63ed49eca3fd4d54805b
ARG VALK_SHA256_ARM64=dc527474764abef041965cfa0f2ed238fd5cda694848f581c9d34488458e9059

RUN apt-get update && apt-get install -y --no-install-recommends \
    ca-certificates curl gcc libc6-dev \
    && rm -rf /var/lib/apt/lists/*

RUN set -eux; \
    arch="$(uname -m)"; \
    case "$arch" in \
        x86_64) target="linux-x64"; sha256="$VALK_SHA256_X64" ;; \
        aarch64) target="linux-arm64"; sha256="$VALK_SHA256_ARM64" ;; \
        *) echo "Unsupported architecture: $arch" >&2; exit 1 ;; \
    esac; \
    mkdir -p /opt/valk; \
    curl -fsSL -o /tmp/valk.tar.gz "https://files.valk-cdn.dev/releases/valk/${VALK_VERSION}/valk-${VALK_VERSION}-${target}.tar.gz"; \
    echo "${sha256}  /tmp/valk.tar.gz" | sha256sum -c -; \
    tar -xzf /tmp/valk.tar.gz -C /opt/valk; \
    rm -f /tmp/valk.tar.gz

ENV PATH="/opt/valk:${PATH}"

WORKDIR /app
COPY valk.json ./
COPY src ./src
RUN set -eux; \
    for spec in \
        "valk-grpc 0.1.4" \
        "valk-postgres 0.10.1" \
        "valk-protobuf 0.2.1" \
        "valk-sql 0.5.0"; do \
        set -- $spec; repo="$1"; ver="$2"; \
        mkdir -p "vendor/github-zikue-${repo}/${ver}"; \
        curl -fsSL "https://github.com/zikue/${repo}/archive/refs/tags/${ver}.tar.gz" \
            | tar -xz --strip-components=1 -C "vendor/github-zikue-${repo}/${ver}"; \
    done; \
    mkdir -p vendor/github-zikue-valk-postgres/0.10.1/vendor; \
    ln -s /app/vendor/github-zikue-valk-sql vendor/github-zikue-valk-postgres/0.10.1/vendor/github-zikue-valk-sql
RUN valk build src -o /server --release --static

FROM ubuntu:24.04
COPY --from=build /server /server
EXPOSE 8080 8081 8082 8443
CMD ["/server"]
