# Immich

1. On ODROID, run `mkdir -p ~/cloud-data/immich/{model-cache,postgres,redis,server-cache,tailscale,upload}` as the deployment user. The server cache must be writable by UID/GID `1000:1000`.
1. Create a `.env` file from https://github.com/immich-app/immich/blob/main/docker/example.env
1. `docker-compose up -d`
1. Open [Immich](https://immich.noizwaves.cloud)
