FROM ubuntu:22.04

# Build deps
RUN apt-get update && apt-get install -y --no-install-recommends \
      ca-certificates git build-essential cmake pkg-config \
      libasio-dev libtinyxml2-dev \
    && update-ca-certificates \
    && rm -rf /var/lib/apt/lists/*

# Build Micro XRCE-DDS Agent
WORKDIR /opt
RUN git clone --depth=1 --branch v3.0.1 https://github.com/eProsima/Micro-XRCE-DDS-Agent.git
WORKDIR /opt/Micro-XRCE-DDS-Agent/build
RUN cmake .. -DCMAKE_BUILD_TYPE=Release && make -j"$(nproc)" && make install && ldconfig
RUN ldconfig

# Runtime: minimal
CMD ["MicroXRCEAgent", "serial", "--dev", "/dev/serial0", "-b", "921600"]
