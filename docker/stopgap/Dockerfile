# syntax=docker/dockerfile:1
# Stopgap CI image: the data that DATA (an earlier joewiz/hsg-project build)
# already installed, run by the eXist of BASE. Nothing is reinstalled, and the
# data is not copied either: the image is DATA's layers, unchanged, plus BASE's
# eXist in small layers on top. A copy of the data (about 21 GB a platform) ran
# a hosted runner out of disk.
#
# BASE's jars go into their own directory, and CLASSPATH points there, so none
# of DATA's older jars are loaded (a layer cannot delete them). Both images run
# the same JDK and the same launcher configuration, and use Lucene 10.6.0, so
# the indexes open unchanged.
ARG BASE=duncdrum/existdb:experimental
ARG DATA=joewiz/hsg-project:latest

FROM ${BASE} AS base

FROM ${DATA}
COPY --link --from=base /exist/lib /exist/lib-current
COPY --link --from=base /exist/etc /exist/etc
COPY --link --from=base /exist/schema /exist/schema
COPY --link --from=base /exist/onnx-models /exist/onnx-models
COPY --link --from=base /exist/healthcheck /exist/healthcheck
ENV CLASSPATH=/exist/lib-current/*

LABEL org.opencontainers.image.title="hsg-project" \
      org.opencontainers.image.description="eXist-db pre-populated with the History at State (HSG) packages (CI stopgap: data carried onto a newer eXist)" \
      org.opencontainers.image.source="https://github.com/HistoryAtState/hsg-project"

HEALTHCHECK --interval=10s --timeout=30s --start-period=60s --retries=3 \
    CMD ["java", "org.exist.start.Main", "client", "--no-gui", "--user", "guest", "--password", "guest", "--xpath", "system:get-version()"]
