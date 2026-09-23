# Turn on Companion's REST API

The Home Assistant integration talks to Companion over a REST API. The API arrives in Companion 5.1
and is off by default. Until 5.1 is released you need a beta build. Then you switch the API on and
create an API key.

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
  -p 8000:8000 -p 16622:16622 \
  ghcr.io/bitfocus/companion/companion:main
```

```yaml
services:
  companion:
    image: ghcr.io/bitfocus/companion/companion:main
    ports: ["8000:8000", "16622:16622"]
```

`main` is the newest build of the branch. To pin one build instead, use a commit tag such as
`5.1.0-9918-main-25284deb98`. All tags are on the
[package page](https://github.com/bitfocus/companion/pkgs/container/companion%2Fcompanion).

## Switch the API on and create a key

1. Open Companion's web interface, usually on port 8000.
2. Go to **Settings → Protocols** and turn on **REST API**. It works at once, with no restart.
3. Below the switch, click the **+** button of the key table. Give the key a name and the scopes
   `read`, `write` and `connections`.
4. Copy the key. Companion shows it only once. Home Assistant asks for it as the API token.

Without `connections`, Home Assistant gets the surfaces but not the connections. Without `write`,
it can read everything but change nothing.

If there is no REST API switch under Protocols, the build is too old.

## Check it worked

```bash
curl http://COMPANION-HOST:8000/api/v2/openapi.json
```

A long document that starts with `{"openapi"` means the API is on. An error with `API_DISABLED`
means the switch is off. A 404 or a page of HTML means the build is too old.

If that works but Home Assistant still cannot connect, check the port. Companion's web interface is
8000, and 16622 is the satellite port.

---

[Integration](https://github.com/FusselTV/ha-bitfocus-companion) ·
[Report a problem](https://github.com/FusselTV/ha-bitfocus-companion/issues)
