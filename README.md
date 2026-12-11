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

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network. Privacy policy URL: https://github.com/fe2131-art/tos-komga#privacy-policy

## Third-party API disclosure

Third-party API disclosure: this packaging adds no third-party API calls, analytics or telemetry of its own. Any external connections are made by the upstream application itself as part of its own features (such as integrations, notifications or update checks that the user configures or enables), sending only the data needed for those features to the destinations involved; see the upstream documentation linked above for details.
