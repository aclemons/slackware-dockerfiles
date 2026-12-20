FROM aclemons/slackware:current@sha256:8a651d81c16bfbec1060ccda4ee2d6cfa004934a8d32b614c32676c6860dbb48

COPY scripts/install_all.sh /

ARG mirror_base
RUN ./install_all.sh "$mirror_base" && rm /install_all.sh
