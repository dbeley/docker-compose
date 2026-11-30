# SiteWatcher

[SiteWatcher](https://github.com/NikKurkov/sitewatcher) checks website uptime,
response times, TLS certificates and domain registration expiry.

Copy `env.example` to `.env` and set the Traefik network and domain.
The example uses this repository's `secure` entrypoint and `le` resolver.
The worker stays off the external proxy network.

```sh
docker compose up -d --wait
docker compose exec web sitewatcher setup
```

Open `https://sitewatcher.<your-domain>` to sign in. Web and worker share the
`sitewatcher-data` volume, which contains the settings and monitoring history.
