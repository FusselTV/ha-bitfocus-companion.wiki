# Turn on Companion's REST API

The Home Assistant integration needs two things Companion does not do on its own. It needs a build
that has the REST API, which arrives in 5.1 and is only in beta builds so far. And it needs
`EXPERIMENTAL_ENABLE_REST_API=1` in the environment before Companion starts.

Find your platform below, then [check it worked](#check-it-worked).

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

The `main` tag follows the branch. To pin one build, use a commit tag such as
`5.1.0-9870-main-36224ad0d1`. All tags are on the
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

Install a beta build from [bitfocus.io/companion](https://bitfocus.io/companion), then:

```powershell
setx EXPERIMENTAL_ENABLE_REST_API 1
```

`setx` only reaches programs that start afterwards, so quit Companion from the tray icon and start
it again.

## macOS

Install a beta build from [bitfocus.io/companion](https://bitfocus.io/companion), then:

```bash
launchctl setenv EXPERIMENTAL_ENABLE_REST_API 1
```

Quit Companion completely and start it again. A reboot forgets this, so to keep it, start Companion
from a terminal instead:

```bash
EXPERIMENTAL_ENABLE_REST_API=1 open -a Companion
```

## Linux

Unpack a beta build from [bitfocus.io/companion](https://bitfocus.io/companion) and start it with
the variable set:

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
