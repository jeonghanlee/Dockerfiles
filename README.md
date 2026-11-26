# Docker Image Definitions for EPICS Build Environments

This repository maintains Docker image definitions for ALS GitLab runners, container IOC development, test environments, and mdBook rendering. The EPICS images consume a prebuilt `EPICS-env-distribution` tree and publish under the `jeonghanlee` Docker Hub account.

## Scope

This repository covers Dockerfiles, local build helpers, validation gates, documentation, and GitHub Actions workflows for the active image set.

**Out of scope:** Runtime application source, EPICS module source maintenance, Docker Hub account administration, and downstream GitLab runner configuration.

## Image Set

| Image directory | Docker repository | Primary purpose |
|---|---|---|
| `debian12/` | `jeonghanlee/debian12-epics` | Debian 12 EPICS environment |
| `debian13/` | `jeonghanlee/debian13-epics` | Debian 13 EPICS environment |
| `rocky8/` | `jeonghanlee/rocky8-epics` | Rocky Linux 8.10 EPICS environment |
| `rocky10/` | `jeonghanlee/rocky10-epics` | Rocky Linux 10.2 EPICS environment |
| `ubuntu24/` | `jeonghanlee/ubuntu24-epics` | Ubuntu 24.04 EPICS environment |
| `ubuntu26/` | `jeonghanlee/ubuntu26-epics` | Ubuntu 26.04 EPICS environment |
| `debian12-epics-runner/` | `jeonghanlee/debian12-epics-runner` | Debian 12 supervised IOC runtime (ioc-runner + s6) |
| `debian13-epics-runner/` | `jeonghanlee/debian13-epics-runner` | Debian 13 supervised IOC runtime (ioc-runner + s6) |
| `rocky8-epics-runner/` | `jeonghanlee/rocky8-epics-runner` | Rocky Linux 8.10 supervised IOC runtime (ioc-runner + s6) |
| `rocky10-epics-runner/` | `jeonghanlee/rocky10-epics-runner` | Rocky Linux 10.2 supervised IOC runtime (ioc-runner + s6) |
| `ubuntu24-epics-runner/` | `jeonghanlee/ubuntu24-epics-runner` | Ubuntu 24.04 supervised IOC runtime (ioc-runner + s6) |
| `ubuntu26-epics-runner/` | `jeonghanlee/ubuntu26-epics-runner` | Ubuntu 26.04 supervised IOC runtime (ioc-runner + s6) |
| `debian12-epics-slim/` | `jeonghanlee/debian12-epics-slim` | Debian 12 toolchain-free runtime with a baked IOC |
| `debian13-epics-slim/` | `jeonghanlee/debian13-epics-slim` | Debian 13 toolchain-free runtime with a baked IOC |
| `rocky8-epics-slim/` | `jeonghanlee/rocky8-epics-slim` | Rocky Linux 8.10 toolchain-free runtime with a baked IOC |
| `rocky10-epics-slim/` | `jeonghanlee/rocky10-epics-slim` | Rocky Linux 10.2 toolchain-free runtime with a baked IOC |
| `ubuntu24-epics-slim/` | `jeonghanlee/ubuntu24-epics-slim` | Ubuntu 24.04 toolchain-free runtime with a baked IOC |
| `ubuntu26-epics-slim/` | `jeonghanlee/ubuntu26-epics-slim` | Ubuntu 26.04 toolchain-free runtime with a baked IOC |
| `mdbook/` | `jeonghanlee/mdbook` | mdBook and document rendering tools |
| `debian13-epics-recceiver-test/` | `jeonghanlee/debian13-epics-recceiver-test` | Debian 13 runner image plus a recceiver for IOC reccaster checks (test image, outside the 18-image release set) |

The verified local host scope is Debian 13 on `x86_64/amd64`. Start with [docs/SETUP.md](docs/SETUP.md) for package installation, Docker access, proxy configuration, and the first build.

## Makefile Workflow

Use Makefile targets for the normal repository workflow:

```bash
make help
make check
make build.debian13
make gate.debian13
make docs
make versions
```

`make check` validates repository sources and previews every configured image build. `make docs` renders the mdBook site into `public/` with `jeonghanlee/mdbook:0.5.4`.

## Direct CLI Workflow

The image helper remains available for a direct dry-run:

```bash
./docker_builder.bash -d -t debian13
```

Build arguments are optional CLI overrides:

```bash
./docker_builder.bash -t debian13 -a "BUILD_DATE=<YYYY-MM-DD> BUILD_VERSION=<version>"
```

Local image defaults come from `<image>/env.conf`; untracked `<image>/env.local` files override those defaults for one host.

## Continuous Integration

The 18 EPICS image workflows call the shared `image.yml`, load each image, and run the container gate; they never publish. `release.yml` publishes all 18 images at one `IMAGE_VERSION`, as [docs/RELEASE.md](docs/RELEASE.md) describes. `publish.yml` publishes one image and replaces its tags without the revision label that `make release-verify` checks; see "Update the EPICS Environment Version" in [docs/MAINTENANCE.md](docs/MAINTENANCE.md) before using it.

The mdBook image workflow builds on pushes and pull requests. A manual run on `master` publishes `latest` and the fixed `MDBOOK_VERSION`; an existing fixed tag is never replaced.

The documentation workflow builds on pull requests and publishes the mdBook
artifact to [GitHub Pages](https://jeonghanlee.github.io/Dockerfiles/) on
`master` pushes or manual runs.

## Documentation

| Document | Purpose |
|---|---|
| [docs/README.md](docs/README.md) | Documentation index |
| [docs/SETUP.md](docs/SETUP.md) | Debian 13 host and Docker environment setup |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | Repository architecture and data flow |
| [docs/CONTAINER_RUNTIME.md](docs/CONTAINER_RUNTIME.md) | Development, runner, and slim image roles and the supervised IOC lifecycle |
| [docs/MAINTENANCE.md](docs/MAINTENANCE.md) | Image, version, gate, and publication procedures |
| [docs/RELEASE.md](docs/RELEASE.md) | Release of the 18 EPICS images to an EPICS-env-distribution version |
| [docs/IMAGE_FOOTPRINT.md](docs/IMAGE_FOOTPRINT.md) | Image size axes, commands, and history |
| [docs/CLOSED_DOORS.md](docs/CLOSED_DOORS.md) | Examined candidates deliberately left unchanged |
| [docs/milestone-69b9303.md](docs/milestone-69b9303.md) | Canonical Work Register |
