<!--
SPDX-FileCopyrightText: 2026 SAP SE or an SAP affiliate company
SPDX-License-Identifier: Apache-2.0
-->

# Libvirt CA issuer

Vault support provides an interim option for issuing libvirt TLS
certificates. The signing CA is managed separately in Vault.

The in-cluster CA mode remains the default. To use Vault, set `ca.enabled`
to `false` and `vault.enabled` to `true`. Configure the Vault server,
PKI mount, signing role, and AppRole credentials.

`vault.approle.secretId` accepts a literal SecretID or a credential
reference. References require a compatible admission webhook in the
target cluster to resolve them into the chart's auth Secret.

`vault.approle.roleId` accepts a literal RoleID or a credential reference.
For a reference, configure an admission webhook to resolve references in
the `spec` of namespaced `cert-manager.io/v1` `issuers` on `CREATE` and
`UPDATE`. The webhook needs read access to the referenced KV entry.
Admission-time injection alone does not refresh RoleIDs; reapply the
Issuer with its reference after a stored RoleID changes.

For a staged migration, keep the existing CA release and install Vault
mode as a separate release. The issuer name defaults to
`<release name>-issuer`; `vault.issuerName` can override it. This chart
does not switch existing Certificate issuerRefs or update host trust.

The publishing workflow packages the checked-in chart version on `main`.
It does not publish feature branches or increment the version at runtime.
