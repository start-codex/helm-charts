# plane-helm-chart

Repositorio de charts Helm de [start-codex/plane-helm-chart](https://github.com/start-codex/plane-helm-chart), fork de [makeplane/helm-charts](https://github.com/makeplane/helm-charts) para desplegar [start-codex/plane](https://github.com/start-codex/plane).

Esta página sirve `index.yaml` para `helm repo add`; la documentación completa (charts disponibles, instalación, verificación de firma) está en el [README del repo](https://github.com/start-codex/plane-helm-chart#readme).

## Agregar el repo

```bash
helm repo add plane https://start-codex.github.io/plane-helm-chart/
helm repo update
helm search repo plane
```

## Verificar una release

```bash
helm pull plane/plane-ce --version <version> --prov

curl -sO https://start-codex.github.io/plane-helm-chart/pgp-public-key.asc
gpg --import pgp-public-key.asc
gpg --export 019335D0A0561140 > plane-pubring.gpg

helm verify plane-ce-<version>.tgz --keyring plane-pubring.gpg
```
