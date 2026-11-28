# Changelog

All notable changes to this project will be documented in this file.

## [2.3.0] - 2026-11-28

### 🚀 Features

- Update fmx to v0.16.0
## [2.2.2] - 2026-11-11

### 🐛 Bug Fixes

- *(fmx-postgres)* Keep the Postgres cluster when its Argo app is deleted
## [2.2.1] - 2026-11-11

### 🐛 Bug Fixes

- Update fmx-panel to v1.10.1
## [2.2.0] - 2026-11-10

### 🚀 Features

- Update firemetrics to v0.15.0 and fmx-panel to v1.10.0

### 🐛 Bug Fixes

- *(fmx-bootstrap)* Retry the fhirql update until it reaches the new version
- *(fmx-bootstrap)* Fail fast on a fhirql downgrade
- *(fmx-bootstrap)* Read the fhirql version from pg_extension in both checks

### 📚 Documentation

- Simplify UPGRADING for 2.x
- Rerun the bootstrap job with kubectl only
- Prune the old Loki collector with kubectl only
- Update the playbooks only when turning monitoring on

### ⚙️ Miscellaneous Tasks

- Change how user can see current fmx extension version in postgres
## [2.1.0] - 2026-10-01

### 🚀 Features

- *(postgres)* Support restoring from the WAL archive
## [2.0.0] - 2026-09-09

### 🚀 Features

- *(fmx-monitoring)* Add cluster monitoring chart
- *(fmx-instance)* Wire monitoring component
- *(fmx-grafana)* Add Prometheus datasource and cluster health dashboard

### 🐛 Bug Fixes

- Address code-review findings on the monitoring stack

### 🚜 Refactor

- *(fmx-loki)* [**breaking**] Move Alloy collector to fmx-monitoring

### 📚 Documentation

- Add monitoring upgrade notes and spec

### ⚙️ Miscellaneous Tasks

- UPGRADING fix
## [1.20.3] - 2026-09-07

### 🐛 Bug Fixes

- Skip directories without a Chart.yaml when releasing and packaging
## [1.20.2] - 2026-09-07

### 🐛 Bug Fixes

- Update Firemetrics images to v0.13.1
## [1.20.1] - 2026-08-14

### 🐛 Bug Fixes

- Correct default Firemetrics images to v0.13.0
## [1.20.0] - 2026-08-14

### 🚀 Features

- Update default Firemetrics images to v1.13.0
## [1.19.0] - 2026-08-12

### 🚀 Features

- Update fmx-panel to 1.9.0
## [1.18.0] - 2026-07-08

### 🚀 Features

- Update panel to v1.8.1
## [1.17.1] - 2026-05-19

### 🐛 Bug Fixes

- Update default Firemetrics images to v0.11.1
## [1.17.0] - 2026-05-19

### 🚀 Features

- Default Fuego audit body inclusion to false

### ⚙️ Miscellaneous Tasks

- Override tag.gpgSign in release-charts script
## [1.16.0] - 2026-05-11

### 🚀 Features

- Update fmx-panel to v1.7.0 and wire up Loki for audit logs
## [1.15.2] - 2026-05-07

### 🐛 Bug Fixes

- Update default Firemetrics images to v0.11.0
## [1.15.1] - 2026-04-24

### 🐛 Bug Fixes

- Update default Firemetrics images to v0.10.0
## [1.15.0] - 2026-04-01

### 🚀 Features

- Update fmx-panel to v1.6.0 and add MCP server configuration
## [1.14.6] - 2026-03-13

### 🐛 Bug Fixes

- Update default Firemetrics images to v0.9.0
## [1.14.5] - 2026-03-09

### 🐛 Bug Fixes

- Update default fmx-panel image to v1.5.1
- Include firemetricsVersion in bootstrap job name for uniqueness
## [1.14.4] - 2026-02-27

### 🐛 Bug Fixes

- Update default fmx-panel image to v1.5.0
## [1.14.3] - 2026-02-25

### 🐛 Bug Fixes

- Update default fmx-panel image to v1.4.0
- Update default Firemetrics images to v0.8.6
## [1.14.2] - 2026-02-16

### 🐛 Bug Fixes

- Update default Firemetrics images
## [1.14.1] - 2026-02-06

### 🐛 Bug Fixes

- Update default Firemetrics images
## [1.14.0] - 2026-02-06

### 🚀 Features

- Add fmx-loki chart for log aggregation
- Centralize Firemetrics image version management

### 🐛 Bug Fixes

- Update default Firemetrics images
## [1.13.3] - 2026-01-26

### 🐛 Bug Fixes

- Update default Firemetrics images
## [1.13.2] - 2026-01-16

### 🐛 Bug Fixes

- Update default Firemetrics images
## [1.13.1] - 2026-01-08

### 🐛 Bug Fixes

- Fix `dicom`-schema access from SQL editor
## [1.13.0] - 2025-12-18

### 🚀 Features

