FROM aclemons/slackware:current@sha256:5e43f9d281582a9e9e21d57cd19aabd5e5fece2dcf9c9bae9a51087054824601

COPY scripts/install_all.sh /

ARG mirror_base
RUN ./install_all.sh "$mirror_base" && rm /install_all.sh
