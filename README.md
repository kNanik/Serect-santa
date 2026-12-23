# Serect-santa 🎅

A Secret Santa (hat draw) application for ServiceNow. Install it on your instance, share one link with your team, and draw names.

## Features
- Public portal page: join with a name, location, PIN and optional wishlist
- Private reveal of your match using name and PIN
- Matching within each location; locations are configurable
- Organizer tab: set the announced draw date, draw, reset and manage organizers
- Salted PIN hashes and a temporary lock after repeated wrong PINs

> **Status:** v1.1.0 has not yet been verified on a live ServiceNow instance. Try it on a developer instance first, and read the [known limitations](docs/security.md).

## Quick start
1. Download [`update-set/secret_santa_v1.1.0.xml`](update-set/secret_santa_v1.1.0.xml).
2. Import, preview and commit it: [Installation](docs/installation.md).
3. Set your locations: [Configuration](docs/configuration.md).
4. Share `https://<instance>.service-now.com/x_widi_secret_sa_0_secret_santa.do`

## Documentation
| Guide | For |
|---|---|
| [Installation](docs/installation.md) | Admins |
| [Configuration](docs/configuration.md) | Admins and organizers |
| [User guide](docs/user-guide.md) | Participants and organizers |
| [Troubleshooting](docs/troubleshooting.md) | Everyone |
| [Security and limitations](docs/security.md) | Admins |

## License
[MIT](LICENSE)
