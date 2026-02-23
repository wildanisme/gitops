# Project Structure

```text
gitops/
|-- apps/
|   `-- ikapmi-tracer/
|       |-- docker/
|       |   |-- Dockerfile.ssr
|       |   |-- Dockerfile.web
|       |   |-- nginx.conf
|       |   `-- supervisord.conf
|       |-- production/
|       |   |-- application.yaml
|       |   |-- configmap.yaml
|       |   |-- deployment.yaml
|       |   |-- ingress.yaml
|       |   |-- namespace.yaml
|       |   |-- redis-deployment.yaml
|       |   |-- redis-service.yaml
|       |   |-- scheduler-cronjob.yaml
|       |   |-- secret.yaml
|       |   |-- service.yaml
|       |   |-- ssr-deployment.yaml
|       |   |-- ssr-service.yaml
|       |   `-- worker-deployment.yaml
|       `-- staging/
|           |-- application.yaml
|           |-- configmap.yaml
|           |-- deployment.yaml
|           |-- ingress.yaml
|           |-- namespace.yaml
|           |-- redis-deployment.yaml
|           |-- redis-service.yaml
|           |-- scheduler-cronjob.yaml
|           |-- secret.yaml
|           |-- service.yaml
|           |-- ssr-deployment.yaml
|           |-- ssr-service.yaml
|           `-- worker-deployment.yaml
|-- database/
|   |-- namespace.yaml
|   |-- mysql/
|   |   `-- application.yaml
|   `-- postgresql/
|       `-- application.yaml
`-- devops-tools/
    |-- namespace.yaml
    |-- alloy/
    |   `-- application.yaml
    |-- cert-manager/
    |   |-- application.yaml
    |   `-- cluster-issuer.yaml
    |-- grafana/
    |   |-- application.yaml
    |   `-- dashboards/
    |       |-- cluster-overview.yaml
    |       `-- namespace-workloads.yaml
    |-- ingress-nginx/
    |   `-- application.yaml
    |-- kube-prometheus-stack/
    |   `-- application.yaml
    |-- loki/
    |   `-- application.yaml
    |-- opentelemetry-collector/
    |   `-- application.yaml
    |-- portainer/
    |   `-- application.yaml
    |-- prometheus-operator-crds/
    |   `-- application.yaml
    `-- tempo/
        `-- application.yaml
```

## Naming Pattern

- Pola umum: `<namespace>/<service>/<deployment_config>`
- Khusus aplikasi dengan environment: `<namespace>/<service>/<env>/<deployment_config>`
