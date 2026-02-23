# GitOps Manifests

Repository ini berisi manifest Kubernetes berbasis GitOps (Argo CD) untuk 3 domain utama:
- `apps`
- `database`
- `devops-tools`

Fokus utama repo:
- Menjadi source of truth untuk deployment cluster.
- Menyediakan konfigurasi aplikasi bisnis, database, dan tooling operasional.
- Memisahkan resource berdasarkan namespace dan service.

## Teknologi dan Praktik
- Linux & Bash scripting untuk operasi sehari-hari.
- Kubernetes manifest (`Deployment`, `Service`, `Ingress`, `CronJob`, `Secret`, dll).
- Argo CD `Application` sebagai mekanisme GitOps sync.
- Helm chart untuk komponen database dan devops tools.
- Pendekatan critical thinking untuk menjaga konfigurasi tetap aman, konsisten, dan mudah dipelihara.

## Namespace yang Digunakan

### 1. `apps`
Berisi workload aplikasi bisnis, saat ini:
- `ikapmi-tracer`
  - `staging`
  - `production`

Pada service ini, model konfigurasi menggunakan environment sebagai level tambahan:
- `apps/ikapmi-tracer/staging/*.yaml`
- `apps/ikapmi-tracer/production/*.yaml`

### 2. `database`
Berisi provisioning database via Helm (Argo CD Application):
- `mysql`
- `postgresql`

Namespace target workload database: `database`.

### 3. `devops-tools`
Berisi komponen observability dan platform tools:
- `ingress-nginx`
- `cert-manager`
- `kube-prometheus-stack`
- `prometheus-operator-crds`
- `grafana` (+ dashboards)
- `loki`
- `tempo`
- `alloy`
- `opentelemetry-collector`
- `portainer`

## Pola Struktur
Pola dasar yang dipakai adalah:

```text
<namespace>/<service>/<deployment_config>
```

Contoh:
- `database/mysql/application.yaml`
- `devops-tools/loki/application.yaml`

Khusus aplikasi `apps/ikapmi-tracer`, ada level environment:

```text
apps/ikapmi-tracer/<environment>/<deployment_config>
```

## Struktur Project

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

## Cara Deploy Singkat (Argo CD)

1. Pastikan Argo CD sudah terpasang di cluster.
2. Apply namespace yang dibutuhkan:

```bash
kubectl apply -f devops-tools/namespace.yaml
kubectl apply -f database/namespace.yaml
kubectl apply -f apps/ikapmi-tracer/staging/namespace.yaml
kubectl apply -f apps/ikapmi-tracer/production/namespace.yaml
```

3. Apply `Application` Argo CD per service:

```bash
kubectl apply -f devops-tools/ingress-nginx/application.yaml
kubectl apply -f devops-tools/cert-manager/application.yaml
kubectl apply -f devops-tools/kube-prometheus-stack/application.yaml
kubectl apply -f devops-tools/grafana/application.yaml
kubectl apply -f database/mysql/application.yaml
kubectl apply -f database/postgresql/application.yaml
kubectl apply -f apps/ikapmi-tracer/staging/application.yaml
kubectl apply -f apps/ikapmi-tracer/production/application.yaml
```

4. Pantau sinkronisasi di Argo CD UI/CLI.

## Hal yang Perlu Dicek Sebelum Production
- Ganti semua nilai placeholder `REPLACE_WITH_*`.
- Hindari secret plaintext di git; gunakan solusi seperti SealedSecrets/External Secrets/SOPS.
- Pertimbangkan pin `targetRevision` chart/image agar versi lebih stabil.

## Konvensi Penambahan Service Baru
Untuk service baru, gunakan pola berikut:

```text
<namespace>/<service>/application.yaml
```

Jika butuh environment terpisah, gunakan:

```text
<namespace>/<service>/<env>/
```

dan pastikan konsisten pada penamaan namespace, ingress host, dan secret management.
