FROM debian:stable-slim

# deps
RUN apt-get update && apt-get install -y \
  curl unzip git xz-utils ca-certificates bash procps libglu1-mesa \
  && rm -rf /var/lib/apt/lists/*

# flutter sdk
ENV FLUTTER_HOME=/opt/flutter
RUN git clone https://github.com/flutter/flutter.git -b stable $FLUTTER_HOME
ENV PATH="$FLUTTER_HOME/bin:$PATH"

# pre-warm
RUN flutter doctor -v
