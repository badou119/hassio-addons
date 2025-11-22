ARG BUILD_FROM=ghcr.io/home-assistant/amd64-base:latest
FROM $BUILD_FROM

# install bash
RUN apk add --no-cache bash

# download OpenFloorPlan release
ADD https://github.com/erebe/openfloorplan/releases/latest/download/openfloorplan.tar.gz /tmp/ofp.tar.gz

# extract files
RUN mkdir -p /opt/openfloorplan \
    && tar -xzf /tmp/ofp.tar.gz -C /opt/openfloorplan \
    && rm /tmp/ofp.tar.gz

COPY run.sh /run.sh
RUN chmod +x /run.sh

CMD ["/run.sh"]
