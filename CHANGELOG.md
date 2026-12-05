# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Provisioning stops with an error when the base upgrade did not move the container onto the Alpine release
  that `alpine_branch` names, and `verify.sh` checks that `/etc/alpine-release` matches the pinned repository
  branch.

### Changed

- Bump the `telmate/proxmox` Terraform provider from `3.0.2-rc07` to `3.0.2-rc10`. An existing `lemp/` working
  directory needs `terraform init -upgrade` once, because its lock file still pins the old version.
- Move the default LXC template to the refreshed Alpine 3.24 image `alpine-3.24-default_20261105_amd64.tar.xz`.
  Download it to Proxmox storage first, and update the `ostemplate` line of an existing `terraform.tfvars`, which
  does not follow the default.
- Run the stack on Alpine 3.25. `alpine_branch` is now `v3.25`, and provisioning upgrades the base of the 3.24
  template onto it, since no Alpine 3.25 LXC image is published for Proxmox yet.

### Fixed

- The `ostemplate` default now carries the `vztmpl/` content path, so it is a valid Proxmox volume ID.

[Unreleased]: https://github.com/ramonvanraaij/proxmox-iac/commits/main
