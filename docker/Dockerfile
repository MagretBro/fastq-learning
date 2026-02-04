FROM ubuntu:22.04

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && apt-get install -y \
    fastqc \
    seqtk \
    samtools \
    bwa \
    curl \
    wget \
    unzip \
    nano \
    less \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /data

CMD ["/bin/bash"]
