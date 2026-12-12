# syntax=docker/dockerfile:1
#
# eXist-db pre-populated with the History at State (HSG) packages, published
# as joewiz/hsg-project. Adapted from Jinntec/hsg-project's Dockerfile.
#
# Installing the data packages, above all frus-tei's full FRUS corpus, takes
# hours. So:
# - The data is installed in its own stage, cached until a data package
#   changes. The hsg-jinks app, refreshed on every scheduled build, is
#   installed in a later, short stage on top of it.
# - Both install stages run on the build machine's own platform
#   ($BUILDPLATFORM). eXist's data files don't depend on the CPU
#   architecture, so each platform's image only copies the installed data onto
#   that platform's eXist: nothing is installed under emulation, and the
#   corpus is installed once for all platforms.

ARG EXISTDB_VERSION=experimental
ARG BUILDER_IMAGE=ghcr.io/eeditiones/builder:latest
ARG PUBLISHER_LIB_VERSION=6.1.2
ARG JINKS_TEMPLATES_VERSION=1.4.2
ARG CRYPTO_VERSION=7.0.0
# Changes on every scheduled build, to fetch the latest hsg-jinks release.
ARG CACHE_DATE=static

# DOWNLOADS
FROM --platform=$BUILDPLATFORM ${BUILDER_IMAGE} AS data-xars
ARG PUBLIC_REPO=https://exist-db.org/exist/apps/public-repo/public
ARG HSG_GIT=https://github.com/HistoryAtState
ARG PUBLISHER_LIB_VERSION
ARG JINKS_TEMPLATES_VERSION
ARG CRYPTO_VERSION
WORKDIR /tmp/deps
# The libraries hsg-jinks needs, numbered so autodeploy installs them first
ADD --link ${PUBLIC_REPO}/expath-crypto-module-${CRYPTO_VERSION}.xar 001-crypto.xar
ADD --link ${PUBLIC_REPO}/tei-publisher-lib-${PUBLISHER_LIB_VERSION}.xar 002-tp-lib.xar
ADD --link ${PUBLIC_REPO}/jinks-templates-${JINKS_TEMPLATES_VERSION}.xar 003-ji-tmpl.xar
# The data packages: each is downloaded again only when its latest release changes
ADD --link ${HSG_GIT}/gsh/releases/latest/download/gsh.xar gsh.xar
ADD --link ${HSG_GIT}/carousel/releases/latest/download/carousel.xar carousel.xar
ADD --link ${HSG_GIT}/aws.xq/releases/latest/download/aws-xq.xar aws-xq.xar
ADD --link ${HSG_GIT}/administrative-timeline/releases/latest/download/administrative-timeline.xar administrative-timeline.xar
ADD --link ${HSG_GIT}/conferences/releases/latest/download/conferences.xar conferences.xar
ADD --link ${HSG_GIT}/frus-history/releases/latest/download/frus-history.xar frus-history.xar
ADD --link ${HSG_GIT}/hac/releases/latest/download/hac.xar hac.xar
ADD --link ${HSG_GIT}/milestones/releases/latest/download/milestones.xar milestones.xar
ADD --link ${HSG_GIT}/other-publications/releases/latest/download/other-publications.xar other-publications.xar
ADD --link ${HSG_GIT}/pocom/releases/latest/download/pocom.xar pocom.xar
ADD --link ${HSG_GIT}/rdcr/releases/latest/download/rdcr.xar rdcr.xar
ADD --link ${HSG_GIT}/tags/releases/latest/download/tags.xar tags.xar
ADD --link ${HSG_GIT}/travels/releases/latest/download/travels.xar travels.xar
ADD --link ${HSG_GIT}/visits/releases/latest/download/visits.xar visits.xar
ADD --link ${HSG_GIT}/wwdai/releases/latest/download/wwdai.xar wwdai.xar
ADD --link ${HSG_GIT}/frus-tei/releases/latest/download/frus-tei.xar frus-tei.xar

FROM --platform=$BUILDPLATFORM ${BUILDER_IMAGE} AS app-xar
ARG CACHE_DATE
WORKDIR /tmp/app
RUN --mount=type=secret,id=GIT_AUTH_TOKEN,env=GH_TOKEN \
    : "${CACHE_DATE}" \
    && gh release download -R HistoryAtState/hsg-jinks -p 'hsg-jinks-*.xar' -O hsg-jinks.xar

# INSTALL, on the build machine's platform
# The data install: hours, cached until a data package changes.
FROM --platform=$BUILDPLATFORM duncdrum/existdb:${EXISTDB_VERSION} AS data
COPY --from=data-xars /tmp/deps/*.xar /exist/autodeploy/
RUN [ "java", "org.exist.start.Main", "client", "--no-gui", "-l", "-u", "admin", "-P", "", "-x", "system:get-version()" ]

# The app install: minutes, on top of the installed data.
FROM data AS app
# Lucene's write.lock files stay behind from the data stage, and in this new
# layer their timestamps differ from what Lucene recorded, so eXist refuses to
# open its indexes ("Underlying file changed by an external force"). Without
# the files, Lucene creates fresh ones.
RUN rm -f /exist/autodeploy/*.xar && find /exist/data -name write.lock -delete
COPY --from=app-xar /tmp/app/hsg-jinks.xar /exist/autodeploy/004-hsg-jinks.xar
RUN [ "java", "org.exist.start.Main", "client", "--no-gui", "-l", "-u", "admin", "-P", "", "-x", "system:get-version()" ]

# The image, for each target platform: that platform's eXist with the
# installed data copied in. autodeploy keeps every xar, as before, so a
# container started on an empty data volume installs them all itself.
FROM duncdrum/existdb:${EXISTDB_VERSION}
COPY --link --from=data-xars /tmp/deps/*.xar /exist/autodeploy/
COPY --link --from=app-xar /tmp/app/hsg-jinks.xar /exist/autodeploy/004-hsg-jinks.xar
COPY --link --from=app --exclude=**/write.lock /exist/data /exist/data

LABEL org.opencontainers.image.title="hsg-project" \
      org.opencontainers.image.description="eXist-db pre-populated with the History at State (HSG) packages" \
      org.opencontainers.image.source="https://github.com/HistoryAtState/hsg-project" \
      org.opencontainers.image.url="https://github.com/HistoryAtState/hsg-project"

HEALTHCHECK --interval=10s --timeout=30s --start-period=60s --retries=3 \
    CMD ["java", "org.exist.start.Main", "client", "--no-gui", "--user", "guest", "--password", "guest", "--xpath", "system:get-version()"]
