# Turn on Companion's REST API

The Home Assistant integration talks to Companion over a REST API that arrives in Companion 5.1 and
is off by default. Until 5.1 is released that means two steps: install a beta build, and set
`EXPERIMENTAL_ENABLE_REST_API=1` before Companion starts.

## Where beta builds come from

**Docker.** `ghcr.io/bitfocus/companion/companion`, no account needed.

**Windows, macOS and Linux.** [user.bitfocus.io/download](https://user.bitfocus.io/download).
Bitfocus asks you to create a free account before downloading, and says they do not share your
address or send spam.

**Companion Pi.** `sudo companion-update`, then pick a beta version from the list.

## Docker

Every commit is published as an image, so there is nothing to build.

```bash
docker run -d --name companion \
  -e EXPERIMENTAL_ENABLE_REST_API=1 \
  -p 8000:8000 -p 16622:16622 \
  ghcr.io/bitfocus/companion/companion:main
```

```yaml
services:
  companion:
    image: ghcr.io/bitfocus/companion/companion:main
    environment:
      EXPERIMENTAL_ENABLE_REST_API: "1"
    ports: ["8000:8000", "16622:16622"]
```

`main` is the newest build of the branch, so it has the REST API and everything merged since. To
pin one build instead, use a commit tag such as `5.1.0-9870-main-36224ad0d1`, which is the commit
that added the surfaces API. All tags are on the
[package page](https://github.com/bitfocus/companion/pkgs/container/companion%2Fcompanion).

## Companion Pi

```bash
sudo companion-update          # pick a beta version in the list
sudo systemctl edit companion  # add the two lines below, then save
```

```ini
[Service]
Environment=EXPERIMENTAL_ENABLE_REST_API=1
```

```bash
sudo systemctl restart companion
```

## Windows

```powershell
setx EXPERIMENTAL_ENABLE_REST_API 1
```

`setx` only reaches programs that start afterwards, so quit Companion from the tray icon and start
it again.

## macOS

```bash
launchctl setenv EXPERIMENTAL_ENABLE_REST_API 1
```

Quit Companion completely and start it again. A reboot forgets this, so to keep it, start Companion
from a terminal instead:

```bash
EXPERIMENTAL_ENABLE_REST_API=1 open -a Companion
```

## Linux

```bash
EXPERIMENTAL_ENABLE_REST_API=1 ./companion-launcher
```

As a service, use the same drop-in as Companion Pi.

## Check it worked

```bash
curl http://COMPANION-HOST:8000/api/v2/openapi.json
```

JSON means the API is on. A 404 or a page of HTML means it is not, so either the variable never
reached Companion or the build is too old.

If that works but Home Assistant still cannot connect, check the port. Companion's web interface is
8000, and 16622 is the satellite port.

---

[Integration](https://github.com/FusselTV/ha-bitfocus-companion) ·
[Report a problem](https://github.com/FusselTV/ha-bitfocus-companion/issues)
