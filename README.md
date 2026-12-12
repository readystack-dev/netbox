[![ReadyStack](https://readystack.dev/logo.svg)](https://readystack.dev)

**Stable, Open-source Releases, Automated** · [readystack.dev](https://readystack.dev)

[![Docker Hub](https://img.shields.io/badge/Docker%20Hub-readystack%2Fnetbox-2496ED?logo=docker&logoColor=white)](https://hub.docker.com/r/readystack/netbox) [![Docker pulls](https://img.shields.io/docker/pulls/readystack/netbox)](https://hub.docker.com/r/readystack/netbox)

# NetBox: ReadyStack build kit

The offline build kit for the Docker image `readystack/netbox:v4.7.4-CE-ubuntu24.04-r10`. It holds what the image is built from (upstream source, base images, toolchain, pinned dependencies) and the documents, so the image can be rebuilt with no network access (`docker build --network=none`).

- Release: [v4.7.4-CE-ubuntu24.04-r10](https://github.com/readystack-dev/netbox/releases/tag/v4.7.4-CE-ubuntu24.04-r10)
- Image: [`docker.io/readystack/netbox:v4.7.4-CE-ubuntu24.04-r10`](https://hub.docker.com/r/readystack/netbox/tags), manifest digest `sha256:0249fe26d817cfd7a8283bad8ebca77c80a382d8eb7b1a2fb2fbaf475bd3b83b`
- Product page: https://readystack.dev/products/netbox
- Defects: this repository's Issues (defects recorded from 25 November 2026 on) and https://readystack.dev/defects.html?product=netbox

## The image

ONE product container (supervisord runs the gunicorn web server [:8080] + an RQ worker, which also runs NetBox's scheduled system jobs such as daily housekeeping) PLUS two required datastore sidecars the customer provides: a PostgreSQL server (15 or later — NetBox 4.7 drops PostgreSQL 14 support and needs the trusted `ltree` extension, installed automatically on first migrate) and a Redis instance (6.0 or later; used for both the task queue and caching). NOT a single self-contained image — NetBox is multi-service.

## Who uses NetBox and why

Network engineers and data centre operators who need an accurate record of their network infrastructure.

NetBox is a source of truth for network infrastructure. It models sites, racks, devices, cables, IP addresses, VLANs and circuits, and makes that data available through APIs to automation and monitoring tools.

A typical use: A network team tracks IP addresses in a spreadsheet and rack layouts in diagrams that drift out of date. In NetBox they record every site, rack, device, cable and prefix in one place, and their automation scripts read the intended state through the API instead of guessing it.

From the upstream project's own description: https://github.com/netbox-community/netbox, https://netboxlabs.com/docs/netbox/.

NetBox is distributed under its upstream licence (Apache-2.0); the kit contains upstream's source under that licence, and each vendored component under its own.

## Download

From the [v4.7.4-CE-ubuntu24.04-r10 release](https://github.com/readystack-dev/netbox/releases/tag/v4.7.4-CE-ubuntu24.04-r10): `ReadyStack-netbox-v4.7.4-CE-ubuntu24.04-r10.tar.gz` (681.1 MB), SHA-256 `ed609d9d08d00c5196c014188852e5c1672912ed3be84b4127c707a4e54dfdd3`.

```sh
sha256sum --check --ignore-missing SHA256SUMS
```

## Verify and rebuild

The rebuild statement is signed with the ReadyStack release key. Check the signature before you rely on it:

```sh
cosign verify-blob --key https://readystack.dev/keys/cosign.pub \
  --bundle ReadyStack-netbox-v4.7.4-CE-ubuntu24.04-r10.rebuild.json.sigstore ReadyStack-netbox-v4.7.4-CE-ubuntu24.04-r10.rebuild.json
```

Unpack with `-p` so file modes are kept, then follow the kit's own README.md and docs/REBUILD.md:

```sh
tar -xpzf ReadyStack-netbox-v4.7.4-CE-ubuntu24.04-r10.tar.gz
cd v4.7.4-CE-ubuntu24.04-r10
less README.md docs/REBUILD.md
```

The build trail (`ReadyStack-netbox-v4.7.4-CE-ubuntu24.04-r10.trail.json`, signed the same way, and its Markdown copy) records how this release was built and checked.

## This repository

`recipe/` holds the kit's recipe files (Dockerfiles, build scripts, pins) as published at https://readystack.dev/products/netbox/recipe. The complete kit is the release download. Each release is a tag here. How to report a vulnerability: [SECURITY.md](SECURITY.md).

## About ReadyStack

**Stable, Open-source Releases, Automated.** ReadyStack releases popular open-source apps every week with every available critical and high security fix applied, plus full documentation, reference data, tests and a build recipe that recreates each release bit-for-bit. Each release is rebuilt from its pinned inputs with the network off, checked against its published digest, signed, and scanned and graded again every day. The images and build kits are free, and ReadyStack is soon to be a nonprofit.

[readystack.dev](https://readystack.dev) · [All products](https://readystack.dev/products.html) · [Build kits on GitHub](https://github.com/readystack-dev) · [Defect log](https://readystack.dev/defects.html) · contact@readystack.dev

— ReadyStack · https://readystack.dev
