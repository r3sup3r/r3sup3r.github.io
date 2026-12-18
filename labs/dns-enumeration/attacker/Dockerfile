FROM debian:12-slim

# A small, honest DNS recon toolbox. Everything here ships in Debian repos so
# the build is reproducible and offline-friendly after the first pull.
RUN apt-get update && apt-get install -y --no-install-recommends \
        dnsutils \
        host \
        dnsrecon \
        dnsenum \
        python3 \
        python3-setuptools \
        ca-certificates \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /lab
COPY wordlists/ /lab/wordlists/

CMD ["bash"]
