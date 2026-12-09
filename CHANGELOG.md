# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- Update continuation to v2.0.2 (giantswarm/trivy-operator-app#393)

## [0.16.0] - 2026-11-24

### Added

- Add a `policies.kyverno.io/v1` PolicyException next to the `kyverno.io/v2` one, so the exception also applies to the CEL (ValidatingPolicy) versions of the policies. The CEL one is always rendered; set `kyvernoPolicyExceptions.legacy.enabled: false` to stop rendering the legacy one.
- Label the `kyverno.io/v2` PolicyExceptions with `policy.giantswarm.io/migrated-to-cel: "true"`, to mark them as migrated to CEL.

### Changed

- Move the PolicyExceptions from the `giantswarm` namespace to `kube-system` (`kyvernoPolicyExceptions.namespace`), as the `giantswarm` namespace is going away.
- set size limits for emptyDir volumes
- Use the multi-arch `docker-kubectl` image `1.36.4` (was the amd64-only `1.24.1`) for the CRD install hook Job, so it also runs on arm64 nodes.
- Node collector and vulnerability scan Jobs tolerate the `kubernetes.io/arch=arm64:NoSchedule` taint of Giant Swarm arm64 node pools, so arm64 nodes get infra assessments and can run scan jobs.
- Updated `trivy-operator` to upstream version `v0.36.1`.

### Fixed

- The `helm.sh/chart` label is valid for long chart versions: the 63-character cut trims the whole trailing run of `-`, `.` and `_`.
- The operator's CiliumNetworkPolicy allows DNS on ports 53 and 1053. The rule had an empty port list, which the CiliumNetworkPolicy CRD rejects.

## [0.15.0] - 2026-09-07

### Changed

- Allow additional properties for vendored upstream chart values so upstream keys are not rejected by the generated schema.
- Updated `trivy-operator` to upstream version `v0.34.0`.

### Fixed

- Take the `app.kubernetes.io/version` label from the chart app version instead of the chart version, as described in the Helm chart best practices. The chart version carries build metadata that pushed the label past the 63 byte limit and made the install fail.

## [0.14.0] - 2026-08-25

### Changed

- Updated `trivy-operator` to upstream version `v0.33.0`.

## [0.13.3] - 2026-07-30

### Fixed

- Changed MutatingPolicy API version to `v1beta1`.

## [0.13.2] - 2026-07-07

### Fixed

- Fixed typo in `giantswarm/trivy-checks` version.

## [0.13.1] - 2026-07-07

### Changed

- Updates `giantswarm/trivy-checks` to version `v1.12.1`.

## [0.13.0] - 2026-07-06

### Changed

- Updated `trivy-operator` to upstream version `v0.31.2`.

## [0.12.2] - 2026-01-30

### Added

- Add `io.giantswarm.application.audience` and `io.giantswarm.application.managed` chart annotations for Backstage visibility.
- Push to the `default` catalog.

### Changed

- Build with up-to-date pipelines.
- Fix kubernetes version label syntax when deploying with Flux.
- Migrate chart annotations to OCI-compatible format (change `application.giantswarm.io/team` to `io.giantswarm.application.team`, remove `config.giantswarm.io/version`).

## [0.12.1] - 2025-09-03

### Changed

- Expand scanner jobs CNP with extra port `3128`.

## [0.12.0] - 2025-08-27

### Changed

- Update to upstream version v0.28.0.
- Remove SBOMs CRD deletion since it's not needed anymore.

## [0.11.1] - 2025-07-30

### Changed

- Update PolicyException to `v2`.

## [0.11.0] - 2025-07-29

### Changed

- Update to upstream version v0.27.3.

## [0.10.3] - 2024-11-05

### Changed

- Use retagged trivy-db and trivy-java-db images for scan jobs and bundled trivy.

## [0.10.2] - 2024-10-23

### Changed

- Align Trivy versions between Trivy Operator and Trivy to v0.56.1.

## [0.10.1] - 2024-10-03

### Changed

- Allow world access for jobs to fetch policies from OCI.

## [0.10.0] - 2024-08-21

### Changed

- Update `trivy-operator` to upstream version v0.22.0.

## [0.9.1] - 2024-08-13

### Changed

- Detect and use `flowcontrol/v1beta3` API if `v1` is not available.

## [0.9.0] - 2024-06-06

### Changed

- Update `Trivy Operator` to upstream version v0.21.1.

## [0.8.1] - 2024-05-22

### Changed

- Update `flowcontrol.apiserver.k8s.io` to v1.

## [0.8.0] - 2024-05-16

### Changed

- Update `Trivy Operator` to upstream version v0.20.1.

## [0.7.3] - 2024-05-07

### Added

- Add a CiliumNetworkPolicy for `node-collector` jobs.
- Add a Kyverno PolicyException to allow scan containers to run as root when in `filesystem` or `rootfs` mode.

