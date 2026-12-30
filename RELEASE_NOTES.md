# NetBox v4.7.4 — ReadyStack release `v4.7.4-CE-ubuntu24.04-r14`

Generated 2026-12-30 from this release's build records and strategy. Statements that come from a single record name it in brackets; the others come from this release's strategy and build log.

## Release

- **Image:** `readystack/netbox:v4.7.4-CE-ubuntu24.04-r14` (linux/amd64). Index digest `sha256:7e44c61e3fa90cbf075cfa52227b8fbfc985662b75d8c57939bf523bb6d182fe` [`docs/provenance/LOCKED_DIGEST.txt`].
- **Image manifest digest:** `sha256:0d612b2bb4bc293132b996bf12a6efaafe42d3e20f15ff7b249aea74866f0994` [`TARGET_DIGEST.txt`].
- **Upstream:** NetBox v4.7.4 built from source at `v4.7.4` of https://github.com/netbox-community/netbox — upstream notes: https://github.com/netbox-community/netbox/releases/tag/v4.7.4 [`docs/provenance/BUILD_RECIPE.json`].
- **Base image:** none (`FROM scratch`): a chiselled Ubuntu 24.04 runtime, the files Canonical's chisel cut from Ubuntu's own packages (`vendored/chisel/slices.txt`, `vendored/chisel/packages.tsv`); runtime user `netbox`.
- **Build:** `source-rebuild-python`, compiled offline with `--network=none`.
- **Supersedes:** ReadyStack release `v4.7.4-CE-ubuntu24.04-r13`.

## What changed in this release

- Upstream version unchanged (v4.7.4); ReadyStack rebuild.
- NetBox v4.7.4 is unchanged from the release this supersedes (v4.7.4-CE-ubuntu24.04-r13); this release rebuilds it. Changes: libsqlite3-0 moves from 3.45.1-1ubuntu2.12 to 3.45.1-1ubuntu2.15 (USN-9927-1). Settings, ports and data volumes are those of v4.7.4-CE-ubuntu24.04-r13: replace the container with this image on the same volumes.

## Security status at release (measured 2026-12-30)

- **Docker Scout:** 0 fixable critical/high vulnerabilities; runs as `netbox` (non-root); SBOM + provenance attestations present (SPDX SBOM + SLSA v1) [`docs/provenance/SCOUT_VERDICT.json`].
- **OSV cross-check:** no fixable critical/high vulnerability beyond Docker Scout's findings.
- **Signature:** cosign signature verified by ReadyStack's release gate before publishing; check it yourself with `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/netbox:v4.7.4-CE-ubuntu24.04-r14` (signatures are recorded in the public Sigstore transparency log).
- **ReadyStack release check at release:** passed (ReadyStack's own test, not a Docker Scout grade). Vulnerabilities are disclosed every day and the image never changes, so it is re-checked daily, beside Docker Scout's own dated grade, at https://readystack.dev/queue.

## Reproducibility

Rebuilds offline from this archive to the identical image digest `sha256:0d612b2bb4bc293132b996bf12a6efaafe42d3e20f15ff7b249aea74866f0994`: run `./BUILD_OFFLINE.sh`, then `./VERIFY_OFFLINE.sh` (add `--online` to confirm the Docker Hub tag holds the same digest). Before publishing, ReadyStack rebuilt the kit with `./BUILD_OFFLINE.sh` and compared the result with the published digest [`docs/provenance/REPRO_VERIFICATION.json`], then ran `./BUILD_OFFLINE.sh` and `./VERIFY_OFFLINE.sh` from this archive (without `--online`).

## Validation

- 4 of 4 use cases passed (4 authored) against the running image [`docs/validation/test-results.json`].

## Known issues

- None found (reviewed by held semantic review (Claude) on 2026-12-30).

## Verify this archive

```
sha256sum -c CHECKSUMS.sha256
./BUILD_OFFLINE.sh && ./VERIFY_OFFLINE.sh --online
cosign verify --key https://readystack.dev/keys/cosign.pub readystack/netbox:v4.7.4-CE-ubuntu24.04-r14
```

ReadyStack records every signature in the public Sigstore transparency log (Rekor), so the command needs no extra flags.