- Support configuration of referential integrity
- Allow configuration of external database access

### 🐛 Bug Fixes

- Configure startup probe for Fuego deployment
## [1.12.1] - 2025-12-17

### 🐛 Bug Fixes

- Update default Admin Panel image
- Update default Firemetrics images
## [1.12.0] - 2025-12-03

### 🚀 Features

- Update Firemetrics images to latest version

### 🐛 Bug Fixes

- Fix Keycloak bootstrap config
- Update default Admin Panel image
## [1.11.0] - 2025-11-14

### 🚀 Features

- Support ingress port configuration
## [1.10.0] - 2025-11-13

### 🚀 Features

- Update Firemetrics images to latest version

### 🐛 Bug Fixes

- Fix Keycloak realm URL template
- Fix Keycloak realm URL template
## [1.9.3] - 2025-10-28

### 🐛 Bug Fixes

- Fix Keycloak CA bundle configuration
- Remove unused Keycloak config values
## [1.9.2] - 2025-10-23

### 🐛 Bug Fixes

- Fix Grafana custom CA config
- Disable Fuego health check by default
## [1.9.1] - 2025-10-23

### 🐛 Bug Fixes

- Fix grafana Keycloak bootstrapping

### 📚 Documentation

- Change namespace placeholder
- Clean up documentation about secret generation
## [1.9.0] - 2025-10-21

### 🚀 Features

- Add healthchecks for Fuego service
- Add healthchecks for Grafana service

### 🐛 Bug Fixes

- Clean up DICOMweb service configuration
## [1.8.1] - 2025-10-20

### 🐛 Bug Fixes

- Enable MinIO by default

### 📚 Documentation

- Update readme
## [1.8.0] - 2025-10-20

### 🚀 Features

- Add DICOMweb service
## [1.7.0] - 2025-10-14

### 🚀 Features

- Support exposing MinIO service
- Add DICOM Receiver service

### 🐛 Bug Fixes

- Change Panel feature flags enabeld by default
## [1.6.0] - 2025-10-01

### 🚀 Features

- Add HAPI facade service

### 📚 Documentation

- Add documentation about charts architecture

### ⚙️ Miscellaneous Tasks

- Remove unnecessary README PDF
- Remove helm-docs comments in readmes
## [1.5.5] - 2025-09-19

### 🐛 Bug Fixes

- Enable resource_explorer feature by default

### ⚙️ Miscellaneous Tasks

- Add CLAUDE.md
## [1.5.4] - 2025-09-10

### 🐛 Bug Fixes

- Update Panel image ref
## [1.5.3] - 2025-09-09

### 🐛 Bug Fixes

- Fix queue worker startup
- Update default Panel image ref
## [1.5.2] - 2025-09-04

### 🐛 Bug Fixes

- Upgrade Panel to v1.0.5
## [1.5.1] - 2025-09-04

### 🐛 Bug Fixes

- Upgrade Grafana to `01e5524`
- Delete defunctional Grafana dashboards
- Rename dashboard examples folder
## [1.5.0] - 2025-09-04

### 🚀 Features

- Add Panel bootstrap process

### 🐛 Bug Fixes

- Upgrade Grafana image ref
- Update default Panel image ref
- Disable prune and self-heal by default
- Update Panel to `v1.0.4`
## [1.4.2] - 2025-09-03

### 🐛 Bug Fixes

- Fix default Postgres image ref
- Update default Grafana image ref
## [1.4.1] - 2025-09-03

### 🐛 Bug Fixes

- Upgrade Panel default version
## [1.4.0] - 2025-09-01

### 🚀 Features

- Upgrade Panel to `f87c1ce`

### 🐛 Bug Fixes

- Clean up Panel configuration
## [1.3.1] - 2025-08-29

### 🐛 Bug Fixes

- Add `groups` claim to tokens by default
## [1.3.0] - 2025-08-29

### 🚀 Features

- Add authorization for Grafana users
## [1.2.0] - 2025-08-29

### 🚀 Features

- Add persistence to Grafana

### 🐛 Bug Fixes

- Fix initial Keycloak OIDC username claim
- Fix Grafana data volume name
## [1.1.1] - 2025-08-29

### 🐛 Bug Fixes

- Remove Grafana admin user secret setting
## [1.1.0] - 2025-08-29

### 🚀 Features

- Add support for installing charts from Git
- Add Grafana component

### 🐛 Bug Fixes

- Remove unnecessary value from Keycloak chart
- Urlencode fuego bootstrap credentials
- Configure missing image pull secrets
- Set correct dashboards data directory
- Fix Keycloak sign-out URL
- Add email and profile scopes to init realm
- Add "full name" mapper to OIDC profile scope
- Fix Grafana OIDC configuration
- Configure Grafana role OIDC claim
- Fix Grafana datasource configuration
- Change mounting of Grafana example dashboards

### ⚙️ Miscellaneous Tasks

- Add git-cliff for changelog generation
