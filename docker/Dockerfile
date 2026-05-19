ARG SAMBLASTER_VERSION=0.1.26
ARG SAMBLASTER_TAG=v.0.1.26
ARG SAMBLASTER_TAG_COMMIT=b642639117eafedc760d8b84c0d2c4872b0da084
ARG SAMBLASTER_SOURCE_SHA256=6b42a53d64a3ed340852028546693a24c860f236fd70e90c2b24fde9dcc4fd63
ARG DEBIAN_MIRROR=http://deb.debian.org/debian
ARG DEBIAN_SECURITY_MIRROR=http://deb.debian.org/debian-security

FROM debian:12-slim AS builder

ARG SAMBLASTER_VERSION
ARG SAMBLASTER_TAG
ARG SAMBLASTER_TAG_COMMIT
ARG SAMBLASTER_SOURCE_SHA256
ARG DEBIAN_MIRROR
ARG DEBIAN_SECURITY_MIRROR

ENV DEBIAN_FRONTEND=noninteractive

RUN set -eux; \
    sed -i \
      -e "s|http://deb.debian.org/debian-security|${DEBIAN_SECURITY_MIRROR}|g" \
      -e "s|http://deb.debian.org/debian|${DEBIAN_MIRROR}|g" \
      /etc/apt/sources.list.d/debian.sources; \
    for attempt in 1 2 3 4 5 6; do \
      if apt-get -o Acquire::Retries=3 update \
       && apt-get -o Acquire::Retries=3 install -y --no-install-recommends \
            ca-certificates \
            curl \
            g++ \
            make; then \
        break; \
      fi; \
      if [ "$attempt" = "6" ]; then exit 1; fi; \
      apt-get clean; \
      rm -rf /var/lib/apt/lists/*; \
      sleep 5; \
    done; \
    rm -rf /var/lib/apt/lists/*

WORKDIR /tmp/build

RUN set -eux; \
    curl -fsSL \
      -o /tmp/samblaster.tar.gz \
      "https://github.com/GregoryFaust/samblaster/releases/download/${SAMBLASTER_TAG}/samblaster-${SAMBLASTER_TAG}.tar.gz"; \
    echo "${SAMBLASTER_SOURCE_SHA256}  /tmp/samblaster.tar.gz" | sha256sum -c -; \
    mkdir -p samblaster; \
    tar -xzf /tmp/samblaster.tar.gz -C samblaster --strip-components=1; \
    cd samblaster; \
    grep -F "**Current version:** ${SAMBLASTER_VERSION}" README.md >/dev/null; \
    make clean SAMBLASTER; \
    mkdir -p \
      /opt/samblaster/bin \
      /opt/samblaster/share/doc/samblaster \
      /opt/samblaster/share/licenses/samblaster; \
    install -m 0755 samblaster /opt/samblaster/bin/samblaster; \
    install -m 0644 README.md SAMBLASTER_Supplemental.pdf /opt/samblaster/share/doc/samblaster/; \
    install -m 0644 LICENSE.txt /opt/samblaster/share/licenses/samblaster/LICENSE.txt; \
    /opt/samblaster/bin/samblaster --version 2>&1 | grep -F "samblaster: Version ${SAMBLASTER_VERSION}" >/dev/null

FROM debian:12-slim

LABEL maintainer="taffish@163.com"

ARG SAMBLASTER_VERSION
ARG SAMBLASTER_TAG
ARG SAMBLASTER_TAG_COMMIT
ARG DEBIAN_MIRROR
ARG DEBIAN_SECURITY_MIRROR

ENV DEBIAN_FRONTEND=noninteractive

RUN set -eux; \
    sed -i \
      -e "s|http://deb.debian.org/debian-security|${DEBIAN_SECURITY_MIRROR}|g" \
      -e "s|http://deb.debian.org/debian|${DEBIAN_MIRROR}|g" \
      /etc/apt/sources.list.d/debian.sources; \
    for attempt in 1 2 3 4 5 6; do \
      if apt-get -o Acquire::Retries=3 update \
       && apt-get -o Acquire::Retries=3 install -y --no-install-recommends \
            libstdc++6; then \
        break; \
      fi; \
      if [ "$attempt" = "6" ]; then exit 1; fi; \
      apt-get clean; \
      rm -rf /var/lib/apt/lists/*; \
      sleep 5; \
    done; \
    rm -rf /var/lib/apt/lists/*

COPY --from=builder /opt/samblaster /opt/samblaster

RUN set -eux; \
    ln -sf /opt/samblaster/bin/samblaster /usr/local/bin/samblaster

ENV PATH=/opt/samblaster/bin:${PATH}

RUN set -eux; \
    command -v samblaster >/dev/null; \
    command -v ldd >/dev/null; \
    samblaster --version 2>&1 | grep -F "samblaster: Version ${SAMBLASTER_VERSION}" >/dev/null; \
    samblaster --help 2>&1 | grep -F "Tool to mark duplicates" >/dev/null; \
    ldd "$(command -v samblaster)" | grep -F "libstdc++" >/dev/null; \
    mkdir -p /tmp/samblaster-check-mark; \
    cd /tmp/samblaster-check-mark; \
    printf '@HD\tVN:1.6\tSO:unknown\n@SQ\tSN:chr1\tLN:1000\nr1\t99\tchr1\t100\t60\t10M\t=\t200\t110\tACGTACGTAA\tFFFFFFFFFF\nr1\t147\tchr1\t200\t60\t10M\t=\t100\t-110\tTTACGTACGT\tFFFFFFFFFF\nr2\t99\tchr1\t100\t60\t10M\t=\t200\t110\tACGTACGTAA\tFFFFFFFFFF\nr2\t147\tchr1\t200\t60\t10M\t=\t100\t-110\tTTACGTACGT\tFFFFFFFFFF\n' > dup.sam; \
    samblaster -i dup.sam -o marked.sam -q > run.out 2> run.err; \
    grep -F "$(printf '@PG\tID:SAMBLASTER\tVN:%s' "${SAMBLASTER_VERSION}")" marked.sam >/dev/null; \
    grep -F "$(printf 'r2\t1123\tchr1')" marked.sam >/dev/null; \
    grep -F "$(printf 'r2\t1171\tchr1')" marked.sam >/dev/null; \
    grep -F "50.000%" run.err >/dev/null; \
    samblaster -i dup.sam -o nodup.sam --removeDups -q > nodup.out 2> nodup.err; \
    grep -F "Removed" nodup.err >/dev/null; \
    ! grep -F "$(printf 'r2\t')" nodup.sam >/dev/null; \
    mkdir -p /tmp/samblaster-check-sv; \
    cd /tmp/samblaster-check-sv; \
    printf '@HD\tVN:1.6\tSO:unknown\n@SQ\tSN:chr1\tLN:1000\n@SQ\tSN:chr2\tLN:1000\ndisc\t65\tchr1\t100\t60\t10M\tchr2\t300\t0\tACGTACGTAA\tFFFFFFFFFF\ndisc\t129\tchr2\t300\t60\t10M\tchr1\t100\t0\tTTACGTACGT\tFFFFFFFFFF\n' > disc.sam; \
    samblaster -i disc.sam -o marked.sam -d discordant.sam -q > disc.out 2> disc.err; \
    grep -F "$(printf 'disc\t65\tchr1')" discordant.sam >/dev/null; \
    grep -F "$(printf 'disc\t129\tchr2')" discordant.sam >/dev/null; \
    printf '@HD\tVN:1.6\tSO:unknown\n@SQ\tSN:chr1\tLN:1000\n@SQ\tSN:chr2\tLN:1000\nsplit\t0\tchr1\t100\t60\t50M50S\t*\t0\t0\tAAAAAAAAAACCCCCCCCCCGGGGGGGGGGTTTTTTTTTTAAAAAAAAAACCCCCCCCCCGGGGGGGGGGTTTTTTTTTTAAAAAAAAAACCCCCCCCCC\tFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFF\nsplit\t2048\tchr2\t200\t60\t50S50M\t*\t0\t0\tAAAAAAAAAACCCCCCCCCCGGGGGGGGGGTTTTTTTTTTAAAAAAAAAACCCCCCCCCCGGGGGGGGGGTTTTTTTTTTAAAAAAAAAACCCCCCCCCC\tFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFF\n' > split.sam; \
    samblaster -i split.sam -o split-marked.sam -s splitters.sam --ignoreUnmated -q > split.out 2> split.err; \
    grep -F "$(printf 'split\t0\tchr1')" splitters.sam >/dev/null; \
    grep -F "$(printf 'split\t2048\tchr2')" splitters.sam >/dev/null; \
    printf '@HD\tVN:1.6\tSO:unknown\n@SQ\tSN:chr1\tLN:1000\nunmap\t4\t*\t0\t0\t*\t*\t0\t0\tACGTACGTAA\tFFFFFFFFFF\nclip\t0\tchr1\t100\t60\t5S5M\t*\t0\t0\tACGTACGTAA\tFFFFFFFFFF\n' > unmapped.sam; \
    samblaster -i unmapped.sam -o unmapped-marked.sam -u unmapped.fq --ignoreUnmated --minClipSize 5 -q > unmapped.out 2> unmapped.err; \
    grep -F "@unmap" unmapped.fq >/dev/null; \
    grep -F "@clip" unmapped.fq >/dev/null; \
    rm -rf /tmp/samblaster-check-mark /tmp/samblaster-check-sv

WORKDIR /root

ENV TAFFISH_ENV=TAFFISH
ENV TAFFISH_NAME=samblaster
