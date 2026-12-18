FROM ubuntu:24.04 AS build

ARG VALK_VERSION=0.11.5
ARG VALK_SHA256_X64=07fc4a21409e05499948fb2f3698009c638ce2cc03b72af35a01f441f56bf94c
ARG VALK_SHA256_ARM64=d1be49765801ae4f9d131ffc43c7d240331bb93b1ae783c9b24718c7c20d36eb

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
        "valk-grpc 0.1.6" \
        "valk-postgres 0.10.2" \
        "valk-protobuf 0.2.1" \
        "valk-sql 0.5.0"; do \
        set -- $spec; repo="$1"; ver="$2"; \
        mkdir -p "vendor/github-0xlorenz-${repo}/${ver}"; \
        curl -fsSL "https://github.com/0xlorenz/${repo}/archive/refs/tags/${ver}.tar.gz" \
            | tar -xz --strip-components=1 -C "vendor/github-0xlorenz-${repo}/${ver}"; \
    done; \
    mkdir -p vendor/github-0xlorenz-valk-postgres/0.10.2/vendor; \
    ln -s /app/vendor/github-0xlorenz-valk-sql vendor/github-0xlorenz-valk-postgres/0.10.2/vendor/github-0xlorenz-valk-sql
RUN valk build src -o /server --release --static --cpu native

FROM ubuntu:24.04
COPY --from=build /server /server
EXPOSE 8080 8081 8082 8443 9000
CMD ["/server"]
