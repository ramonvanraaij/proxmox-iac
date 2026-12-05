# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- Bump the `telmate/proxmox` Terraform provider from `3.0.2-rc07` to `3.0.2-rc10`. An existing `lemp/` working
  directory needs `terraform init -upgrade` once, because its lock file still pins the old version.

[Unreleased]: https://github.com/ramonvanraaij/proxmox-iac/commits/main
