# media

## Setup

1. `mkdir -p ~/cloud-data/sabnzbd/config ~/cloud-data/sonarr/config ~/cloud-data/lidarr/config ~/cloud-data/prowlarr/config ~/cloud-data/radarr/config ~/cloud-data/seerr/config`
1. [Prepare Seerr](#prepare-seerr) before starting the project.
1. `docker compose up -d`

## Prepare Seerr

On odroid, create the Seerr config directory before the first start. Do this
before running `bin/pull-updates` on an existing installation, since the script
can start Seerr when it updates a running Media project.

```sh
sudo install -d -m 0750 -o 1000 -g 1000 ~/cloud-data/seerr/config
```

Confirm that `seerr.${CLOUD_DOMAIN}` resolves to the private Traefik address.
Add an AdGuard rewrite if needed. Restrict access to the administrator during
setup, since the first Plex sign-in creates the Seerr owner. If other
users can reach the route, add an admin-only rule for the Seerr host before
Authelia's catch-all rule and set the router's
`traefik.http.routers.seerr.middlewares` label to `authelia@docker` before
starting Seerr.

## Configure Seerr

Start the [Plex project](../plex/) before running the Seerr setup wizard.

1. For an existing Media project, run `docker compose config --quiet` and
   `docker compose up -d seerr` from this directory with the usual environment
   loaded. Check `docker compose ps seerr` for a healthy container.
1. Open `https://seerr.${CLOUD_DOMAIN}`, select Plex, and sign in as the Plex
   server owner. Connect to `http://plex:32400`, select the movie and TV
   libraries, and run a full library scan. Set the Seerr application URL to
   `https://seerr.${CLOUD_DOMAIN}`.
1. Add `http://radarr:7878` and `http://sonarr:8989` as the default movie and TV
   services. Enter their API keys in Seerr, select the existing root folders and
   quality profiles, set Radarr's minimum availability, enable scans, and test
   both connections.
1. Keep **Enable Local Sign-In** on. Set a local password in the owner's profile
   and verify email-and-password login in a separate session. Then turn off
   Plex sign-in and new Plex sign-in under **Settings → Users**.
1. In **Users → Create Local User**, add each requester with an email address
   and a password. Grant request permission and keep approval with the
   administrator. Remove any temporary setup gate once these settings are in
   place.
1. Submit a movie and a series request from a local requester account. Check
   that both wait for approval and reach Radarr and Sonarr after approval.
   Verify they show as available in Seerr after import and a Plex library scan.

## Send Seerr notifications to ntfy

Use the [existing ntfy service](../ntfy/) on odroid. Create a publisher whose
token can write to the `seerr-requests` topic.

```sh
docker exec -it ntfy ntfy user add seerr
docker exec ntfy ntfy access seerr seerr-requests write-only
docker exec ntfy ntfy token add --label=seerr seerr
```

In Seerr, open **Settings → Notifications → ntfy.sh** and enable the agent.
Set **Server Root URL** to `http://ntfy`, **Topic** to `seerr-requests`, and
enable token authentication. Paste the token into Seerr's UI. Both containers
share the Docker `ntfy` network.

Subscribe to `seerr-requests` at `https://ntfy.${CLOUD_DOMAIN}` with an ntfy
account that can read the topic. Select the pending-approval event in Seerr,
send a test notification, and verify that a local user's request triggers an
alert. For hosted ntfy.sh, use `https://ntfy.sh` as the root URL with a private
topic reserved on that service and a token that can publish to it.

## Back up Seerr

Once the container exists, add `seerr` to `CONTAINERS` in the host's
`~/cloud-config/backups/backup.env`. The backup jobs stop the container while
Restic copies its SQLite database and settings. To restore, stop Seerr, restore
the full config directory, and verify its ownership is `1000:1000` before
starting the container. Remove `seerr` from `CONTAINERS` before removing the
container during a rollback.
