# syntax=docker/dockerfile:1
# Stopgap CI image: the eXist of BASE with the data that DATA (an earlier
# joewiz/hsg-project build) already installed, copied over as is. Nothing is
# reinstalled, so it builds in minutes on any platform. Both images use
# Lucene 10.6.0, so the indexes open unchanged.
ARG BASE=duncdrum/existdb:experimental
ARG DATA=joewiz/hsg-project:latest

FROM ${DATA} AS data

FROM ${BASE}
COPY --from=data /exist/autodeploy/ /exist/autodeploy/
COPY --from=data --exclude=**/write.lock /exist/data /exist/data

LABEL org.opencontainers.image.title="hsg-project" \
      org.opencontainers.image.description="eXist-db pre-populated with the History at State (HSG) packages (CI stopgap: data carried onto a newer eXist)" \
      org.opencontainers.image.source="https://github.com/HistoryAtState/hsg-project"

HEALTHCHECK --interval=10s --timeout=30s --start-period=60s --retries=3 \
    CMD ["java", "org.exist.start.Main", "client", "--no-gui", "--user", "guest", "--password", "guest", "--xpath", "system:get-version()"]
