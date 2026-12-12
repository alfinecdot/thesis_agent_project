# Jenkins 서버 이미지
# 파이프라인이 호스트의 Docker 데몬을 사용하도록 docker CLI와 compose 플러그인만 설치한다.
# (데몬은 마운트한 /var/run/docker.sock로 접속하며, 빌드 컨텍스트는 CLI가 tar로 전송하므로 동작한다.)
FROM jenkins/jenkins:lts

USER root

RUN apt-get update \
    && apt-get install -y --no-install-recommends git curl ca-certificates \
    && rm -rf /var/lib/apt/lists/*

# docker CLI (정적 바이너리)
RUN curl -fsSL https://download.docker.com/linux/static/stable/x86_64/docker-27.5.1.tgz \
    | tar xz --strip-components=1 -C /usr/local/bin docker/docker

# docker compose v2 플러그인
RUN mkdir -p /usr/local/lib/docker/cli-plugins \
    && curl -fsSL -o /usr/local/lib/docker/cli-plugins/docker-compose \
       "https://github.com/docker/compose/releases/download/v2.32.4/docker-compose-linux-x86_64" \
    && chmod +x /usr/local/lib/docker/cli-plugins/docker-compose

USER jenkins
