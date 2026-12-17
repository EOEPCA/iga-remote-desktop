# Changelog

Notable changes to iga-remote-desktop are recorded here. Released versions and
dates follow Git tags and their commit dates. The unreleased section lists
changes not released yet.

## [Unreleased]

## [1.4.0] — 2026-12-17

### Changed

- **Breaking:** run `jovyan` as UID 1001 (GID 100 unchanged), the same user as
  `pde-code-server`. The Jupyter base image creates `jovyan` as UID 1000; the
  image now changes it at build time and re-owns `/home/jovyan`. Base
  `/opt/conda` files keep their owner and stay writable through the `users`
  group. `NB_UID` is set to 1001. Derived images such as
  `iga-remote-desktop-qgis` inherit this user. Run the main and init containers
  as UID 1001; workspaces written as UID 1000 must be chowned to 1001. Any
  future change of this UID is a breaking change.
- Check at build time that UID 1001 resolves to `jovyan` with GID 100 and owns
  `/home/jovyan`.

### Fixed

- Update Nextcloud Desktop CLI from 35.0.5 to 35.0.6: the PPA no longer
  publishes 35.0.5, so the image could not be built.

## [1.3.0] — 2026-12-03

### Added

- Nextcloud Desktop CLI 35.0.5 and an XFCE autostart entry for `nc-sync`.
- Background synchronization of `/home/jovyan/drive`, linked from
  `/workspace/drive`, with token refresh through JupyterHub, a fallback access
  token, and exclusion of `eodata` from synchronization.
- Configurable synchronization interval, retry backoff, and timeout through
  `NC_SYNC_INTERVAL`, `NC_SYNC_BACKOFF`, and `NC_SYNC_TIMEOUT`.
- Pinned Python 3.13 project requirements and a placeholder runtime requirements
  file at `/opt/eo/requirements-runtime-py313.lock` for injected initialization.
- Build-time checks for Python 3.13, dependency consistency, installed CLI tools,
  and required runtime files.
- Pull request image builds and scans, with SPDX SBOM artifacts retained for
  seven days. Pull request builds skip image publication.

### Changed

- Move the desktop image from Python 3.11 to a Python 3.13 / Ubuntu 24.04 base,
  using `quay.io/jupyter/base-notebook:ac62373f9f60`.
- Split external binary downloads into a separate Docker build stage and enforce
  the existing amd64 architecture requirement.
- Update JupyterHub from 4.1.6 to 5.5.5 and jupyter-server-proxy from 4.4.0 to
  4.6.1; pin urllib3 to 2.8.0.
- Update Hatch from 1.16.2 to 1.18.2 and install it through pip; update yq from
  4.45.1 to 4.54.3 and jq from 1.8.1 to 1.8.2 in the desktop image.
- Replace Kaniko with Docker Buildx in CI, use Ubuntu 24.04 runners, and update
  Trivy from 0.50.2 to 0.76.2. Vulnerability scanning remains report-only.

### Fixed

- Locate websockify's native `rebind.so` and Python site-packages dynamically
  instead of relying on a Python 3.11 installation path.
- Apply Jupyter ownership and permission fixes before Python package installation
  and during final image cleanup.

### Security

- Remove the hardcoded desktop user password and lock root password authentication.
- Verify the downloaded desktop-image yq binary with SHA-256.
- Set explicit CI token permissions, with package write access scoped to the
  build and publication job.

## [1.2.0] — 2026-01-23

### Changed

- Update TurboVNC from 2.2.5 to 3.2.1.
- Update jupyter-remote-desktop-proxy from 2.0.1 to 3.0.1.
- Update websockify from 0.12.0 to 0.13.0.

## [1.1.2] — 2026-01-23

### Added

- Hatch, yq, jq, and additional command-line utilities in the desktop image.
- GHCR image publication with branch and release tags, release version
  validation, Trivy scanning, and SPDX SBOM generation.
- Documentation for ApplicationHub configuration and container image tagging.

### Changed

- Move the Jupyter base image from Python 3.7.6 to Python 3.11.6.
- Install project Python dependencies with pip and pin
  jupyter-remote-desktop-proxy 2.0.1, jupyter-server-proxy 4.4.0,
  JupyterHub 4.1.6, and websockify 0.12.0.
- Refactor the container build and CI workflow.
- Configure the desktop user's password through the `USERPWD` build argument.

### Fixed

- Install the system websockify package and copy its native `rebind.so` library
  into the Conda environment for desktop proxy compatibility.

## [1.0.0] — 2023-06-01

### Added

- Initial JupyterHub remote desktop image with XFCE, Firefox, TurboVNC 2.2.5,
  and jupyter-remote-desktop-proxy.
- Conda-based environment setup on the Python 3.7.6 Jupyter base image.
- GitHub Actions image build and release workflows.

[Unreleased]: https://github.com/EOEPCA/iga-remote-desktop/compare/v1.4.0...HEAD
[1.4.0]: https://github.com/EOEPCA/iga-remote-desktop/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/EOEPCA/iga-remote-desktop/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/EOEPCA/iga-remote-desktop/compare/v1.1.2...v1.2.0
[1.1.2]: https://github.com/EOEPCA/iga-remote-desktop/compare/1.0.0...v1.1.2
[1.0.0]: https://github.com/EOEPCA/iga-remote-desktop/releases/tag/1.0.0
