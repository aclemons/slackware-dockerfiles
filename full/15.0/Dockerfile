FROM aclemons/slackware:15.0@sha256:4934bb6e2b0c73948e48fb101385bf44c3185f383b6c17af3be0d9145ebfea69

COPY scripts/install_all.sh /

ARG mirror_base
RUN ./install_all.sh "$mirror_base" && rm /install_all.sh
