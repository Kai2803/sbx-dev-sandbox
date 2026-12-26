# syntax=docker/dockerfile:1
# Flutter + Android SDK on top of the base template. linux/amd64 only, no emulator.

ARG BASE=ghcr.io/kai2803/sbx-dev-sandbox:claude-code
FROM ${BASE}

ARG SANDBOX_USER=agent
ARG CMDLINE_TOOLS_BUILD=15859902
ARG ANDROID_PLATFORM=36
ARG BUILD_TOOLS_VERSION=36.0.0
ARG FLUTTER_CHANNEL=stable

USER root
RUN apt-get update && apt-get install -y --no-install-recommends \
      zip xz-utils libglu1-mesa tmux \
 && rm -rf /var/lib/apt/lists/* \
 && install -d -o ${SANDBOX_USER} -g ${SANDBOX_USER} /opt/android-sdk /opt/flutter

ENV ANDROID_HOME=/opt/android-sdk
ENV PATH=/opt/flutter/bin:/opt/android-sdk/cmdline-tools/latest/bin:/opt/android-sdk/platform-tools:${PATH}

# Also for the shells Claude Code starts
RUN printf '%s\n' \
      'export ANDROID_HOME=/opt/android-sdk' \
      'export PATH=/opt/flutter/bin:/opt/android-sdk/cmdline-tools/latest/bin:/opt/android-sdk/platform-tools:$PATH' \
      >> /etc/sandbox-persistent.sh

# Append to the base description, don't replace it
COPY context.md /tmp/flutter-context.md
RUN cat /tmp/flutter-context.md >> /etc/claude-code/CLAUDE.md && rm /tmp/flutter-context.md

USER ${SANDBOX_USER}

RUN curl -fsSL -o /tmp/clt.zip \
      "https://dl.google.com/android/repository/commandlinetools-linux-${CMDLINE_TOOLS_BUILD}_latest.zip" \
 && unzip -q /tmp/clt.zip -d /tmp/clt \
 && mkdir -p "$ANDROID_HOME/cmdline-tools" \
 && mv /tmp/clt/cmdline-tools "$ANDROID_HOME/cmdline-tools/latest" \
 && rm -rf /tmp/clt /tmp/clt.zip

# Accepts the Android SDK licenses
RUN yes | sdkmanager --licenses >/dev/null \
 && sdkmanager "platform-tools" "platforms;android-${ANDROID_PLATFORM}" "build-tools;${BUILD_TOOLS_VERSION}"

# No --depth 1: Flutter derives its version from git tags
RUN git clone -b "${FLUTTER_CHANNEL}" --single-branch https://github.com/flutter/flutter.git /opt/flutter \
 && flutter config --no-analytics --jdk-dir /opt/jdk-17 \
 && flutter precache --android \
 && flutter --version

