# The LMS updater: the Docker CLI with Compose, git, and the update loop. It drives the host's
# Docker through the mounted socket and the repo mounted at its own path (see docker-compose.yml).
FROM docker:29.10.1-cli@sha256:4e60c31615e83523afbb59773b25d055c0da9edcd5f80a4c6a6eebad49de1a25
# openssh-keygen: git checks the commits' SSH signatures with it (update.sh, signed deploys).
RUN apk add --no-cache bash git curl jq tzdata coreutils openssh-keygen \
  && git config --system --add safe.directory '*'
# It runs as the checkout's owner (docker-compose.yml), who needs a name here: ssh-keygen, which
# checks the signatures, refuses to run for a user id without one.
ARG LMS_UID=1000
ARG LMS_GID=1000
RUN getent passwd "$LMS_UID" >/dev/null || echo "lms:x:$LMS_UID:$LMS_GID:LMS updater:/tmp:/sbin/nologin" >>/etc/passwd
COPY update.sh /usr/local/bin/lms-update
RUN chmod +x /usr/local/bin/lms-update
ENTRYPOINT ["lms-update"]
