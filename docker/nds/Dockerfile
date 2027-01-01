# SPDX-License-Identifier: MIT
# Copyright (c) 2026 nulvox
#
# NDS toolchain: BlocksDS.
# Builds frontend-nds → /src/bin/pksave-nds.nds
# Compile-time flags: -DPKSAVE_GEN4 -DPKSAVE_GEN5
#
# BlocksDS Docker image: https://hub.docker.com/r/skylyrac/blocksds

# hadolint ignore=DL3007
FROM docker.io/skylyrac/blocksds:slim-v2.1.0

WORKDIR /src

CMD ["make", "-C", "/src/frontend-nds", "all"]
