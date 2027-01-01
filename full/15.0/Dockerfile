FROM aclemons/slackware:15.0@sha256:1f4fa5170ca210d8027d6c23f8186e5b92bc0e1bd3429f0c3a09bc8b8eff11fb

COPY scripts/install_all.sh /

ARG mirror_base
RUN ./install_all.sh "$mirror_base" && rm /install_all.sh
