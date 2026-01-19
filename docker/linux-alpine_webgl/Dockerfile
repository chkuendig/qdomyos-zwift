# Define build image
FROM alpine:3.18 AS build

# Install essential build dependencies
RUN apk add --no-cache \
    git \
    ca-certificates \
    qt5-qtbase-dev \
    qt5-qtconnectivity-dev \
    qt5-qtdeclarative-dev \
    qt5-qtquickcontrols2-dev \
    qt5-qtcharts-dev \
    qt5-qtnetworkauth-dev \
    qt5-qtwebsockets-dev \
    qt5-qtspeech-dev \
    qt5-qtlocation-dev \
    qt5-qtmultimedia-dev \
    g++ \
    make \
    wget \
    unzip


# Define runtime image        
FROM alpine:3.18 AS runtime

# Install essential runtime dependencies
RUN apk add --no-cache \
    qt5-qtbase \
    qt5-qtbase-x11 \
    qt5-qtconnectivity \
    qt5-qtdeclarative \
    qt5-qtquickcontrols \
    qt5-qtquickcontrols2 \
    qt5-qtcharts \
    qt5-qtnetworkauth \
    qt5-qtwebsockets \
    qt5-qtspeech \
    qt5-qtlocation \
    qt5-qtmultimedia \
    qt5-qtgraphicaleffects \
    qt5-qtsvg \
    bluez \
    dbus \
    mesa-gl \
    mesa-dri-gallium \
    mesa-egl \
    libstdc++ \
    ttf-dejavu \
    fontconfig


# Stage 1: Build
FROM build AS builder

# Define variables for Qt versions - MUST match Alpine's Qt version (5.15.9)
ARG QT_VERSION=5.15
ARG QT_SUBVERSION=5.15.9
ARG QT_WEBPLUGIN_NAME=qtwebglplugin-everywhere-opensource-src

# Build WebGL plugin from matching Qt version
WORKDIR /usr/local/src
RUN wget https://download.qt.io/archive/qt/${QT_VERSION}/${QT_SUBVERSION}/submodules/${QT_WEBPLUGIN_NAME}-${QT_SUBVERSION}.zip \
    && unzip ${QT_WEBPLUGIN_NAME}-${QT_SUBVERSION}.zip \
    && mv *-${QT_SUBVERSION} qtwebglplugin-everywhere \
    && cd qtwebglplugin-everywhere \
    && qmake \
    && make

# Clone the project and build it
WORKDIR /usr/local/src
RUN git clone --recursive https://github.com/cagnulein/qdomyos-zwift.git
WORKDIR /usr/local/src/qdomyos-zwift
RUN git submodule update --init src/smtpclient/ \
    && git submodule update --init src/qmdnsengine/ \
    && git submodule update --init tst/googletest/
WORKDIR /usr/local/src/qdomyos-zwift/src
RUN qmake qdomyos-zwift.pro \
    && make -j4


# Stage 2: Runtime
FROM runtime

# Copy the built binary to /usr/local/bin
COPY --from=builder /usr/local/src/qdomyos-zwift/src/qdomyos-zwift /usr/local/bin/qdomyos-zwift

# Copy WebGL plugin to the appropriate location
COPY --from=builder /usr/local/src/qtwebglplugin-everywhere/plugins/platforms/libqwebgl.so /usr/lib/qt5/plugins/platforms/libqwebgl.so

# Create startup script that initializes D-Bus and runs the app
RUN echo '#!/bin/sh' > /entrypoint.sh && \
    echo 'mkdir -p /run/dbus' >> /entrypoint.sh && \
    echo 'if [ ! -e /run/dbus/system_bus_socket ]; then' >> /entrypoint.sh && \
    echo '    dbus-daemon --system --fork 2>/dev/null || true' >> /entrypoint.sh && \
    echo 'fi' >> /entrypoint.sh && \
    echo 'exec qdomyos-zwift "$@"' >> /entrypoint.sh && \
    chmod +x /entrypoint.sh

# Expose the WebGL port
EXPOSE 8080

ENTRYPOINT ["/entrypoint.sh"]
# Set the default command to run the application with WebGL
CMD ["-qml", "-platform", "webgl:port=8080"]
