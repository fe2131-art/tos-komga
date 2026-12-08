# Komga for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[Komga](https://komga.org/) — an open-source media server for
comics, manga, magazines and eBooks: browse and read your
collection in the web interface — for TerraMaster NAS devices
running TOS 7.0+.

Single container with embedded SQLite. Packaged from the official
Komga Docker image on Docker Hub, `gotson/komga:1.30.3`
(package version is 1.30.3).

## License

Komga is licensed under the **MIT License** (see
`upstream-LICENSE.txt`). There is no commercial carve-out in the
shipped image.

## First run

Komga has **no default password and no pre-created account**. On
first start, open the web interface, claim the server and create
your administrator account there. Until the server is claimed,
anyone who can reach the port could claim it first, so claim it
promptly and keep it on a trusted LAN. After the claim, additional
accounts are created by the administrator only.

Put your comics, manga and eBooks in the `data/` subfolder of the
TOS data folder and add a library pointing at `/data` in the web
interface. The `config/` subfolder holds the embedded SQLite
databases, search index and logs. Back the whole TOS data folder
up with the rest of the NAS data.

Only the web interface port is published (18126 → 25600). OPDS,
Kobo and KOReader sync are upstream features of the same port.

## Package contents

The submitted package (`komga-fe2131art.tar.gz`, attached to this
repository's Releases) follows the TOS 7 Application Development
Guide: `config.ini`, `komga-fe2131art.lang`,
`komga-fe2131art.svg` and `docker-compose.yml` at the archive
root. Rebuild it deterministically with:

```bash
python3 build_packages.py
```

## Support

- Komga installation documentation:
  https://komga.org/docs/installation/docker
- Komga website: https://komga.org/
