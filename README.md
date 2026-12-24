# Plane Helm Charts (start-codex fork)

Forked from [makeplane/helm-charts](https://github.com/makeplane/helm-charts) to deploy [start-codex/plane](https://github.com/start-codex/plane) -- Plane plus SSO/OIDC, Gitea/Forgejo integration, Epics, Initiatives and Trigger & Action automations -- instead of upstream Plane. `charts/plane-ce/values.yaml` points its images at `ghcr.io/start-codex/*`.

This repository contains Helm charts for deploying Plane on Kubernetes, configurable via `values.yaml` and following standard Helm conventions to support repeatable upgrades, rollbacks, and environment-specific customization. For deployment prerequisites, configuration options, and installation/upgrade instructions, refer to the chart-specific documentation linked below.

Each chart includes defaults, is configurable via `values.yaml`, and follows standard Helm conventions to support repeatable upgrades, rollbacks, and environment-specific customization. For deployment prerequisites, configuration options, and installation/upgrade instructions, refer to the chart-specific documentation linked below.

## Available charts

- **plane-ce**  
   Helm chart for deploying Plane Community Edition.  
   Refer to: [charts/plane-ce/README.md](./charts/plane-ce/README.md)

- **plane-enterprise**  
   Helm chart for deploying Plane Enterprise Edition.  
   Refer to: [charts/plane-enterprise/README.md](./charts/plane-enterprise/README.md)

## Plane version for each chart version

The table of which Plane version each plane-enterprise chart installs is in [charts/plane-enterprise/README.md](./charts/plane-enterprise/README.md#plane-version-for-each-chart-version).

## Getting started

Choose the edition you want to deploy and follow the instructions in the corresponding chart README. Each chart README documents:
- supported Kubernetes and Helm versions
- required configuration (ingress, storage, secrets, database, etc.)
- installation and upgrade steps
- values reference and examples

## Verifying a chart

Every chart release is signed with the same org-wide key as [valkey-helm-chart](https://github.com/start-codex/valkey-helm-chart), and its provenance file (`.prov`) is published next to the chart
archive. The signing key's public half is at https://start-codex.github.io/plane-helm-chart/pgp-public-key.asc, and its
fingerprint is listed on the chart's Artifact Hub page.

```bash
helm repo add plane https://start-codex.github.io/plane-helm-chart/
helm pull plane/plane-ce --version <version> --prov   # the .tgz and its .tgz.prov

curl -sO https://start-codex.github.io/plane-helm-chart/pgp-public-key.asc
gpg --import pgp-public-key.asc
gpg --fingerprint 019335D0A0561140          # compare with the fingerprint on Artifact Hub
gpg --export 019335D0A0561140 > plane-pubring.gpg

helm verify plane-ce-<version>.tgz --keyring plane-pubring.gpg
```

`helm verify` checks the signature on the `.prov` file and that the archive's SHA-256 matches the
one it records. `helm install --verify` and `helm pull --verify` do the same check inline.

## Choosing the right chart

If you are unsure which chart to use, we generally recommend starting with the **plane-enterprise** chart. Plane Enterprise includes a free plan, and you can begin without a commercial license. If you later decide to upgrade to a paid plan, you can do so by adding a license key, there is no need to migrate data or reinstall the deployment.

If you prefer to stay on **plane-ce** indefinitely and want a fully open-source deployment without Enterprise licensing, you can continue using Plane Community Edition with no change required.

For additional guidance on self-hosting Plane, including Kubernetes deployment methods and operational considerations, see the Plane developer documentation: https://developers.plane.so/self-hosting/methods/kubernetes
