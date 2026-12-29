# Mautic
[Mautic](https://www.mautic.org/) open source marketing automation tool.


## TL;DR;
Add SOWL repository to local Helm
```shell
helm repo add sowl https://scholarshipowl.github.io/charts
```

Install Mautic Helm chart
```shell
helm install mautic-release sowl/mautic
```

## Introduction
This chart bootstraps a [Mautic](https://www.mautic.org) deployment to Kubernetes cluster using [Helm](http://helm.sh).

## Parameters
The following table is the configurations for Mautic deployment.

### Common parameters

| Parameter                 | Description                                     | Default                                                 |
|---------------------------|-------------------------------------------------|---------------------------------------------------------|
| `nameOverride`            | String to partially override mautic.fullname    | `nil`                                                   |
| `fullnameOverride`        | String to fully override mautic.fullname        | `nil`                                                   |

### Mautic parameters

| Parameter                   | Description                                           | Default             |
|-----------------------------|-------------------------------------------------------|---------------------|
| `image.repository`          | Mautic docker image repository                        | `mautic/mautic`     |
| `image.pullPolicy`          | Mautic image pull policy                              | `IfNotPresent`      |
| `image.tag`                 | Mautic image tag                                      | `v3`                |
| `mauticUrl`                 | Explicit `MAUTIC_URL` override                        | `""`                |
| `strategy`                  | Deployment update strategy (e.g. `type: Recreate`)    | `{}`                |
| `service.type`              | Kubernetes Service type                               | `ClusterIP`         |
| `service.port`              | Service HTTP port                                     | `80`                |
| `persistence.enabled`       | Enable persistence using PVC                          | `true`              |
| `persistence.existingClaim` | Enable persistence using an existing PVC              | `nil`               |
| `persistence.storageClass`  | PVC Storage Class                                     | `nil` (use default) |
| `persistence.annotations`   | PVC annotations (e.g. `helm.sh/resource-policy: keep`)| `{}`                |
| `persistence.accessMode`    | PVC Access Mode                                       | `ReadWriteOnce`     |
| `persistence.size`          | PVC Storage Request                                   | `10Gi`              |
| `probes.startupProbe`       | Startup probe specification                           | `{}`                |
| `probes.livenessProbe`      | Liveness probe specification                          | `tcpSocket: http`   |
| `probes.readinessProbe`     | Readiness probe specification                         | `tcpSocket: http`   |
| `nodeSelector`              | Node labels for pod assignment                        | `{}`                |
| `tolerations`               | Tolerations for pod assignment                        | `[]`                |
| `affinity`                  | Affinity for pod assignment                           | `{}`                |
| `replicaCount`              | Number of Mautic Pods to run                          | `1`                 |
| `runCronJobs`               | Run cron jobs in the image                            | `true`              |
| `trustedProxies`            | Provide trusted proxies IPs                           | `["0.0.0.0/0"]`     |

### Database parameters

| Parameter                            | Description                                         | Default          |
|--------------------------------------|-----------------------------------------------------|------------------|
| `database.host`                      | Mautic `MAUTIC_DB_HOST`                             | `localhost`      |
| `database.name`                      | Mautic `MAUTIC_DB_NAME`                             | `mautic`         |
| `database.user`                      | Mautic `MAUTIC_DB_USER`                             | `root`           |
| `database.password`                  | Plaintext `MAUTIC_DB_PASSWORD` (optional)           | `randAlpha 12`   |
| `database.existingSecret`            | Existing Secret name holding DB password            | `nil`            |
| `database.existingSecretPasswordKey` | Key in `database.existingSecret` for DB password    | `dbPassword`     |

### Ingress & Gateway API parameters

| Parameter                            | Description                                              | Default        |
|--------------------------------------|----------------------------------------------------------|----------------|
| `ingress.enabled`                    | Enable Ingress resource                                  | `false`        |
| `ingress.hostname`                   | Host for the Ingress resource                            | `mautic.local` |
| `ingress.annotations`                | Ingress annotations                                      | `{}`           |
| `httpRoute.enabled`                  | Enable Gateway API `HTTPRoute` resource                  | `false`        |
| `httpRoute.parentRefs`               | Gateway `parentRefs` list                                | `[]`           |
| `httpRoute.hostnames`                | Hostnames for the `HTTPRoute`                            | `[]`           |
| `healthCheckPolicy.enabled`          | Enable GKE `HealthCheckPolicy`                           | `false`        |
| `healthCheckPolicy.requestPath`      | HTTP health check path (must return 200 OK)              | `/robots.txt`  |
| `backendPolicy.enabled`              | Enable GKE `GCPBackendPolicy`                            | `false`        |
| `backendPolicy.timeoutSec`           | Backend request timeout in seconds                       | `180`          |
| `backendPolicy.iap.enabled`          | Enable Identity-Aware Proxy on the backend               | `false`        |
