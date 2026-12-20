FROM aclemons/slackware:15.0@sha256:00b39ab7bee420bddb4fb77f6e425cfb3004fb6c8f7b9de574da5fa162d68b58

COPY scripts/install_all.sh /

ARG mirror_base
RUN ./install_all.sh "$mirror_base" && rm /install_all.sh
