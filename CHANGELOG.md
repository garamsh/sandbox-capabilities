# Changelog

The spec's own versions, [semver](https://semver.org/). Capability versions are in [capabilities.md](capabilities.md).

## 1.0.0-rc.1 (unreleased)

First version.

- Capability announcement: the RuntimeClass annotation `sandbox.garam.sh/capabilities`.
- Basic functions, and v1 of `node-api`, `node-wake`, `suspend-memory`, `snapshot`, `template-restore`, `plugins`, `display`, `grow-disk`, `egress` and `trust-policy`.
- Annotations, conditions and the finalizer under `sandbox.garam.sh`.
- CRDs `EgressPolicy`, `EgressRoute`, `SandboxSnapshot` and `TrustPolicy`, `sandbox.garam.sh/v1alpha1`.
- Workspace node API v1, with problem types `tag:sandbox.garam.sh,2026:node-api/<name>` and the ServiceAccount audience `sandbox-node-api`.
- Conformance statements.

Taken from mvmd's `mvmd.garam.sh` contract with only the names changed, except: `grow-disk` has no implementation yet; the root disk is sized from `ephemeral-storage`; the route placeholder is `{sandbox-route:<name>}`; the `WWW-Authenticate` realm is not part of the contract.
