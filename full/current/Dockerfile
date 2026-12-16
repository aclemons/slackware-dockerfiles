FROM aclemons/slackware:current@sha256:20b29eabc89ff3cf4f89a75eeab94bfce96115abc94a4853065c3838e3247edd

COPY scripts/install_all.sh /

ARG mirror_base
RUN ./install_all.sh "$mirror_base" && rm /install_all.sh
