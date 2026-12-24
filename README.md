# minio-client Docker Image

[![Publish Docker Image](https://github.com/heyvaldemar/minio-client-docker/actions/workflows/publish.yml/badge.svg?branch=main)](https://github.com/heyvaldemar/minio-client-docker/actions/workflows/publish.yml)
[![Docker Pulls](https://img.shields.io/docker/pulls/heyvaldemar/minio-client.svg)](https://hub.docker.com/r/heyvaldemar/minio-client)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/heyvaldemar/minio-client-docker/badge)](https://scorecard.dev/viewer/?uri=github.com/heyvaldemar/minio-client-docker)
[![OpenSSF Best Practices](https://www.bestpractices.dev/projects/17385/badge)](https://www.bestpractices.dev/projects/17385)
[![Licences: MIT, mc AGPL-3.0](https://img.shields.io/badge/licences-MIT%20%7C%20mc%20AGPL--3.0-blue.svg)](#licences)

mc, the MinIO Client, from its last release, rebuilt every week, signed, and laid out like `bitnami/minio-client`, so a Job, a compose service or a script written for that image runs on this one unchanged. Not affiliated with or endorsed by MinIO, Inc. or Broadcom.

Checked 2026-11-09:

- `bitnami/minio-client` has no tags left. Its last versioned Debian image lives on, frozen since 2025-08-19, as `bitnamilegacy/minio-client:2025.7.21-debian-12-r3`; that repository counted 971,594 pulls.
- MinIO archived [minio/mc](https://github.com/minio/mc) after RELEASE.2025-08-13T08-35-41Z, and `minio/mc` on Docker Hub returns 404.
- The client command in the NOTES of Bitnami's last MinIO chart, bitnamicharts/minio 17.0.21, fails as published: its `clientImage` tag no longer exists. With an image that does exist, it still fails. `-- admin info minio` hands `admin` to Bitnami's entrypoint as the program to run, so the working form names `run.sh`, as in the examples below.

```bash
# mc through Bitnami's run.sh: the MINIO_SERVER_* variables set an alias called `minio` first
docker run --rm \
  -e MINIO_SERVER_HOST=minio.example.internal \
  -e MINIO_SERVER_ROOT_USER -e MINIO_SERVER_ROOT_PASSWORD \
  heyvaldemar/minio-client:latest /opt/bitnami/scripts/minio-client/run.sh mb --ignore-existing minio/backups

# which mc this is, how it was built, and which Go modules were raised
docker run --rm --entrypoint cat heyvaldemar/minio-client:latest /opt/bitnami/minio-client/build.txt
```

A Kubernetes Job, configured from a Secret:

```yaml
containers:
  - name: make-bucket
    image: heyvaldemar/minio-client:2025.8.13
    args: ["/opt/bitnami/scripts/minio-client/run.sh", "mb", "--ignore-existing", "minio/backups"]
    env:
      - {name: MINIO_SERVER_HOST, value: minio}
      - name: MINIO_SERVER_ROOT_USER
        valueFrom: {secretKeyRef: {name: minio, key: root-user}}
      - name: MINIO_SERVER_ROOT_PASSWORD
        valueFrom: {secretKeyRef: {name: minio, key: root-password}}
    securityContext: {readOnlyRootFilesystem: true, allowPrivilegeEscalation: false, capabilities: {drop: [ALL]}}
    volumeMounts:
      - {name: mc, mountPath: /.mc}     # an emptyDir: where mc keeps the alias
```

In bitnamicharts/minio, `clientImage` takes the same values: `registry: docker.io`, `repository: heyvaldemar/minio-client`, `tag: "2025.8.13"`, with `global.security.allowInsecureImages: true`, the switch Bitnami's charts need for an image from outside their catalogue.

## Tags

| Tag | What it is | Moves |
|---|---|---|
| `2025.8.13` | mc RELEASE.2025-08-13T08-35-41Z | every week and on every change here, with Debian's security updates, Go's, and the Go modules' |
| `latest` | the same image | as `2025.8.13` |

Every tag moves, so a pinned tag keeps receiving security fixes. For an image that never changes, pin its digest:

```bash
docker buildx imagetools inspect heyvaldemar/minio-client:2025.8.13 --format '{{.Manifest.Digest}}'
```

Images are `linux/amd64` and `linux/arm64`, on Debian 13.

## What this is, and what it is not

A rebuild of the last mc release, RELEASE.2025-08-13T08-35-41Z at commit [`7394ce0`](https://github.com/minio/mc/tree/7394ce0dd2a80935aded936b09fa12cbb3cb8096), built with a current Go and with the Go modules listed in [`patches/mc-go-modules.patch`](patches/mc-go-modules.patch) raised to versions without their known vulnerabilities. The patch changes go.mod and go.sum and nothing else; the build refuses a patch that touches anything more. It is not a fork with new features: mc's own code is MinIO's, as released.

How it is kept:

- **Only Go and module bumps.** Nothing else changes in mc. Debian's updates arrive with the weekly rebuild, Go's with a bump of the pinned Go image, and a module's with `scripts/bump-modules.sh`. Each change passes mc's unit tests and MinIO's own functional tests before it can merge.
- **Publication stops when the CVE gate fails.** A build that carries a critical or high finding with a fixed version is not published (`scripts/cve-gate.sh`). The published tags then stay as they were until a bump lands. A finding in mc's own code that no bump can remove is reported in the [security policy](SECURITY.md)'s advisories and is not hidden.
- **What a user should do:** pin by digest, and watch this repository's releases. `mc --version` names the release with `.rebuild` appended, `RELEASE.2025-08-13T08-35-41Z.rebuild`, because these are not MinIO's bytes.

## A drop-in for bitnami/minio-client

How bitnami/minio-client is used: a Job or a compose service gives it `MINIO_SERVER_HOST` and the server's root user and password, and runs Bitnami's `run.sh` with mc's arguments. Older setups use the `_ACCESS_KEY` and `_SECRET_KEY` names, and any of them can come as a `_FILE`. The entrypoint's setup step turns those variables into an alias called `minio`. Or the user replaces the command and calls mc from `PATH`. This image keeps what that depends on:

- the user `1001`, the working directory `/opt/bitnami/minio-client`, and `HOME=/` with `/.mc` writable by group 0 for mc's configuration;
- Bitnami's entrypoint and run scripts as entrypoint and command, and every script under `/opt/bitnami/scripts` a user's own script may source, from Bitnami's last release of this image;
- `PATH` with `/opt/bitnami/minio-client/bin` first, where mc is;
- the build `SHELL` an image built `FROM` it inherits: bash with `errexit`, `nounset` and `pipefail`.

What is different, on purpose:

- **Debian 13**, where Bitnami's image was Debian 12.
- **mc RELEASE.2025-08-13T08-35-41Z**, built with Go 1.27 and the raised modules. The frozen image has RELEASE.2025-07-21T05-28-08Z, built with Go 1.24.6.
- **Root owns mc, its directories and the scripts.** The user mc runs as can run them and cannot replace them. In Bitnami's image, group 0, its user's group, could write to `/opt/bitnami`.
- **Two changes to Bitnami's scripts, both named in [`bitnami/NOTICE`](bitnami/NOTICE).** The welcome line in `libbitnami.sh` names this image, not Bitnami's. `libminioclient.sh` hands mc the secret key on stdin, where Bitnami's put it in mc's arguments and every user on the host could read it with `ps`.

**It is checked, not claimed.** These run on every build, and nothing is published unless all pass:

- `tests/drop-in-test.sh` compares the image with `bitnamilegacy/minio-client:2025.7.21-debian-12-r3`. It checks the same user, working directory, entrypoint, command, build `SHELL`, `HOME` and `PATH`; the same scripts; `/.mc`; no setuid file; and every executable on its `PATH`, or a reason in [`tests/drop-in-absent.tsv`](tests/drop-in-absent.tsv). Then both images run against one MinIO server in each way above: the root variables, the older names, a password from a `_FILE`, a port and an upper-case scheme, a chart's locked-down securityContext, and mc from `PATH` with its own alias. They must give the same answers for a bucket, an object, its size and contents, and a user's policy.
- `tests/mc-functional.sh` runs MinIO's own `functional-tests.sh`, from the commit this builds, with this image's mc against a MinIO server. It covers buckets, objects (empty, small and multipart), metadata, storage classes, moves, presigned URLs, mirror, find, watch, aliases, users and policies.
- `tests/charts-e2e.sh` installs bitnamicharts/minio 17.0.21 on a fresh kind cluster with this image as its `clientImage`. It runs a Job configured from the chart's own Secret as the example above is: a bucket made, a file copied in, its size read back. The same test passes on `bitnamilegacy/minio-client:2025.7.21-debian-12-r3`, which is how the test itself was checked.
- `tests/vendored-scripts.sh` checks every script under `bitnami/scripts` against bitnami/containers at the commit [`bitnami/NOTICE`](bitnami/NOTICE) names: byte for byte, but the two changes above, each of which must differ by exactly its `tests/<name>.diff`.

## CVE counts

Counted by Trivy 0.76.1 on 2026-11-09 in [run 42658394330](https://github.com/heyvaldemar/minio-client-docker/actions/runs/42658394330), on the images as published, on `linux/amd64`, once per CVE and package, Debian's packages and the Go binaries, with no vendor statements applied:

| Image | What it is | OS | Critical | High | Medium | Low | Critical and high with a fix |
|---|---|---|---|---|---|---|---|
| `bitnamilegacy/minio-client:2025.7.21-debian-12-r3` | the last versioned `bitnami/minio-client`, frozen 2025-08-19 | Debian 12.11 | 19 | 145 | 264 | 148 | 126 |
| `heyvaldemar/minio-client:latest` | this image | Debian 13.7 | 0 | 47 | 74 | 67 | 0 |

- **The last column is the one a rebuild controls.** Every high finding left in this image is one Trivy lists no fixed version for. `scripts/cve-gate.sh` refuses to publish an image that carries one with a fix, so the week a fix ships, the next build carries it or nothing is published.
- **The frozen image only gets worse.** Of its 126 fixable findings, 53 are in mc as the SBOM Bitnami shipped inside the image describes it: 26 in the Go standard library and 27 in Go modules, 11 of those in golang.org/x/crypto. The other 73 are in Debian 12's packages, 32 of those in Perl's and 18 in OpenSSL's. None of those fixes will reach it.
- **There is no current Bitnami image to compare.** `bitnami/minio-client` has no tags left, so the frozen image is the only Bitnami minio-client anyone can still pull.

The workflow counts again after every publish and keeps the table as a run artifact.

## Nothing you used yesterday disappears today

Before anything is published, each build is compared with the image already published as `latest` (`scripts/contract-test.sh`). The comparison covers every executable on its `PATH`; every script and mc; its user, working directory, entrypoint, command, build `SHELL`, `HOME` and `PATH`; an mc release at least as new; and the same Debian release. A removal has to be named in `tests/contract-removed.tsv` and in the changelog.

Each test is shown the breaks it exists for (`tests/plants.tsv`, twenty of them, run in CI before anything is published):

- the image running as root, or its user able to replace mc or the scripts;
- the working directory moved, or mc as the entrypoint, so the variables set no alias;
- Bitnami's libraries left out, mc gone from `PATH`, `HOME` moved, no `/.mc`;
- the build `SHELL` lost, setuid bits kept, the AGPL licence and the patch left out of the image;
- mc from another commit, mc's own code changed, a Go module whose bytes are not the ones go.sum records, the module patch left out;
- Bitnami's default port, `_FILE` support or older variable names broken;
- one of Bitnami's scripts changed without a word in `bitnami/NOTICE`.

## Supply chain

- **mc is built from source**, cloned at its release tag and refused unless the tag names the commit pinned in the `Dockerfile`. go.sum checks every Go module the build downloads.
- The Go image (Go 1.27 on Debian 13) and Debian 13 slim are each pinned by digest. Dependabot moves the digests by pull request, gated by the full build and tests.
- Every package is brought to the newest version Debian's security archive has at build time, the base's own included.
- Every published digest is signed with cosign, keyless, by this repository's workflow. A tag never names an unsigned image: the build pushes by digest with no tag, the image is signed, then attested, its signature is checked on Docker Hub, and only then do the tags point at it; a run that cannot sign names nothing. Afterwards every tag is read back from Docker Hub, and the run fails if the digest it names has no signature that verifies as this workflow. Before anything is published, a `signing` job runs the same steps on a local registry with each failure planted (the attestation failing, signing failing or silently skipped, so that no tag is created and `latest` stays on the earlier signed image, a tag moved to an image this workflow did not sign). BuildKit attaches an SPDX SBOM and SLSA provenance, an SPDX and a CycloneDX SBOM and an OpenVEX document are attached as signed attestations (see below), and build provenance is attested in [GitHub Attestations](https://github.com/heyvaldemar/minio-client-docker/attestations).
- Trivy scans every published image, Debian's packages and the Go modules inside mc, and reports critical and high fixable findings to the Security tab.
- Every GitHub Action is pinned to a commit SHA, except the SLSA generator, which `release-assets.yml` and `publish.yml` call by tag (`@v2.1.0`) because it verifies its own reference at run time and refuses a SHA. `publish.yml` hands it the Docker Hub token, as it does `docker/login-action`: the generator needs to write the provenance next to the image.

### Verifying signatures, SBOMs and the VEX

Everything below runs on a machine that has nothing from this repository. Install [cosign](https://docs.sigstore.dev/cosign/system_config/installation/), [slsa-verifier](https://github.com/slsa-framework/slsa-verifier#installation), [grype](https://github.com/anchore/grype#installation) and `jq`. The commands are the ones [`scripts/verify-release.sh`](scripts/verify-release.sh) runs, and a test fails if this page and the script disagree. Images published before release 1.0.4 carry the signature but not the SBOM and VEX attestations; `cosign verify-attestation` finds nothing on them.

Name the tag, and the three digests it points at:

```bash
IMAGE=heyvaldemar/minio-client
TAG=2025.8.13
ISSUER=https://token.actions.githubusercontent.com
SOURCE=github.com/heyvaldemar/minio-client-docker
BRANCH=main
ID_REGEXP='^https://github.com/heyvaldemar/minio-client-docker/.github/workflows/publish.yml@refs/(heads/main|tags/v.+)$'
INDEX="$(docker buildx imagetools inspect "$IMAGE:$TAG" --format '{{.Manifest.Digest}}')"
AMD64="$(docker buildx imagetools inspect "$IMAGE:$TAG" --raw | jq -r '.manifests[] | select(.platform.os == "linux" and .platform.architecture == "amd64") | .digest')"
ARM64="$(docker buildx imagetools inspect "$IMAGE:$TAG" --raw | jq -r '.manifests[] | select(.platform.os == "linux" and .platform.architecture == "arm64") | .digest')"
```

**The signature.** It must verify as this repository's `publish.yml`, on `main` or on a release tag, and nothing else:

```bash
cosign verify "$IMAGE:$TAG" --certificate-identity-regexp "$ID_REGEXP" --certificate-oidc-issuer "$ISSUER"
```

**The signature and the attestations on each architecture.** Each architecture's image carries its own signature. The SBOMs (`spdxjson`, `cyclonedx`) and the VEX (`openvex`) are attestations signed by the same identity:

```bash
for DIGEST in "$AMD64" "$ARM64"; do
  cosign verify "$IMAGE@$DIGEST" --certificate-identity-regexp "$ID_REGEXP" --certificate-oidc-issuer "$ISSUER"
  for TYPE in spdxjson cyclonedx openvex; do
    cosign verify-attestation "$IMAGE@$DIGEST" --type "$TYPE" --certificate-identity-regexp "$ID_REGEXP" --certificate-oidc-issuer "$ISSUER"
  done
done
cosign verify-attestation "$IMAGE@$INDEX" --type openvex --certificate-identity-regexp "$ID_REGEXP" --certificate-oidc-issuer "$ISSUER"
```

**The SLSA provenance.** It must tie each digest to this source repository and its `main` branch. The provenance is made by `slsa-github-generator` in a job of its own and attached to the digest as a signed attestation; `slsa-verifier` needs no GitHub login:

```bash
slsa-verifier verify-image "$IMAGE@$INDEX" --source-uri "$SOURCE" --source-branch "$BRANCH"
```

**The scanner, with and without the VEX.** The VEX is a file you can take out of the attestation (the newest, if a re-run attached more than one):

```bash
cosign verify-attestation "$IMAGE@$AMD64" --type openvex --certificate-identity-regexp "$ID_REGEXP" --certificate-oidc-issuer "$ISSUER" | jq -rs '.[-1].payload' | base64 -d | jq '.predicate' > vex.openvex.json
grype "$IMAGE@$AMD64"
grype "$IMAGE@$AMD64" --vex vex.openvex.json
```

**What the VEX says, and what it does not.** This image is Debian 13 slim with the MinIO Client and the scripts charts call by name, so nothing in it can honestly be called out of the execute path, and **no finding is called `not_affected`**: that status needs a check that runs on every image, and this image has none. Each finding the scanner reports is `affected`, with the action that follows: no fix exists in Debian yet (the Monday rebuild takes it when it appears), a fix exists in Debian (the Monday rebuild installs it), or a fix exists in a Go module or the Go toolchain `mc` is built with (it moves when the module patch or the pinned Go image does, by a pull request). None is left `under_investigation`. The rules are in [`vex/decisions.json`](vex/decisions.json), the generator is [`scripts/make-vex.py`](scripts/make-vex.py), and a test plants each rule it exists for. The VEX does not shorten the scanner's list; it says what is done about each finding. To read an SBOM, take `.predicate` out of the `spdxjson` or `cyclonedx` attestation the way the VEX is taken out above.

## Build it yourself

```bash
docker build -t minio-client:2025.8.13 .
./tests/drop-in-test.sh minio-client:2025.8.13
./tests/mc-functional.sh minio-client:2025.8.13
./scripts/cve-gate.sh minio-client:2025.8.13
./tests/charts-e2e.sh minio-client:2025.8.13      # needs kind and helm
```

## Licences

The image is labelled `AGPL-3.0-or-later AND Apache-2.0 AND MIT`. Whose is what; the files named are in `/opt/bitnami/minio-client/licenses` in the image:

| What | Licence | Where the text is |
|---|---|---|
| This repository: the `Dockerfile`, the scripts, the tests | MIT | [LICENSE](LICENSE) |
| mc, the MinIO Client | AGPL-3.0-or-later | `mc-LICENSE`, `mc-NOTICE` and `mc-CREDITS`; its source is the commit named above with `mc-go-modules.patch` |
| The scripts taken from Bitnami | Apache-2.0 | `bitnami-scripts-LICENSE` and `bitnami-scripts-NOTICE` |
| Debian's packages | each its own | `/usr/share/doc/<package>/copyright` in the image |

## Bugs, changes and vulnerabilities

Report a bug or ask for a change in [issues](https://github.com/heyvaldemar/minio-client-docker/issues). Pull requests are welcome: every test above runs on them before anything can merge. Report a vulnerability privately, as [SECURITY.md](SECURITY.md) describes.

## Related

[heyvaldemar/os-shell](https://hub.docker.com/r/heyvaldemar/os-shell), [heyvaldemar/kubectl](https://hub.docker.com/r/heyvaldemar/kubectl) and [heyvaldemar/jmx-exporter](https://hub.docker.com/r/heyvaldemar/jmx-exporter) do the same for `bitnami/os-shell`, `bitnami/kubectl` and `bitnami/jmx-exporter`: rebuilt weekly, signed, and checked against the last versioned Bitnami image.

---

## About the maintainer

<div align="center">

**Maintained by [Vladimir Mikhalev](https://github.com/heyvaldemar)** · Docker Captain · CNCF Ambassador · IBM Champion · AWS Community Builder

[YouTube](https://www.youtube.com/channel/UCf85kQ0u1sYTTTyKVpxrlyQ?sub_confirmation=1) · [Blog](https://heyvaldemar.com) · [LinkedIn](https://www.linkedin.com/in/heyvaldemar/)

</div>
