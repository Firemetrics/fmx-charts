# fmx-instance

![Version: 2.3.0](https://img.shields.io/badge/Version-2.3.0-informational?style=flat-square)

## Values

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| argoCdNamespace | string | `"argocd"` | The namespace where Argo CD is installed. |
| backup.bucketName | string | `"backup"` | The name of the S3 bucket used for WAL archiving. |
| backup.enabled | bool | `false` | Enable WAL archiving for the Postgres cluster. |
| backup.endpoint | string | `"http://minio"` | The S3 bucket endpoint used for WAL archiving. |
| backup.region | string | `"auto"` | The S3 bucket region used for WAL archiving. |
| backup.userSecret.accessKeyKey | string | `"accessKey"` | The key in the secret containing the S3 access key. |
| backup.userSecret.name | string | `"minio-user"` | The secret containing the S3 user credentials for WAL archiving. |
| backup.userSecret.secretKeyKey | string | `"secretKey"` | The key in the secret containing the S3 secret key. |
| caCertsConfigMap.data | string | `""` | The content of the CA certificates. If empty, `caCertsConfigMap.existingConfigMap` must be set to true. |
| caCertsConfigMap.enabled | bool | `false` | Enable the creation of a ConfigMap containing CA certificates. |
| caCertsConfigMap.existingConfigMap | bool | `false` | Disable automatic creation of the CA certificates ConfigMap. |
| caCertsConfigMap.fileName | string | `"ca-certificates.crt"` | The file name of the CA certificates in the ConfigMap. |
| caCertsConfigMap.nameOverride | string | `""` | Name of the ConfigMap containing CA certificates. Defaults to "{prefix}-ca-certs". |
| chartRepoUrl | string | `"https://nexus.firemetricshealth.com/repository/helm-firemetrics/"` | The URL of the Firemetrics Helm charts repository. |
| chartRevisionOverride | string | `""` | The version of the Firemetrics Helm charts to use. Defaults to the current chart's version. |
| components.bootstrap.enabled | bool | `true` | Enable the database bootstrap job. |
| components.bootstrap.securityContext | object | `{}` | The security context for the bootstrap job. |
| components.bootstrap.valuesOverride | object | `{}` | Override the values for the bootstrap job Helm chart. |
| components.dicom.enabled | bool | `true` | Enable the DICOM component. |
| components.dicom.receiver.databaseUserSecret.name | string | `"dicom-receiver-db-user"` | The secret containing DICOM receiver database user credentials. |
| components.dicom.receiver.databaseUserSecret.passwordKey | string | `"password"` | The key in the secret containing the DICOM receiver database password. |
| components.dicom.receiver.databaseUserSecret.usernameKey | string | `"username"` | The key in the secret containing the DICOM receiver database username. |
| components.dicom.receiver.dicom.aet | string | `"FMX"` | The Application Entity Title (AET) for the DICOM receiver. |
| components.dicom.receiver.dicom.logFormat | string | `"json"` | The log format for the DICOM receiver ("plain" or "json"). |
| components.dicom.receiver.dicom.logLevel | string | `"INFO"` | The log level for the DICOM receiver. |
| components.dicom.receiver.dicom.numThreads | int | `8` | The number of worker threads for the DICOM receiver. |
| components.dicom.receiver.enabled | bool | `true` | Enable the DICOM receiver. |
| components.dicom.receiver.env | list | `[]` | Extra environment variables for the DICOM receiver pods. |
| components.dicom.receiver.exposedService.enabled | bool | `false` | Enable the creation of an exposed service for direct DICOM receiver access. |
| components.dicom.receiver.exposedService.servicePort | int | `11112` | The service port for the exposed DICOM receiver service. |
| components.dicom.receiver.exposedService.serviceType | string | `"LoadBalancer"` | The service type for the exposed DICOM receiver service. |
| components.dicom.receiver.image | string | `""` | Override the full DICOM receiver image (bypasses firemetricsVersion). |
| components.dicom.receiver.migration.enabled | bool | `false` | Enable the migration init container to run database migrations before starting the receiver. |
| components.dicom.receiver.volumeMounts | list | `[]` | Extra volume mounts for the DICOM receiver pods. |
| components.dicom.receiver.volumes | list | `[]` | Extra volumes for the DICOM receiver pods. |
| components.dicom.s3.bucketName | string | `"dicom"` | The S3 bucket name for DICOM files. |
| components.dicom.s3.enabled | bool | `false` | Enable S3 storage for DICOM files. |
| components.dicom.s3.endpoint | string | `"http://minio"` | The S3 bucket endpoint URL. |
| components.dicom.s3.endpointSyntax | string | `"path"` | The S3 endpoint syntax style (path or vhost). |
| components.dicom.s3.region | string | `"auto"` | The S3 bucket region. |
| components.dicom.s3.userSecret.accessKeyKey | string | `"accessKey"` | The key in the secret containing the S3 access key. |
| components.dicom.s3.userSecret.name | string | `"minio-user"` | The secret containing S3 user credentials for DICOM storage. |
| components.dicom.s3.userSecret.secretKeyKey | string | `"secretKey"` | The key in the secret containing the S3 secret key. |
| components.dicom.securityContext | object | `{}` | The security context for the DICOM pods. |
| components.dicom.valuesOverride | object | `{}` | Override the values for the DICOM Helm chart. |
| components.dicom.web.enabled | bool | `true` | Enable the DICOMweb server. |
| components.dicom.web.env | list | `[]` | Extra environment variables for the DICOMweb server pods. |
| components.dicom.web.exposedService.enabled | bool | `false` | Enable the creation of an exposed service for direct DICOMweb server access. |
| components.dicom.web.exposedService.servicePort | int | `11122` | The service port for the exposed DICOMweb server service (HTTP). |
| components.dicom.web.exposedService.serviceType | string | `"LoadBalancer"` | The service type for the exposed DICOMweb server service. |
| components.dicom.web.image | string | `"ghcr.io/umessen/dicom-rst-s3:latest"` | The image used for the DICOMweb server pods. |
| components.dicom.web.s3.aet | string | `"S3_STORAGE"` | The Application Entity Title (AET) for DICOM storage. |
| components.dicom.web.s3.concurrency | int | `8` | The S3 concurrency level for the DICOMweb server. |
| components.dicom.web.s3.stowTimeout | int | `10000` | The STOW-RS timeout in milliseconds. |
| components.dicom.web.server.aet | string | `"FMX"` | The Application Entity Title (AET) for the DICOMweb server. |
| components.dicom.web.server.gracefulShutdown | bool | `true` | Enable graceful shutdown for the DICOMweb server. |
| components.dicom.web.server.logLevel | string | `"INFO"` | The log level for the DICOMweb server. |
| components.dicom.web.server.maxUploadSize | int | `50000000` | The maximum upload size in bytes for the DICOMweb server. |
| components.dicom.web.server.requestTimeout | int | `60000` | The request timeout in milliseconds for the DICOMweb server. |
| components.dicom.web.volumeMounts | list | `[]` | Extra volume mounts for the DICOMweb server pods. |
| components.dicom.web.volumes | list | `[]` | Extra volumes for the DICOMweb server pods. |
| components.fuego.audit.otel.enable | bool | `true` | Emit an OpenTelemetry-shaped audit event for every FHIR request. Required for fmx-panel's audit logs page. |
| components.fuego.audit.otel.includeRequestBody | bool | `false` | Include the FHIR request body in the emitted audit event. |
| components.fuego.audit.otel.includeResponseBody | bool | `false` | Include the FHIR response body in the emitted audit event. |
| components.fuego.audit.otel.maxBodyBytes | int | `10000` | Truncate request/response bodies to this many bytes. Empty disables truncation. |
| components.fuego.enabled | bool | `true` | Enable the Fuego component. |
| components.fuego.env | list | `[]` | Extra environment variables for the Fuego pods. |
| components.fuego.hapi.enabled | bool | `true` | Enable the HAPI FHIR facade service. |
| components.fuego.hapi.env | list | `[]` | Extra environment variables for the HAPI pods. |
| components.fuego.hapi.features.validation.enabled | bool | `true` | Enable FHIR validation feature. |
| components.fuego.hapi.image | string | `"ghcr.io/firemetrics/fmx-hapi-facade:0.1.6"` | The image used for the HAPI pods. |
| components.fuego.hapi.initContainers | list | `[]` | Extra init containers for the HAPI pods. |
| components.fuego.hapi.oidcClientSecret.idKey | string | `"id"` | The key in the secret containing the OIDC client ID. |
| components.fuego.hapi.oidcClientSecret.name | string | `"hapi-oidc-client"` | The secret containing the OIDC client credentials for HAPI. |
| components.fuego.hapi.oidcClientSecret.secretKey | string | `"secret"` | The key in the secret containing the OIDC client secret. |
| components.fuego.hapi.securityContext | object | `{}` | The security context for the HAPI pods. |
| components.fuego.hapi.volumeMounts | list | `[]` | Extra volume mounts for the HAPI pods. |
| components.fuego.hapi.volumes | list | `[]` | Extra volumes for the HAPI pods. |
| components.fuego.image | string | `""` | Override the full Fuego image (bypasses firemetricsVersion). |
| components.fuego.livenessProbe | object | `{}` | Liveness probe configuration for the Fuego pods. |
| components.fuego.logging.format | string | `"json"` | The log format for Fuego ("plain" or "json"). |
| components.fuego.oidc.audience | string | `""` | Accepted values of the access token's `aud` claim, comma-separated. Empty: the audience is not checked. With the bundled Keycloak, tokens carry the Fuego FHIR base URL (`https://<hostname>/fhir/`) as audience. |
| components.fuego.oidc.tokenValidationMode | string | `""` | How Fuego checks access tokens: "introspection" or "jwt". Empty uses Fuego's default (introspection). |
| components.fuego.oidcClientSecret.idKey | string | `"id"` | The key in the secret containing the OIDC client ID. |
| components.fuego.oidcClientSecret.name | string | `"fuego-oidc-client"` | The secret containing the OIDC client credentials for Fuego. |
| components.fuego.oidcClientSecret.secretKey | string | `"secret"` | The key in the secret containing the OIDC client secret. |
| components.fuego.readinessProbe | object | `{}` | Readiness probe configuration for the Fuego pods. |
| components.fuego.securityContext | object | `{}` | The security context for the Fuego pods. |
| components.fuego.valuesOverride | object | `{}` | Override the values for the Fuego Helm chart. |
| components.fuego.volumeMounts | list | `[]` | Extra volume mounts for the Fuego pods. |
| components.fuego.volumes | list | `[]` | Extra volumes for the Fuego pods. |
| components.grafana.databaseUserSecret.name | string | `"grafana-db-user"` | The secret containing Grafana database user credentials. |
| components.grafana.databaseUserSecret.passwordKey | string | `"password"` | The key in the secret containing the Grafana database password. |
| components.grafana.databaseUserSecret.usernameKey | string | `"username"` | The key in the secret containing the Grafana database username. |
| components.grafana.enabled | bool | `true` | Enable the Grafana component. |
| components.grafana.env | list | `[]` | Extra environment variables for Grafana pods. |
| components.grafana.image | string | `"ghcr.io/firemetrics/firemetrics-dashboards:01e5524"` | The image used for Grafana pods. |
| components.grafana.livenessProbe | object | `{"failureThreshold":30,"httpGet":{"path":"/api/health","port":3000},"periodSeconds":10,"timeoutSeconds":30}` | Liveness probe configuration for Grafana pods. |
| components.grafana.oidcClientSecret.idKey | string | `"id"` | The key in the secret containing the OIDC client ID. |
| components.grafana.oidcClientSecret.name | string | `"grafana-oidc-client"` | The secret containing the OIDC client credentials for Grafana. |
| components.grafana.oidcClientSecret.secretKey | string | `"secret"` | The key in the secret containing the OIDC client secret. |
| components.grafana.persistence.enabled | bool | `true` | Enable persistence for Grafana. |
| components.grafana.persistence.requestedStorage | string | `"2Gi"` | The size of the Grafana data volume. |
| components.grafana.publicPath | string | `"/grafana"` | The public path for Grafana. |
| components.grafana.readinessProbe | object | `{"failureThreshold":3,"httpGet":{"path":"/api/health","port":3000},"initialDelaySeconds":5,"periodSeconds":10,"timeoutSeconds":30}` | Readiness probe configuration for Grafana pods. |
| components.grafana.securityContext | object | `{}` | The security context for Grafana pods. |
| components.grafana.valuesOverride | object | `{}` | Override the values for the Grafana Helm chart. |
| components.grafana.volumeMounts | list | `[]` | Extra volume mounts for Grafana pods. |
| components.grafana.volumes | list | `[]` | Extra volumes for Grafana pods. |
| components.ingress.enabled | bool | `true` | Enable the ingress component. |
| components.ingress.valuesOverride | object | `{}` | Override the values for the ingress Helm chart. |
| components.keycloak.adminSecret.name | string | `"keycloak-admin"` | The secret containing the Keycloak admin credentials. |
| components.keycloak.adminSecret.passwordKey | string | `"password"` | The key in the secret containing the Keycloak admin password. |
| components.keycloak.adminSecret.usernameKey | string | `"username"` | The key in the secret containing the Keycloak admin username. |
| components.keycloak.databaseName | string | `"keycloak"` | The database name used by Keycloak. |
| components.keycloak.databaseUserSecret.name | string | `"keycloak-db-user"` | The secret containing the Keycloak database user credentials. |
| components.keycloak.databaseUserSecret.passwordKey | string | `"password"` | The key in the secret containing the Keycloak database password. |
| components.keycloak.databaseUserSecret.usernameKey | string | `"username"` | The key in the secret containing the Keycloak database username. |
| components.keycloak.enabled | bool | `true` | Enable the Keycloak component. |
| components.keycloak.env | list | `[]` | Extra environment variables for the Keycloak pods. |
| components.keycloak.image | string | `"quay.io/keycloak/keycloak:26.3.2"` | The image used for the Keycloak pods. |
| components.keycloak.importRealm | bool | `true` | Enable realm initialization for Keycloak. |
| components.keycloak.publicPath | string | `"/auth"` | The public path for Keycloak. |
| components.keycloak.securityContext | object | `{}` | The security context for the Keycloak pods. |
| components.keycloak.valuesOverride | object | `{}` | Override the values for the Keycloak Helm chart. |
| components.keycloak.volumeMounts | list | `[]` | Extra volume mounts for the Keycloak pods. |
| components.keycloak.volumes | list | `[]` | Extra volumes for the Keycloak pods. |
| components.loki.alloy.config.jsonProcessing.labelFields | object | `{"fmx_audit_event_type":"fields.\"fmx.audit_event_type\"","fmx_service_name":"fields.\"fmx.service_name\"","level":"level"}` | Map of indexed Loki label name to JSON expression. Plain field names extract top-level keys; nested expressions like `fields."fmx.audit_event_type"` extract nested keys. The `fmx_*` defaults are required by fmx-panel's audit logs page. |
| components.loki.alloy.config.namespaces | list | `[]` | List of namespaces to collect logs from. Empty list means all namespaces. |
| components.loki.alloy.enabled | bool | `true` | Enable log collection (the Alloy collector is deployed by the monitoring component; this flag controls its log pipeline). |
| components.loki.enabled | bool | `false` | Enable the Loki log aggregation component. |
| components.loki.loki.config.retentionPeriod | string | `"744h"` | Log retention period (default: 31 days). |
| components.loki.loki.enabled | bool | `true` | Enable Loki deployment. |
| components.loki.loki.image | string | `"grafana/loki:3.4.2"` | The image used for Loki pods. |
| components.loki.persistence.enabled | bool | `true` | Enable persistence for Loki data. |
| components.loki.persistence.requestedStorage | string | `"10Gi"` | The size of the Loki data volume. |
| components.loki.service.enabled | bool | `true` | Enable the Loki service. |
| components.loki.service.nameOverride | string | `""` | Override the service name. |
| components.loki.valuesOverride | object | `{}` | Override the values for the Loki Helm chart. |
| components.minio.chartRepoUrl | string | `"https://operator.min.io"` | The image used for the MinIO pods. |
| components.minio.configSecretName | string | `"minio-config"` | The configuration secret for MinIO. |
| components.minio.enabled | bool | `true` | Enable the MinIO component. |
| components.minio.exposedService.enabled | bool | `false` | Enable the creation of an exposed service for direct MinIO access. |
| components.minio.exposedService.servicePort | int | `9000` | The service port for the exposed MinIO service. |
| components.minio.exposedService.serviceType | string | `"LoadBalancer"` | The service type for the exposed MinIO service. |
| components.minio.size | string | `"10Gi"` | The size of the MinIO data volume. |
| components.minio.valuesOverride | object | `{}` | Override the values for the MinIO Helm chart. |
| components.monitoring.alloy.image | string | `"grafana/alloy:v1.12.2"` | The image used for the Alloy collector pods. |
| components.monitoring.enabled | bool | `false` | Enable the cluster monitoring component: metric collection via the Alloy collector, a local Prometheus, kube-state-metrics, and the infrastructure dashboard in Grafana. The Alloy collector is also deployed when Loki is enabled (it hosts the log pipeline). |
| components.monitoring.keepList | list | `[]` | Replace the monitoring chart's default metric keep-list (empty uses the chart default). Prefer this over valuesOverride for storing additional metrics. |
| components.monitoring.kubeStateMetrics.image | string | `"registry.k8s.io/kube-state-metrics/kube-state-metrics:v2.16.0"` | The image used for the kube-state-metrics pod. |
| components.monitoring.prometheus.image | string | `"docker.io/prom/prometheus:v3.5.0"` | The image used for the Prometheus pod. |
| components.monitoring.prometheus.persistence.enabled | bool | `true` | Enable persistence for Prometheus data. |
| components.monitoring.prometheus.persistence.requestedStorage | string | `"5Gi"` | The size of the Prometheus data volume. |
| components.monitoring.prometheus.retentionSize | string | `"4GB"` | Size-based retention cap for stored metrics (hard backstop; keep below the data volume size). |
| components.monitoring.prometheus.retentionTime | string | `"10d"` | Time-based retention for stored metrics. |
| components.monitoring.scrape.certManager.address | string | `"cert-manager.cert-manager.svc.cluster.local:9402"` | Address of the cert-manager Prometheus metrics endpoint. |
| components.monitoring.scrape.certManager.enabled | bool | `true` | Scrape cert-manager. Disable if the cluster uses its own certificate management instead of the cert-manager installed by fmx-cluster. |
| components.monitoring.scrape.traefik.address | string | `"traefik-metrics.traefik.svc.cluster.local:9100"` | Address of the Traefik Prometheus metrics endpoint. |
| components.monitoring.scrape.traefik.enabled | bool | `true` | Scrape the Traefik ingress controller. Disable if the cluster uses its own ingress instead of the Traefik installed by fmx-cluster. |
| components.monitoring.scrapeInterval | string | `"60s"` | The interval applied to all metric scrapes and probes. |
| components.monitoring.valuesOverride | object | `{}` | Override the values for the monitoring Helm chart. Caution: this replaces ALL generated values, including the log-pipeline wiring the Loki component depends on (logs.enabled, lokiUrl, labelFields) and the probe targets — when set, you must provide those yourself. To only extend the stored metrics, use monitoring.keepList instead. |
| components.panel.databaseUserSecret.name | string | `"panel-db-user"` | The secret containing Panel database user credentials. |
| components.panel.databaseUserSecret.passwordKey | string | `"password"` | The key in the secret containing the Panel database password. |
| components.panel.databaseUserSecret.usernameKey | string | `"username"` | The key in the secret containing the Panel database username. |
| components.panel.enabled | bool | `true` | Enable the Panel component. |
| components.panel.env | list | `[]` | Extra environment variables for the Panel pods. |
| components.panel.featureFlags | list | `["resource_explorer","nocode_builder","sql_editor","audit_logs"]` | The features enabled in the Panel. `audit_logs` requires `components.loki.enabled: true` so the Panel can query Loki. |
| components.panel.image | string | `"ghcr.io/firemetrics/fmx-panel:v1.10.1"` | The image used for the Panel pods. |
| components.panel.mcpApiKeySecret.enabled | bool | `false` | Enable the MCP API key for the Panel AI assistant. |
| components.panel.mcpApiKeySecret.key | string | `"api-key"` | The key in the secret containing the MCP API key. |
| components.panel.mcpApiKeySecret.name | string | `"mcp-api-key"` | The secret containing the MCP API key. |
| components.panel.mcpUrl | string | `"https://mcp.firemetrics.ai/mcp"` | The MCP server URL for the Panel AI assistant. |
| components.panel.oidc.audience | string | `""` | The OIDC audience used by the Panel. Defaults to the public URL of the Panel. |
| components.panel.oidc.clientSecret.idKey | string | `"id"` | The key in the secret containing the OIDC client ID. |
| components.panel.oidc.clientSecret.name | string | `"panel-oidc-client"` | The secret containing the OIDC client credentials for Panel. |
| components.panel.oidc.clientSecret.secretKey | string | `"secret"` | The key in the secret containing the OIDC client secret. |
| components.panel.openaiApiKeySecret.enabled | bool | `false` | Enable the OpenAI API key for the Panel. |
| components.panel.openaiApiKeySecret.key | string | `"api-key"` | The key in the secret containing the OpenAI API key for the Panel. |
| components.panel.openaiApiKeySecret.name | string | `"openai-api-key"` | The secret containing the OpenAI API key for the Panel. |
| components.panel.publicPath | string | `"/panel"` | The public path for the Panel. |
| components.panel.securityContext | object | `{}` | The security context for the Panel pods. |
| components.panel.valuesOverride | object | `{}` | Override the values for the Panel Helm chart. |
| components.panel.volumeMounts | list | `[]` | Extra volume mounts for the Panel pods. |
| components.panel.volumes | list | `[]` | Extra volumes for the Panel pods. |
| components.postgres.allowedSourceRanges | list | `[]` | List of CIDR blocks allowed to access the Postgres cluster if `enableMasterLoadBalancer` is true. Use `["0.0.0.0/0"]` to allow access from anywhere. |
| components.postgres.clone | object | `{}` | Bootstrap the Postgres cluster from the WAL archive written by `backup` instead of initialising an empty one. Passed through verbatim to the Postgres Operator's `clone` spec. Empty in normal operation; set only to restore. See `charts/fmx-postgres/templates/manifest.yaml` for the expected shape. |
| components.postgres.clusterNameOverride | string | `""` | The name of the Postgres cluster. Defaults to "{prefix}-postgres". |
| components.postgres.enableMasterLoadBalancer | bool | `false` | Enable the creation of a LoadBalancer service for the Postgres master pod. |
| components.postgres.enableReplicaLoadBalancer | bool | `false` | Enable the creation of a LoadBalancer service for the Postgres master pod. |
| components.postgres.enabled | bool | `true` | Enable the Postgres cluster managed by Postgres Operator. |
| components.postgres.extraEnv | list | `[]` | Extra environment variables for the Postgres cluster pods. |
| components.postgres.numberOfInstances | int | `1` | The number of Postgres instances in the cluster. |
| components.postgres.podServiceAccountNameOverride | string | `""` | The name of the Postgres cluster. Defaults to "postgres-pod". |
| components.postgres.postgresql | object | `{"parameters":{"max_locks_per_transaction":"512","shared_buffers":"2GB","shared_preload_libraries":"bg_mon,pg_stat_statements,pgextwlist,pg_auth_mon,set_user,timescaledb,pg_cron,pg_stat_kcache,fhirql","work_mem":"256MB"},"version":"17"}` | The [PostgreSQL parameters](https://github.com/zalando/postgres-operator/blob/v1.14.0/docs/reference/cluster_manifest.md#postgres-parameters). |
| components.postgres.resources | object | `{"limits":{"cpu":"32","memory":"128Gi"},"requests":{"cpu":"10m","memory":"100Mi"}}` | The resource requests and limits for the Postgres cluster pods. |
| components.postgres.spiloFSGroup | int | `103` |  |
| components.postgres.spiloRunAsGroup | int | `103` |  |
| components.postgres.spiloRunAsUser | int | `101` |  |
| components.postgres.teamId | string | `""` | The name of the team that owns the Postgres cluster. |
| components.postgres.valuesOverride | object | `{}` | Override the values for the Postgres cluster Helm chart. |
| components.postgres.volume.size | string | `"10Gi"` | The size of the Postgres data volume. |
| database.dbname | string | `"firemetrics"` | The database name used by the Firemetrics instance. |
| database.existingSuperUserSecret | string | `""` | The database super user used by the Firemetrics instance to manage the Postgres instance. Defaults to the user created by Postgres Operator. |
| database.hostnameOverride | string | `""` | The database host used by the Firemetrics instance. Defaults to the Postgres cluster created by this chart. |
| database.port | int | `5432` | The database port used by the Firemetrics instance. |
| firemetricsVersion | string | `"v0.16.0"` | The version tag for core Firemetrics images (fuego, dicom_receiver, spilo). |
| hostname | string | `""` | The hostname for the Firemetrics instance (deprecated, use ingress.fqdn instead). |
| imagePullSecret | string | `""` | The image pull secret used for the Firemetrics instance. |
| ingress.fqdn | string | `"example.com"` | The FQDN for the Firemetrics instance. |
| ingress.http_port | int | `80` | The HTTP port for the Firemetrics instance. |
| ingress.https_port | int | `443` | The HTTPS port for the Firemetrics instance. |
| oidc.authUrlOverride | string | `""` | The OIDC authentication URL. Defaults to the Keycloak instance created by this chart. |
| oidc.discoveryUrlOverride | string | `""` | The OIDC discovery URL. Defaults to the Keycloak instance created by this chart. |
| oidc.enabled | bool | `true` | Enable OIDC authentication for the Firemetrics instance. |
| oidc.keycloakRealm | string | `"firemetrics"` | The Keycloak realm used for OIDC authentication. Only relevant if Keycloak is enabled. |
| oidc.signoutUrlOverride | string | `""` | The OIDC sign-out URL. Defaults to the Keycloak instance created by this chart. |
| oidc.tokenUrlOverride | string | `""` | The OIDC token URL. Defaults to the Keycloak instance created by this chart. |
| oidc.userinfoUrlOverride | string | `""` | The OIDC user info URL. Defaults to the Keycloak instance created by this chart. |
| referentialIntegrity.enforceOnDelete | bool | `false` | Enable referential integrity enforcement on delete operations. Defaults to `false` for performance reasons. |
| referentialIntegrity.enforceOnWrite | bool | `false` | Enable referential integrity enforcement on create and update operations. Defaults to `false` for performance reasons. |
| spiloImage | string | `""` | Override the full Spilo image (bypasses firemetricsVersion). |
| spiloImagePrefix | string | `"4.0-p2-"` | The tag prefix for the Spilo Postgres image (prepended to firemetricsVersion). |
| syncPolicy | object | `{"automated":{"prune":false,"selfHeal":false}}` | The sync policy used for all applications created by this chart. |
| tls.certManager.enabled | bool | `false` | Enable cert-manager integration for automatic TLS certificate management. |
| tls.certManager.issuer | string | `"letsencrypt"` | Name of the cert-manager ClusterIssuer to use for TLS certificate issuance. |
| tls.enabled | bool | `false` | Enable TLS for the Firemetrics instance. |
| tls.existingSecret | bool | `false` | Disable automatic creation of the TLS secret. |
| tls.secretNameOverride | string | `""` | Name of the Kubernetes secret containing the TLS certificate and key. Defaults to "{prefix}-tls-cert". |
| workerCount | int | `4` | The number of worker processes to start for background tasks. |

----------------------------------------------
Autogenerated from chart metadata using [helm-docs v1.14.2](https://github.com/norwoodj/helm-docs/releases/v1.14.2)
