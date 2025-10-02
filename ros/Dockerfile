FROM ros:humble-ros-core

# Use CycloneDDS for robust discovery on host network
ENV RMW_IMPLEMENTATION=rmw_cyclonedds_cpp

# (Optional) dev tools & colcon if you’ll build packages inside
RUN apt-get update && apt-get install -y --no-install-recommends \
      python3-colcon-common-extensions \
      nano less iproute2 \
      ros-humble-px4-msgs \
      && rm -rf /var/lib/apt/lists/*
      

# A workspace volume will be mounted at /work
WORKDIR /work

# Simple entrypoint to source ROS and keep the shell interactive
COPY entrypoint.sh /entrypoint.sh
RUN chmod +x /entrypoint.sh
ENTRYPOINT ["/entrypoint.sh"]
