# syntax=docker/dockerfile:1
ARG DELUGEVPN_BASE=binhex/arch-delugevpn@sha256:7f0452f10d95273c2162ac09cdf14c49963c3ff9a2d19f1e3ec49428f4cef710
FROM ${DELUGEVPN_BASE}
COPY --chmod=755 openvpn.sh /root/openvpn.sh
COPY --chmod=755 tools.sh /usr/local/bin/tools.sh