### Changed

- Extend the Kyverno PolicyException for `node-collector` jobs.
- Change the CiliumNetworkPolicy template to allow FQDN/DNS.
- Update `Trivy Operator` to upstream version v0.19.4.

## [0.7.2] - 2024-01-31

### Added

- Added a kyverno-policy-exception for the node-collector job.

## [0.7.1] - 2024-01-31

### Changed

- Bumped `Trivy-Operator` version to `0.18.3`.
- Enabled syncing upstream specs.

## [0.7.0] - 2024-01-25

### Changed

- Update CiliumNetworkPolicy to enable access to port 8080.

## [0.6.0] - 2024-01-25

### Changed

- Changed the CIS PSP to also be used when cluster compliance scanning is enabled.
- Configure `gsoci.azurecr.io` as the default container image registry.
- Enabled service monitor.
- Changed metricsport value from `80` to `8080`.

## [0.5.1] - 2023-12-18

### Changed

- Disable Trivy's SBOM generator by default.

## [0.5.0] - 2023-10-27

### Changed

- Update to upstream [trivy-operator](https://github.com/aquasecurity/trivy-operator) [v0.16.3](https://github.com/aquasecurity/trivy-operator/releases/tag/v0.16.3).

## [0.4.1] - 2023-09-26

### Added

- Add port `1053` to scanner job CiliumNetworkPolicy.

### Changed

- Replace deprecated toleration `node-role.kubernetes.io/master` with `node-role.kubernetes.io/control-plane` on `CRD` and `Spec` install jobs.

### Removed

- Stop pushing to `openstack-app-collection`.

## [0.4.0] - 2023-04-28

### Added

- Add `Cilium Network Policy` to `trivy-operator`.

### Changed

- Update to upstream [trivy-operator](https://github.com/aquasecurity/trivy-operator) [v0.13.2](https://github.com/aquasecurity/trivy-operator/releases/tag/v0.13.2).

## [0.3.7] - 2023-04-11

### Added

- Added `VerticalPodAutoscaler` for `trivy-operator` deployment.
- Added `tag` field to control trivy image versioning.

## [0.3.6] - 2023-03-27

### Changed

- Updated `imageRef` field to `repository` in `values.yaml` to sync with upstream format.

## [0.3.5] - 2023-03-14

### Changed

- Bumped the version of trivy-operator to `v0.12.0`

## [0.3.4] - 2023-02-20

### Changed

- Add conditional templating for `flowcontrol` apiVersion value.

## [0.3.3] - 2023-01-24

### Added

- Add `NetworkPolicy` for trivy-operator to ensure it works in namespaces with `deny-all` networkpolicy.

### Changed

- Add `handSize` to `PriorityLevelConfiguration` to handle low count scan job concurrency edge cases.

## [0.3.2] - 2022-12-21

### Changed

- Disable `exposedSecretScannerEnabled` feature by default.
- Updated `scannerReportTTL` to match upstream.

## [0.3.1] - 2022-12-01

### Changed

- Momentarily revert `excludeNamespaces` template from Trivy Operator deployment on upstream chart.

## [0.3.0] - 2022-11-29

### Changed

- Update to upstream [trivy-operator](https://github.com/aquasecurity/trivy-operator) [v0.7.1](https://github.com/aquasecurity/trivy-operator/releases/tag/v0.7.1).

## [0.2.1] - 2022-11-08

### Changed

- Changed `trivy.serverUrl` from `trivy-app` to `trivy` to align with `security-pack` App naming.

## [0.2.0] - 2022-09-26

### Changed

- Update to upstream [trivy-operator](https://github.com/aquasecurity/trivy-operator) [v0.1.9](https://github.com/aquasecurity/trivy-operator/releases/tag/v0.1.9).
- Update to upstream [trivy-operator](https://github.com/aquasecurity/trivy-operator) [v0.2.1](https://github.com/aquasecurity/trivy-operator/releases/tag/v0.2.1).

## [0.1.0] - 2022-08-26

### Added

- Push tagged releases to AWS, Azure, CAPA, and VCD collections.

### Changed

- Update to upstream [trivy-operator](https://github.com/aquasecurity/trivy-operator) [v0.0.7](https://github.com/aquasecurity/trivy-operator/releases/tag/v0.0.7).
- Align Helm charts and values with `starboard-app` as of [version 0.8.0](https://github.com/giantswarm/starboard-app/tree/v0.8.0).
- Update to upstream [trivy-operator](https://github.com/aquasecurity/trivy-operator) [v0.1.0](https://github.com/aquasecurity/trivy-operator/releases/tag/v0.1.0).

## [0.0.1] - 2022-06-14

### Added

- Initial release containing upstream `trivy-operator` [version 0.0.5](https://github.com/aquasecurity/trivy-operator/releases/tag/v0.0.5).

[Unreleased]: https://github.com/giantswarm/trivy-operator-app/compare/v0.16.0...HEAD
[0.16.0]: https://github.com/giantswarm/trivy-operator-app/compare/v0.15.0...v0.16.0
[0.15.0]: https://github.com/giantswarm/trivy-operator-app/compare/v0.14.0...v0.15.0
[0.14.0]: https://github.com/giantswarm/trivy-operator-app/compare/v0.13.3...v0.14.0
[0.13.3]: https://github.com/giantswarm/trivy-operator-app/compare/v0.13.2...v0.13.3
[0.13.2]: https://github.com/giantswarm/trivy-operator-app/compare/v0.13.1...v0.13.2
[0.13.1]: https://github.com/giantswarm/trivy-operator-app/compare/v0.13.0...v0.13.1
[0.13.0]: https://github.com/giantswarm/trivy-operator-app/compare/v0.12.2...v0.13.0
[0.12.2]: https://github.com/giantswarm/trivy-operator-app/compare/v0.12.1...v0.12.2
[0.12.1]: https://github.com/giantswarm/trivy-operator-app/compare/v0.12.0...v0.12.1
[0.12.0]: https://github.com/giantswarm/trivy-operator-app/compare/v0.11.1...v0.12.0
[0.11.1]: https://github.com/giantswarm/trivy-operator-app/compare/v0.11.0...v0.11.1
[0.11.0]: https://github.com/giantswarm/trivy-operator-app/compare/v0.10.3...v0.11.0
[0.10.3]: https://github.com/giantswarm/trivy-operator-app/compare/v0.10.2...v0.10.3
[0.10.2]: https://github.com/giantswarm/trivy-operator-app/compare/v0.10.1...v0.10.2
[0.10.1]: https://github.com/giantswarm/trivy-operator-app/compare/v0.10.0...v0.10.1
[0.10.0]: https://github.com/giantswarm/trivy-operator-app/compare/v0.9.1...v0.10.0
[0.9.1]: https://github.com/giantswarm/trivy-operator-app/compare/v0.9.0...v0.9.1
[0.9.0]: https://github.com/giantswarm/trivy-operator-app/compare/v0.8.1...v0.9.0
[0.8.1]: https://github.com/giantswarm/trivy-operator-app/compare/v0.8.0...v0.8.1
[0.8.0]: https://github.com/giantswarm/trivy-operator-app/compare/v0.7.3...v0.8.0
[0.7.3]: https://github.com/giantswarm/trivy-operator-app/compare/v0.7.2...v0.7.3
[0.7.2]: https://github.com/giantswarm/trivy-operator-app/compare/v0.7.1...v0.7.2
[0.7.1]: https://github.com/giantswarm/trivy-operator-app/compare/v0.7.0...v0.7.1
[0.7.0]: https://github.com/giantswarm/trivy-operator-app/compare/v0.6.0...v0.7.0
[0.6.0]: https://github.com/giantswarm/trivy-operator-app/compare/v0.5.1...v0.6.0
[0.5.1]: https://github.com/giantswarm/trivy-operator-app/compare/v0.5.0...v0.5.1
[0.5.0]: https://github.com/giantswarm/trivy-operator-app/compare/v0.4.1...v0.5.0
[0.4.1]: https://github.com/giantswarm/trivy-operator-app/compare/v0.4.0...v0.4.1
[0.4.0]: https://github.com/giantswarm/trivy-operator-app/compare/v0.3.7...v0.4.0
[0.3.7]: https://github.com/giantswarm/trivy-operator-app/compare/v0.3.6...v0.3.7
[0.3.6]: https://github.com/giantswarm/trivy-operator-app/compare/v0.3.5...v0.3.6
[0.3.5]: https://github.com/giantswarm/trivy-operator-app/compare/v0.3.4...v0.3.5
[0.3.4]: https://github.com/giantswarm/trivy-operator-app/compare/v0.3.3...v0.3.4
[0.3.3]: https://github.com/giantswarm/trivy-operator-app/compare/v0.3.2...v0.3.3
[0.3.2]: https://github.com/giantswarm/trivy-operator-app/compare/v0.3.1...v0.3.2
[0.3.1]: https://github.com/giantswarm/trivy-operator-app/compare/v0.3.0...v0.3.1
[0.3.0]: https://github.com/giantswarm/trivy-operator-app/compare/v0.2.1...v0.3.0
[0.2.1]: https://github.com/giantswarm/trivy-operator-app/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/giantswarm/trivy-operator-app/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/giantswarm/trivy-operator-app/compare/v0.0.1...v0.1.0
[0.0.1]: https://github.com/giantswarm/trivy-operator-app/releases/tag/v0.0.1
