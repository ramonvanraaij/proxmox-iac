# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.0.0] - 2026-12-05

The first tagged release. Until now I simply pushed to `main`; from here on every release gets a version number
and an entry in this file. The repo holds the Terraform and Ansible code I use to build a hardened LEMP server as
an Alpine Linux LXC container on Proxmox: Nginx, PHP-FPM 8.3 and 8.4, MariaDB, CrowdSec with the Nginx and
firewall bouncers, and WordPress-ready sites, plus `verify.sh` and `test_deployment.sh` to check a deployment end
to end.

### Added

- Provisioning now stops with an error when the base upgrade did not move the container onto the Alpine release
  that `alpine_branch` names, and `verify.sh` checks that `/etc/alpine-release` matches the pinned repository
  branch. Without it, a silently skipped upgrade gives you a perfectly healthy looking box on the wrong release.

### Changed

- The stack now runs on Alpine 3.25. Proxmox doesn't publish a 3.25 LXC image yet, so I boot from the 3.24
  template and let the playbook upgrade the base onto `v3.25` - the same trick I used to get from 3.23 to 3.24.
  Once a native 3.25 image shows up, only the template needs to follow.
- The default template is now the refreshed 3.24 image `alpine-3.24-default_20261105_amd64.tar.xz`. Download it
  to your Proxmox storage first, and update the `ostemplate` line of an existing `terraform.tfvars` as well,
  because that file doesn't follow the default.
- I bumped the `telmate/proxmox` provider from `3.0.2-rc07` to `3.0.2-rc10`. Yes, it's still a release
  candidate; there is no stable 3.x yet. Run `terraform init -upgrade` once in `lemp/`, because the lock file
  still pins the old version.

### Fixed

- The `ostemplate` default was missing its `vztmpl/` content path, so it wasn't a valid Proxmox volume ID.

[Unreleased]: https://github.com/ramonvanraaij/proxmox-iac/compare/v1.0.0...HEAD
[1.0.0]: https://github.com/ramonvanraaij/proxmox-iac/releases/tag/v1.0.0
