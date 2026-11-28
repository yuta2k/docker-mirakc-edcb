ARG ARCH=

# Upstream sources. These defaults are the only place where the versions are pinned.
# Each *_COMMIT must be a full SHA-1; the build fails if the fetched source is not at that commit.
ARG EDCB_REPO=https://github.com/xtne6f/EDCB.git
ARG EDCB_REF=work-plus-s-261128
ARG EDCB_COMMIT=087dc45f7cfd150dbc67dfc06535effe84e21b3a
ARG BON_DRIVER_REPO=https://github.com/matching/BonDriver_LinuxMirakc.git
ARG BON_DRIVER_COMMIT=8d74b60db5112bf035e5f85f8a182d24f2480c75
ARG EMWUI_REPO=https://github.com/EMWUI/EDCB_Material_WebUI.git
ARG EMWUI_COMMIT=07e46c849f3d689ce4758e18a31f734334d5a90b
ARG LUA_REPO=https://github.com/xtne6f/lua.git
ARG LUA_COMMIT=00e941f334ea08557a8c0c428203456387d54eb3
ARG LUA_ZLIB_REPO=https://github.com/xtne6f/lua-zlib.git
ARG LUA_ZLIB_COMMIT=dc3ea17156ad727398ab39501d3cd03e32324165

# default of Prealloc in Write_Default.so.ini (see edcb/patches/edcb/0001-*.patch)
# 0: no preallocation, 1: preallocate (upstream behavior), 2: no preallocation on btrfs
ARG EDCB_PREALLOC_DEFAULT=2

FROM ${ARCH}ubuntu:26.04 AS build
# ARGs declared before FROM are only visible in FROM lines; redeclare to use them in this stage
ARG EDCB_REPO
ARG EDCB_REF
ARG EDCB_COMMIT
ARG BON_DRIVER_REPO
ARG BON_DRIVER_COMMIT
ARG EMWUI_REPO
ARG EMWUI_COMMIT
ARG LUA_REPO
ARG LUA_COMMIT
ARG LUA_ZLIB_REPO
ARG LUA_ZLIB_COMMIT
ARG EDCB_PREALLOC_DEFAULT
WORKDIR /app

RUN apt-get update && \
  apt-get upgrade -y && \
  apt-get install -y --no-install-recommends \
    ca-certificates \
    git \
    # used by "make extra" to download the extra tools
    curl \
    build-essential \
    # EDCB dependencies
    liblua5.2-dev \
    lua-zlib

COPY --chmod=755 build/fetch-source.sh /usr/local/bin/fetch-source

# BonDriver_LinuxMirakc
# apply edcb/patches/bondriver/*.patch in order (host names, buffer bounds, reconnecting)
COPY patches/bondriver/ /app/bondriver-patches/
RUN fetch-source "$BON_DRIVER_REPO" "" "$BON_DRIVER_COMMIT" BonDriver_LinuxMirakc && \
  cd BonDriver_LinuxMirakc && \
  set -- /app/bondriver-patches/*.patch && \
  if [ ! -f "$1" ]; then echo "no patches found in /app/bondriver-patches" >&2; exit 1; fi && \
  git -c user.name=docker-mirakc-edcb -c user.email=docker-mirakc-edcb@localhost \
    am --3way "$@" && \
  echo "Applied $# patch(es) on top of $BON_DRIVER_COMMIT:" && \
  git log --oneline "$BON_DRIVER_COMMIT..HEAD" && \
  make

# EDCB_Material_WebUI
RUN fetch-source "$EMWUI_REPO" "" "$EMWUI_COMMIT" EDCB_Material_WebUI

# Lua modules for EDCB
RUN fetch-source "$LUA_REPO" "" "$LUA_COMMIT" lua && \
  (cd lua && make liblua5.2.so) && \
  fetch-source "$LUA_ZLIB_REPO" "" "$LUA_ZLIB_COMMIT" lua-zlib && \
  (cd lua-zlib && make libzlib52.so)

# EDCB
# apply edcb/patches/edcb/*.patch in order (see each patch for details)
# --keep-cr: EDCB sources use CRLF line endings, which git am strips by default
COPY patches/edcb/ /app/edcb-patches/
RUN case "$EDCB_PREALLOC_DEFAULT" in 0|1|2) ;; \
    *) echo "EDCB_PREALLOC_DEFAULT must be 0, 1 or 2" >&2; exit 1 ;; \
  esac && \
  fetch-source "$EDCB_REPO" "$EDCB_REF" "$EDCB_COMMIT" EDCB && \
  cd EDCB && \
  set -- /app/edcb-patches/*.patch && \
  if [ ! -f "$1" ]; then echo "no patches found in /app/edcb-patches" >&2; exit 1; fi && \
  git -c user.name=docker-mirakc-edcb -c user.email=docker-mirakc-edcb@localhost \
    am --3way --keep-cr "$@" && \
  echo "Applied $# patch(es) on top of $EDCB_COMMIT:" && \
  git log --oneline "$EDCB_COMMIT..HEAD" && \
  cd Document/Unix && \
  CPPFLAGS="-DWRITE_DEFAULT_PREALLOC_DEFAULT=$EDCB_PREALLOC_DEFAULT" make && \
  make extra

# WebUI files installed into the volume at start-up (see edcb_provision/httppublic.py):
# the files "make setup_ini" would copy from EDCB, and EMWUI.
# legacy/util.lua is patched so that "edcbctl allow-setting" works without a restart.
COPY --chmod=755 build/patch-legacy-util.sh /usr/local/bin/patch-legacy-util
RUN mkdir -p /app/share/HttpPublic /app/share/Setting && \
  cp -R EDCB/ini/HttpPublic/index.html EDCB/ini/HttpPublic/favicon.ico EDCB/ini/HttpPublic/legacy \
    /app/share/HttpPublic/ && \
  cp -R EDCB_Material_WebUI/HttpPublic/. /app/share/HttpPublic/ && \
  cp -R EDCB_Material_WebUI/Setting/. /app/share/Setting/ && \
  patch-legacy-util /app/share/HttpPublic/legacy/util.lua

# licence texts of the bundled sources, installed into /usr/local/share/doc/<name>/
# (the legacy WebUI keeps its *.LICENSE.txt files next to the scripts in HttpPublic/legacy).
# cp fails the build when an upstream moves a file, so that the change is noticed.
RUN mkdir -p /app/licenses/EDCB /app/licenses/EDCB_Material_WebUI /app/licenses/BonDriver_LinuxMirakc \
    /app/licenses/picojson /app/licenses/lua /app/licenses/lua-zlib && \
  cp EDCB/LICENSE-Civetweb.md /app/licenses/EDCB/ && \
  cp -R EDCB_Material_WebUI/LICENSE EDCB_Material_WebUI/LICENSES /app/licenses/EDCB_Material_WebUI/ && \
  cp BonDriver_LinuxMirakc/LICENSE /app/licenses/BonDriver_LinuxMirakc/ && \
  cp BonDriver_LinuxMirakc/include/picojson/LICENSE /app/licenses/picojson/ && \
  # Lua has no licence file: the notice is the last comment of lua.h
  sed -n '/^\* Copyright (C) .* Lua\.org/,/^\*\*\*\*\*\*\*\*\*\*/p' lua/lua.h > /app/licenses/lua/LICENSE && \
  grep -q 'Permission is hereby granted' /app/licenses/lua/LICENSE && \
  # the licence of lua-zlib is in its README
  cp lua-zlib/README /app/licenses/lua-zlib/

