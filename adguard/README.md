# Adguard Home

For private network DNS resolution.

1.  `$ mkdir -p ~/cloud-data/adguard/work ~/cloud-data/adguard/conf ~/cloud-data/adguard/tailscale`
1.  `$ cp .env.tmpl .env`
1.  `$ docker-compose up -d app proxy`
1.  Open [Adguard Home](http://adguard.noizwaves.cloud) and set it up
1.  Start [syncing to waypoint-one](#syncing-to-waypoint-one)

## Syncing to waypoint-one

[adguardhome-sync](https://github.com/bakito/adguardhome-sync) copies settings from odroid to
waypoint-one every 10 minutes and whenever it starts. Make changes on odroid: synced settings
changed directly on waypoint-one are overwritten. DHCP and TLS settings are not synced.

1.  Export any settings on waypoint-one worth keeping
1.  Fill in `.env` with waypoint-one's address and the login for each Adguard Home
1.  `$ docker-compose up -d sync`
1.  Check the result with `$ docker-compose logs sync`

To change what is synced, edit [sync.yaml](./sync.yaml) then run
`$ docker-compose up -d --force-recreate sync`.
