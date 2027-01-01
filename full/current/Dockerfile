FROM aclemons/slackware:current@sha256:1aad8cb461aa8a11c8a398b523b56478f11359c844f28f6e4f97e4846bf99771

COPY scripts/install_all.sh /

ARG mirror_base
RUN ./install_all.sh "$mirror_base" && rm /install_all.sh
