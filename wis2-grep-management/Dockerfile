###############################################################################
#
# Licensed to the Apache Software Foundation (ASF) under one
# or more contributor license agreements.  See the NOTICE file
# distributed with this work for additional information
# regarding copyright ownership.  The ASF licenses this file
# to you under the Apache License, Version 2.0 (the
# "License"); you may not use this file except in compliance
# with the License.  You may obtain a copy of the License at
#
#   https://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing,
# software distributed under the License is distributed on an
# "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
# KIND, either express or implied.  See the License for the
# specific language governing permissions and limitations
# under the License.
#
###############################################################################

FROM ubuntu:resolute

LABEL maintainer="tomkralidis@gmail.com"

ENV TZ="Etc/UTC" \
    DEBIAN_FRONTEND="noninteractive" \
    DEBIAN_PACKAGES="bash curl git python3-pip python3-setuptools python3-venv sudo vim" \
    HOME=/app

# copy the app
COPY ./ /app

RUN apt-get update -y && \
    apt-get upgrade -y && \
    # install dependencies
    apt-get install -y ${DEBIAN_PACKAGES} && \
    python3 -m venv --system-site-packages /venv && \
    # install wis2-grep
    cd /app && \
    /venv/bin/pip3 install -e . && \
    /venv/bin/pip3 install -e ".[backend]" && \
    chmod +x /app/docker/entrypoint.sh && \
    # cleanup
    apt autoremove -y && \
    apt-get -q clean && \
    rm -f /usr/bin/pebble && \
    rm -rf /var/lib/apt/lists/*

RUN useradd -u 1001 -g 0 wis2-grep && \
    chgrp -R 0 /app && \
    chmod -R g=u /app

USER 1001

ENTRYPOINT [ "/app/docker/entrypoint.sh" ]