FROM ${ARCH}ubuntu:26.04
ARG EDCB_REPO
ARG EDCB_REF
ARG EDCB_COMMIT
ARG BON_DRIVER_REPO
ARG BON_DRIVER_COMMIT
ARG EMWUI_REPO
ARG EMWUI_COMMIT

# upstream versions this image was built from
LABEL io.github.yuta2k.docker-mirakc-edcb.edcb.repo="$EDCB_REPO" \
  io.github.yuta2k.docker-mirakc-edcb.edcb.ref="$EDCB_REF" \
  io.github.yuta2k.docker-mirakc-edcb.edcb.commit="$EDCB_COMMIT" \
  io.github.yuta2k.docker-mirakc-edcb.bondriver.repo="$BON_DRIVER_REPO" \
  io.github.yuta2k.docker-mirakc-edcb.bondriver.commit="$BON_DRIVER_COMMIT" \
  io.github.yuta2k.docker-mirakc-edcb.emwui.repo="$EMWUI_REPO" \
  io.github.yuta2k.docker-mirakc-edcb.emwui.commit="$EMWUI_COMMIT"

ENV TZ=Asia/Tokyo

# WebUI files and EMWUI's initial Setting/ files (copied into the volume on start-up)
COPY --from=build /app/share /usr/local/share/edcb
# licence texts of the bundled sources
COPY --from=build /app/licenses/ /usr/local/share/doc/

# copy Lua modules for EDCB
RUN mkdir -p /usr/local/lib/lua/5.2
COPY --from=build /app/lua/liblua5.2.so /usr/local/lib/liblua5.2.so
COPY --from=build /app/lua-zlib/libzlib52.so /usr/local/lib/lua/5.2/libzlib52.so
RUN ldconfig

COPY --from=build /app/EDCB /usr/local/src/EDCB
RUN apt-get update && \
  apt-get upgrade -y && \
  apt-get install -y --no-install-recommends \
    make \
    liblua5.2-0 \
    ffmpeg \
    # provisioning (edcbctl), health check
    python3 \
    # ps and pidwait in the entrypoint
    procps \
    tzdata && \
\
  # install EDCB. Hardware encoding drivers are not included: see hwaccel/intel/Dockerfile
  ( \
    cd /usr/local/src/EDCB/Document/Unix && \
    make install && \
    make install_extra \
  ) && \
  apt-get clean && \
  rm -rf /var/lib/apt/lists/*

# BonDriver_LinuxMirakc. Kept outside /usr/local/lib/edcb: the provisioning copies it
# there under one name per backend and kind, each with its own .ini
# (BonDriver resolves its .ini via dladdr on its own .so path, so copies are required).
COPY --from=build /app/BonDriver_LinuxMirakc/BonDriver_LinuxMirakc.so /usr/local/lib/edcb-bondriver/BonDriver_LinuxMirakc.so

# entrypoint, edcbctl and the provisioning (Python, standard library only)
COPY rootfs/ /
RUN python3 -m compileall -q /usr/local/lib/edcb-provision

# EpgTimerSrv is running; if HTTP is enabled, the first HttpPort accepts connections
HEALTHCHECK --interval=1m --timeout=15s --start-period=2m --retries=3 \
  CMD ["env", "PYTHONPATH=/usr/local/lib/edcb-provision", "python3", "-m", "edcb_provision.healthcheck"]

# 4510: TCP (EpgTimerNW etc.), 5510: HTTP, 5511: HTTPS, 5520 / 5521: EMWUI's SSE (HTTP / HTTPS)
EXPOSE 4510 5510 5511 5520 5521
ENTRYPOINT ["/entrypoint.sh"]
