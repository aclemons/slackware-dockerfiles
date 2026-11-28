FROM aclemons/slackware:current@sha256:44e7bce70e8a57bd8bab2d7314f6639c35222f923323c1cf68670eac1608998f

COPY scripts/install_all.sh /

ARG mirror_base
RUN ./install_all.sh "$mirror_base" && rm /install_all.sh
