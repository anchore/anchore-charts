# Anchore Enterprise Helm Chart

> :exclamation: **Important:** View the **[Chart Release Notes](#release-notes)** for the latest changes prior to installation or upgrading.

This Helm chart deploys Anchore Enterprise on a [Kubernetes](http://kubernetes.io) cluster using the [Helm](https://helm.sh) package manager.

Anchore Enterprise is an software bill of materials (SBOM) - powered software supply chain management solution designed for a cloud-native world. It provides continuous visibility into supply chain security risks. Anchore Enterprise takes a developer-friendly approach that minimizes friction by embedding automation into development toolchains to generate SBOMs and accurately identify vulnerabilities, malware, misconfigurations, and secrets for faster remediation.

See the [Anchore Enterprise Documentation](https://docs.anchore.com) for more details.

## Table of Contents

- [Prerequisites](#prerequisites)
- [Installing the Chart](#installing-the-chart)
- [Installing on Openshift](#installing-on-openshift)
- [Upgrading](#upgrading-the-chart)
  - [The kubectl Image Used by Upgrades](#the-kubectl-image-used-by-upgrades)
- [Uninstalling the Chart](#uninstalling-the-chart)
- [Configuration](#configuration)
  - [External Database Requirements](#external-database-requirements)
  - [Installing on Openshift](#installing-on-openshift)
  - [Database Secret Encryption](#database-secret-encryption)
  - [Using a Private Registry](#using-a-private-registry)
  - [Analyzer Image Layer Cache Configuration](#analyzer-image-layer-cache-configuration)
  - [Configuring Object Storage](#configuring-object-storage)
  - [Configuring Analysis Archive Storage](#configuring-analysis-archive-storage)
  - [Existing Secrets](#existing-secrets)
  - [Ingress](#ingress)
  - [Prometheus Metrics](#prometheus-metrics)
  - [Scaling Individual Services](#scaling-individual-services)
  - [Using TLS Internally](#using-tls-internally)
- [Object storage migration](#object-storage-migration)
- [Parameters](#parameters)
- [Release Notes](#release-notes)

## Prerequisites

- [Helm](https://helm.sh/) >=3.8
- [Kubernetes](https://kubernetes.io/) >=1.23

## Installing the Chart

This guide covers deploying Anchore Enterprise on a Kubernetes cluster with the default configuration. Refer to the [Configuration](#configuration) section for additional guidance on production deployments.

1. **Create a Kubernetes Secret for License File**: Generate a Kubernetes secret to store your Anchore Enterprise license file.

    ```shell
    export NAMESPACE=anchore
    export LICENSE_PATH="license.yaml"

    kubectl create secret generic anchore-enterprise-license --from-file=license.yaml=${LICENSE_PATH} -n ${NAMESPACE}
    ```

2. **Create a Kubernetes Secret for DockerHub Credentials**: Generate another Kubernetes secret for DockerHub credentials. These credentials should have access to private Anchore Enterprise repositories. We recommend that you create a brand new DockerHub user for these pull credentials. Contact [Anchore Support](https://get.anchore.com/contact/) to obtain access.

    ```shell
    export NAMESPACE=anchore
    export DOCKERHUB_PASSWORD="password"
    export DOCKERHUB_USER="username"
    export DOCKERHUB_EMAIL="example@email.com"

    kubectl create secret docker-registry anchore-enterprise-pullcreds --docker-server=docker.io --docker-username=${DOCKERHUB_USER} --docker-password=${DOCKERHUB_PASSWORD} --docker-email=${DOCKERHUB_EMAIL} -n ${NAMESPACE}
    ```

3. **Add Chart Repository & Deploy Anchore Enterprise**: Create a custom values file, named `anchore_values.yaml`, to override any chart parameters. Refer to the [Parameters](#parameters) section for available options.

    > :exclamation: **Important**: Default passwords are specified in the chart. It's highly recommended to modify these before deploying.

    ```shell
    export NAMESPACE=anchore
    export RELEASE=my-release

    helm repo add anchore https://charts.anchore.io
    helm install ${RELEASE} -n ${NAMESPACE} anchore/enterprise -f anchore_values.yaml
    ```

    > **Note**: This chart requires a user-provided PostgreSQL database. See the [External Database](#external-database-requirements) section for details on configuring your database connection.

4. **Post-Installation Steps**: Anchore Enterprise will take some time to initialize. Use the following [anchorectl](https://docs.anchore.com/current/docs/deployment/anchorectl/) commands to check the system status:

    ```shell
    export NAMESPACE=anchore
    export RELEASE=my-release
    export ANCHORECTL_URL=http://localhost:8228/v1/
    export ANCHORECTL_PASSWORD=$(kubectl get secret -n ${NAMESPACE} "${RELEASE}-enterprise" -o jsonpath='{.data.ANCHORE_ADMIN_PASSWORD}' | base64 -d -)

    kubectl port-forward -n ${NAMESPACE} svc/${RELEASE}-enterprise-api 8228:8228 # port forward for anchorectl in another terminal
    anchorectl system status # anchorectl defaults to the user admin, and to the password ${ANCHORECTL_PASSWORD} automatically if set
    ```

    > **Tip**: List all releases using `helm list`

### Installing on Openshift

You will need to either disable or properly set the parameters for `containerSecurityContext`, `runAsUser`, and `fsGroup` for the `ui-redis` dependency. Also, by default, Anchore Enterprise creates a user that normally runs the application with a uid/gid/group of 1000. If your deployment uses any other user as openshift usually does, you will need to update the HOME environment variable to a directory where the analyzer service can write to.

For example:

1. **Deploy the enterprise chart with appropriate values:**

    ```shell
    helm install anchore anchore/enterprise \
      --set securityContext.fsGroup=null \
      --set securityContext.runAsGroup=null \
      --set securityContext.runAsUser=null \
      --set ui-redis.master.podSecurityContext.enabled=false \
      --set ui-redis.master.containerSecurityContext.enabled=false \
      --set postgresql.externalEndpoint=<POSTGRES_ENDPOINT> \
      --set analyzer.extraEnv[0].name=HOME \
      --set analyzer.extraEnv[0].value=/tmp
    ```

    > **Note:** disabling the containerSecurityContext and podSecurityContext may not be suitable for production. See [Redhat's documentation](https://docs.openshift.com/container-platform/4.13/authentication/managing-security-context-constraints.html#managing-pod-security-policies) on what may be suitable for production. For more information on the openshift.io/sa.scc.uid-range annotation, see the [openshift docs](https://docs.openshift.com/dedicated/authentication/managing-security-context-constraints.html#security-context-constraints-pre-allocated-values_configuring-internal-oauth)

#### Example Openshift values file

```yaml
# NOTE: This is not a production ready values file for an openshift deployment.

securityContext:
  fsGroup: null
  runAsGroup: null
  runAsUser: null
postgresql:
  externalEndpoint: <POSTGRES_ENDPOINT>
ui-redis:
  master:
    podSecurityContext:
      enabled: false
    containerSecurityContext:
      enabled: false
analyzer:
  extraEnv:
    - name: HOME
      value: /tmp
```

## Upgrading the Chart

> :exclamation: **Important:** View the **[Chart Release Notes](#release-notes)** for the latest changes prior to upgrading.

A Helm pre-upgrade hook initiates a Kubernetes job that scales down all active Anchore Enterprise pods and handles the Anchore database upgrade.

The Helm upgrade is marked as successful only upon the job's completion. This process causes the Helm client to pause until the job finishes and new Anchore Enterprise pods are initiated. To monitor the upgrade, follow the logs of the upgrade jobs. These jobs are automatically removed after a subsequent successful Helm upgrade.

  ```shell
  export NAMESPACE=anchore
  export RELEASE=my-release

  helm upgrade ${RELEASE} -n ${NAMESPACE} anchore/enterprise -f anchore_values.yaml
  ```

An optional post-upgrade hook is available to perform Anchore Enterprise upgrades without forcing all pods to terminate prior to running the upgrade. This is the same upgrade behavior that was enabled by default in the legacy anchore-engine chart. To enable the post-upgrade hook, set `upgradeJob.usePostUpgradeHook=true` in your values file.

### The kubectl Image Used by Upgrades

The pre-upgrade hook (and the object storage migration job) scales the Anchore deployments down before touching the database, and it needs a `kubectl` binary to do it. `kubectlImage` selects that image and `kubectlImage.shell` tells the chart what the image contains, because kubectl images differ in whether they ship a shell at all.

| `kubectlImage.shell` | Use with | How the scale-down runs |
| --- | --- | --- |
| `/bin/bash` (default) | `bitnamilegacy/kubectl` (the chart default), `alpine/k8s`, `dtzar/helm-kubectl` | one init container running a script |
| `/bin/sh` | `alpine/kubectl` and other slim images whose only shell is busybox ash | the same script, which is POSIX |
| `""` | any kubectl image, including distroless ones such as `registry.k8s.io/kubectl` and `rancher/kubectl` | three init containers, each a single `kubectl` invocation |

`""` is the setting that works with the widest range of images: it only requires `kubectl` to be on the image's `PATH`, which every kubectl image provides, so it is the one to reach for if you do not know what is inside the image you are pointing at. It is not the most forgiving setting at run time, though. Read the trade-offs below before choosing it, particularly if you enable `osaaMigrationJob`. A scripted mode remains the default because it is the existing behaviour, unchanged.

The chart ships `bitnamilegacy/kubectl` as the default. Bitnami has frozen that repository, so it no longer receives updates and you will want to point this value somewhere else. Nothing in the upgrade depends on Bitnami specifically.

Note that `shell:` written bare is YAML `null`, not an empty string, and selects the `/bin/bash` default. Against a distroless image that fails at run time with `exec: "/bin/bash": not found`. Quote it: `shell: ""`.

`kubectlImage` also still accepts a plain reference string, such as `kubectlImage: bitnamilegacy/kubectl:1.30`. That form has nowhere to carry a shell, so it keeps the `/bin/bash` default and behaves exactly as it did before this value existed. Move to the dict form to select another mode.

To use the upstream Kubernetes image, which contains the `kubectl` binary and nothing else:

```yaml
kubectlImage:
  registry: registry.k8s.io
  repository: kubectl
  tag: v1.33.4
  shell: ""
```

**Shell-free mode gives up two behaviours.** Both follow from a single `kubectl` call having no way to branch or loop.

First, `kubectl scale` treats a label selector that matches no deployments as an error, and it has no `--ignore-not-found`, so there is no way to express "scale these down if any exist" in one invocation. A scripted mode treats an empty result as normal, because a release whose deployments have been deleted is expected to have them recreated by the upgrade. Shell-free mode fails that case with `no objects passed to scale`.

This is not a one-off. A release whose deployments do not exist, because an install failed partway or they were deleted, stays in that state until something recreates them, so in shell-free mode *every* `helm upgrade` fails at the scale-down until you intervene. With `osaaMigrationJob.enabled`, which renders its own scale-down on every upgrade, that applies there too.

To recover, point `kubectlImage` back at a shell-capable image **and** set `shell` to a shell that image actually has, then run the upgrade once. Both have to change together: leaving a distroless image in place and setting `shell: /bin/bash` fails at run time with `exec: "/bin/bash": not found`. The chart defaults are one such pair:

```yaml
kubectlImage:
  registry: ""
  repository: bitnamilegacy/kubectl
  tag: "1.30"
  shell: /bin/bash
```

That upgrade recreates the deployments, after which you can switch back. `kubectl scale` is not a way out of this: it cannot recreate a Deployment that does not exist.

Second, the two modes are strict about different things while draining, and neither covers everything:

| | scripted (`/bin/bash`, `/bin/sh`) | shell-free (`""`) |
| --- | --- | --- |
| a pod created *during* the drain | waited on, it re-lists every 5s | **not waited on**, `kubectl wait` fixes its set at the start |
| a pod still starting (phase `Pending`) when the drain begins | **not waited on**, it counts only `Running` pods | waited on |
| a pod that can never start (unschedulable) | carries on | **blocks**, and Helm timing out does not end it (see below) |

In practice the deployments have been scaled to zero before the drain begins, so nothing should be creating pods; a controller that reconciles the release back, such as Argo CD self-heal, is the case that would. Both modes fail the upgrade rather than proceeding if they cannot confirm the services are down.

The third row is the one worth planning for, because the shell-free drain waits indefinitely by design and Helm giving up does not stop it. If one Anchore pod cannot be scheduled (node pressure, an unbound PVC), the scripted modes count only `Running` pods, see zero and carry on, while the shell-free drain blocks. Helm then aborts at its own timeout, but the hook job keeps running: the hook is annotated `hook-delete-policy: before-hook-creation`, which removes the previous job when the next upgrade starts rather than cleaning up a failed one. Because the deployments are already at zero replicas, Anchore stays down until someone resolves what is blocking the pod and deletes the hook job by hand. That is the safer failure of the two, since the alternative is a database upgrade running against live services, but it is not self-clearing.

If the first row matters to you, keep a shell. `alpine/kubectl` works with `/bin/sh` and is a small, maintained image.

One smaller difference: an RBAC failure surfaces as kubectl's own `Forbidden` message rather than the script's explanation of which permissions the service account needs, and the drain reports progress through `kubectl wait` rather than listing the pods it is still waiting on.

## Uninstalling the Chart

To completely remove the Anchore Enterprise deployment and associated Kubernetes resources, follow the steps below:

  ```shell
  export NAMESPACE=anchore
  export RELEASE=my-release

  helm uninstall ${RELEASE} -n ${NAMESPACE}
  ```

After deleting the helm release, there are still a few persistent volume claims to delete. Delete these only if you're certain you no longer need them.

  ```shell
  export NAMESPACE=anchore
  export RELEASE=my-release

  kubectl get pvc -n ${NAMESPACE}
  ```

## Configuration

This section outlines some of the available configuration options for Anchore Enterprise. The default settings are specified in the bundled [values file](https://github.com/anchore/anchore-charts-dev/blob/main/stable/enterprise/values.yaml). To customize these settings, create your own `anchore_values.yaml` file and populate it with the configuration options you wish to override. To apply your custom configuration during installation, pass your custom values file to the `helm install` command:

```shell
export NAMESPACE=anchore
export RELEASE="my-release"

helm install ${RELEASE} -n ${NAMESPACE} anchore/enterprise -f custom_values.yaml
```

For additional guidance on customizing your Anchore Enterprise deployment, reach out to [Anchore Support](https://get.anchore.com/contact/).

### External Database Requirements

Anchore Enterprise requires a PostgreSQL-compatible database **version 17 or above with the `pg_cron` extension installed and enabled**. For production environments, leveraging managed database services like AWS RDS or Google Cloud SQL is advised. This chart requires you to provide your own PostgreSQL database.

For optimal performance, allocate a minimum of 100GB storage to accommodate images, tags, subscriptions, policies, and other data entities. Furthermore, configure the database to support a minimum of 2,000 client connections. This limit may need to be adjusted upward if you're running more Anchore services than the default configuration.

#### External Postgres Database Configuration

```yaml
postgresql:
  externalEndpoint: <HOSTNAME>
  auth:
    password: <PASSWORD>
    username: <USER>
    database: <DATABASE>

anchoreConfig:
  database:
    ssl: true
    sslMode: require
```

#### RDS Postgres Database Configuration

Please note that automatic password rotation using AWS Secrets Manager is enabled by default upon provisioning a new RDS cluster however this feature is not currently supported by Anchore Enterprise.

#### RDS Postgres Database Configuration With TLS

To obtain a comprehensive AWS RDS PostgreSQL certificate bundle, which includes both intermediate and root certificates for all AWS regions, you can download it [here](https://truststore.pki.rds.amazonaws.com/global/global-bundle.pem). An example of creating the certificate secret can be found in [TLS Configuration](#using-tls-internally).

```yaml
postgresql:
  externalEndpoint: <HOSTNAME>
  auth:
    password: <PASSWORD>
    username: <USER>
    database: <DATABASE>

certStoreSecretName: some-cert-store-secret

anchoreConfig:
  database:
    ssl: true
    sslMode: verify-full
    # sslRootCertName is the name of the Postgres root CA certificate stored in certStoreSecretName
    sslRootCertFileName: postgres-root-ca-cert
```

#### NG vs Legacy Database Driver Arguments

Anchore Enterprise legacy services use psycopg2, while ng services use psycopg3. Because the two drivers may expect different parameter names (e.g. `timeout` vs `connect_timeout`), separate override fields are provided:

- `anchoreConfig.database.dbConnectArgs` / `anchoreConfig.database.engineArgs` — used by legacy (psycopg2) services
- `anchoreConfig.database.ngDbConnectArgs` / `anchoreConfig.database.ngEngineArgs` — used by ng (psycopg3) services

When these override fields are empty (the default), both legacy and ng services fall back to the individual settings (`timeout`, `db_pool_size`, `db_pool_max_overflow`, etc.) with appropriate key name mappings.

#### Google CloudSQL Database Configuration

```yaml
## anchore_values.yaml
postgresql:
  auth:
    password: <CLOUDSQL-PASSWORD>
    username: <CLOUDSQL-USER>
    database: <CLOUDSQL-DATABASE>

cloudsql:
  enabled: true
  instance: "project:zone:instancename"
  # If using Kubernetes v1.29+ (i.e. sidecar support in your cluster) set useSideCar true
  useSideCar: true
  # Optional existing service account secret to use. See https://cloud.google.com/sql/docs/postgres/authentication
  useExistingServiceAcc: true
  # If using an existing Service Account, you must create a secret (named my_service_acc in the example below)
  # which includes the JSON token from Google's IAM (corresponding to for_cloudsql.json in the example below)
  serviceAccSecretName: my_service_acc
  serviceAccJsonName: for_cloudsql.json
```

### Database Secret Encryption

Anchore Enterprise can encrypt sensitive values stored in the database — registry credentials and other secrets. The values themselves are encrypted strings, so they stay encrypted on disk, in flight between services, and in memory until the point of use. This is broader than typical "encryption at rest", which only addresses the storage layer.

**Encryption is opt-in** — it is controlled entirely by whether you supply encryption keys. With no keys configured (the default) those values are stored as plaintext. This default exists so existing deployments are not broken by upgrades; new installs are encouraged to enable encryption.

To enable encryption, configure keys using one of the options below. Supplying the current key is all that is required to turn encryption on.

Two encryption keys are supported: a `current` key used to encrypt new data, and an optional `previous` key retained so the application can decrypt older values during a rotation. **Order matters** — `current` is always read first.

#### Generating a key

Each key must be a 32-byte value, base64url-encoded. Generate one with:

```bash
python3 -c "import secrets, base64; print(base64.urlsafe_b64encode(secrets.token_bytes(32)).decode())"
```

Keys must be supplied via a Kubernetes secret you create — inline values are not supported. Two paths:

#### Option 1: Dedicated encryption secret (`encryption.existingSecret`)

Create a secret containing just the encryption keys and point the chart at it. Useful when keys are managed by a workflow separate from the Helm release (Vault, External Secrets, sealed-secrets, etc.).

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: my-db-encryption-keys
type: Opaque
stringData:
  currentKey: "REPLACE_WITH_GENERATED_KEY"
  previousKey: ""   # optional
```

```yaml
anchoreConfig:
  database:
    encryption:
      existingSecret: my-db-encryption-keys
      # override these if your secret uses different data keys
      currentKeySecretKey: currentKey
      previousKeySecretKey: previousKey
```

#### Option 2: Top-level existing secret (`useExistingSecrets: true`)

When the chart is configured to use a single pre-existing top-level secret (see [Existing Secrets](#existing-secrets)), add the encryption keys as env vars in that same secret.

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: anchore-enterprise-env
type: Opaque
stringData:
  ANCHORE_ADMIN_PASSWORD: foobar1234
  # ... other ANCHORE_* env vars
  ANCHORE_DB_ENCRYPTION_KEY_CURRENT: "REPLACE_WITH_GENERATED_KEY"
  ANCHORE_DB_ENCRYPTION_KEY_PREVIOUS: ""   # optional
```

```yaml
useExistingSecrets: true
```

Adding `ANCHORE_DB_ENCRYPTION_KEY_CURRENT` to that secret is what turns encryption on. If you'd rather keep encryption keys in a *separate* secret even with `useExistingSecrets: true`, set `anchoreConfig.database.encryption.existingSecret` and the chart will source the keys from there instead.

#### Leaving encryption disabled (default)

With no encryption keys configured (the default), Anchore Enterprise stores registry credentials (and other sensitive values) **as plaintext** in the database. In this mode the chart omits the key env vars from each deployment; the `keys:` list is still rendered in the service config but the unset key variables are dropped, leaving an empty keyring — so no key configuration is required.

This is the default to keep existing deployments working through upgrades. For new installs, enabling encryption is recommended.

### Using a Private Registry

Every image this chart deploys is a set of parts rather than one opaque string:

```yaml
image:
  registry: ""                  # empty -> taken from global.imageRegistryHost
  repository: anchore/enterprise
  digest: sha256:5d61...
  tag: ""                       # set this to deploy a tag instead of the pinned digest
```

#### How the registry is chosen

There are three levels, most specific first:

| Level | Where | Wins over |
| --- | --- | --- |
| 1. Per-image `registry` | `image.registry`, `ui.image.registry`, `kubectlImage.registry`, `cloudsql.image.registry`, `scratchVolume.fixerInitContainerImage.registry` | everything below |
| 2. `global.imageRegistryHost` | one value for the whole chart | the chart defaults |
| 3. Chart default | `docker.io`, or the image's real upstream where that differs (`cloudsql.image` ships `registry: gcr.io`) | — |

Stated as one rule:

> **An image value that states no registry of its own takes one from `global.imageRegistryHost`. An image value that does state one keeps it.**

Because only the registry comes from the global, the repository and the pinned tag or digest stay with the chart — so chart upgrades keep moving them. That is the difference between setting `registry` and pasting a whole reference: a pasted reference pins the version too, and the chart can never upgrade it for you again.

#### Mirroring every image

```yaml
global:
  imageRegistryHost: harbor.example.com
```

| Chart default | Renders as |
| --- | --- |
| `anchore/enterprise@sha256:5d61...` | `harbor.example.com/anchore/enterprise@sha256:5d61...` |
| `bitnamilegacy/kubectl:1.30` | `harbor.example.com/bitnamilegacy/kubectl:1.30` |
| `library/alpine:3.21` | `harbor.example.com/library/alpine:3.21` |
| `gcr.io/cloudsql-docker/gce-proxy:1.37.8` | unchanged — it states its own registry |

`global.imageRegistryHost` may include a path, which is prepended in place of the registry: `harbor.example.com/anchore` renders `anchore/enterprise` as `harbor.example.com/anchore/anchore/enterprise`.

#### Pointing one image somewhere else

Mirrors are often split by upstream, because a proxy-cache project holds one set of upstream credentials. Anchore's own images are entitlement-gated while the helper images are public, so they usually cannot share a project. Set `registry` on the images that differ:

```yaml
global:
  imageRegistryHost: harbor.example.com/anchore-licensed   # image, ui.image

kubectlImage:
  registry: harbor.example.com/dockerhub
scratchVolume:
  fixerInitContainerImage:
    registry: harbor.example.com/dockerhub
cloudsql:
  image:
    registry: harbor.example.com/gcr
```

No tags or digests are restated, so every version is still the chart's to manage.

#### Selecting a version

`image` and `ui.image` ship a pinned `digest` and an empty `tag`. Setting `tag` deploys that tag instead:

```yaml
image:
  tag: "vX.Y.Z"    # used instead of the digest the chart pins
```

If both `tag` and `digest` are set, the tag is used.

#### Complete reference strings

An image value may also be a single reference string, which is used as written:

```yaml
image: myregistry.example.com/anchore/enterprise:vX.Y.Z
```

A string that includes a registry host is left alone. A string that does not — `anchore/enterprise:vX.Y.Z` — states no registry, so it takes one from `global.imageRegistryHost` like any other value. The leading path segment counts as a registry host when it contains a `.` or a `:`, or when it is `localhost`, which is the same rule the container runtime applies to the same string.

Setting a string pins the tag or digest as well, so prefer setting `registry` unless you mean to take ownership of the version.

Overriding a **nested** image value with a reference string — ``ui.image`, `cloudsql.image`, `scratchVolume.fixerInitContainerImage`` — makes Helm print a warning:

```
coalesce.go:298: warning: cannot overwrite table with non table for ...
```

The string is still used; Helm is noting that it replaced the default's parts wholesale. Top-level values (`image`, `kubectlImage`) do not warn. Writing the dict form instead avoids it:

```yaml
ui:
  image:
    registry: myregistry.example.com
    repository: anchore/enterprise-ui
    tag: "vX.Y.Z"
```

#### Mirroring everything: the complete list

`global.imageRegistryHost` covers every image the chart itself deploys. These are the only other values a fully-mirrored install has to touch — if you set all of them, nothing reaches a public registry:

| Value | When it applies | Why the global doesn't cover it |
| --- | --- | --- |
| `global.imageRegistryHost` | always | — |
| `cloudsql.image.registry` | `cloudsql.enabled: true` | ships `registry: gcr.io`, so it states its own registry and is exempt. **It is also not rendered at all while cloudsql is disabled**, so a mirrored install can look complete and only fail to pull once the proxy is turned on |
| `ui-redis.image.registry` | `ui-redis.chartEnabled: true` | separate subchart with its own values |
| the prometheus subchart's image values | `prometheus.chartEnabled: true` | separate subchart with its own values |
| any `image` in `initContainers` / `extraInitContainers` | if you set them | passed to the pod spec verbatim, never rewritten |

Registry credentials are configured separately, via `imagePullSecretName` and `imageCredentials`. The chart attaches a single pull secret, so mirrors split across projects need credentials that can read all of them.

### Analyzer Image Layer Cache Configuration

To improve performance, the Anchore Enterprise Analyzer can be configured to cache image layers. This can be particularly helpful if many images analyzed are built from the same set of base images.

It is recommended that layer cache data is stored in an external volume to ensure that the cache does not use all of the ephemeral storage allocated for an analyzer host. See [Anchore Enterprise Layer Caching](https://docs.anchore.com/current/docs/configuration/storage/layer_caching/) documentation for details. Refer to the default values file for configuring the analysis scratch volume.

```yaml
anchoreConfig:
  analyzer:
    layer_cache_max_gigabytes: 6
```

### Configuring Object Storage

Anchore Enterprise utilizes an object storage system to persistently store metadata related to images, tags, policies, and subscriptions.

#### Configuring The Object Storage Backend

In addition to a database (Postgres) storage backend, Anchore Enterprise object storage drivers also support S3 storage. This enables scalable external object storage without burdening Postgres.

> **Note:** Using external object storage is recommended for production usage.

- [Database backend](https://docs.anchore.com/current/docs/configuration/storage/object_store/database_driver/): Postgres database backend; this is the default, so using Postgres as the analysis archive storage backend requires no additional configuration
- [Local FS backend](https://docs.anchore.com/current/docs/configuration/storage/object_store/filesystem_driver/): A local filesystem on the core pod (Does not handle sharding or replication; generally recommended only for testing)
- [S3 backend](https://docs.anchore.com/current/docs/configuration/storage/object_store/s3_driver/): Any AWS S3 API compatible system (e.g. MinIO, Scality)

### Configuring Analysis Archive Storage

The Analysis Archive subsystem within Anchore Enterprise is designed to store extensive JSON documents, potentially requiring significant storage capacity based on the number of images analyzed. As a general guideline, allocate approximately 10MB of storage per analyzed image. Consequently, analyzing thousands of images could necessitate gigabytes of storage space. The Analysis Archive subsystem offers configurable options for both data compression and selection of the storage backend.

Configuration of external analysis archive storage is essentially identical to configuration of external object storage. See [Anchore Enterprise Analysis Archive](https://docs.anchore.com/current/docs/configuration/storage/analysis_archive/) documentation for details.

> **Note:** Using external analysis archive storage is recommended for production usage.

### Existing Secrets

For deployments where version-controlled configurations are essential, it's advised to avoid storing credentials directly in values files. Instead, manually create Kubernetes secrets and reference them as existing secrets within your values files. When using existing secrets, the chart will load environment variables into deployments from the secret names specified by the following values:

- `.Values.existingSecretName` [default: anchore-enterprise-env]
- `.Values.ui.existingSecretName` [default: anchore-enterprise-ui-env]

To enable this feature, set the following values to `true` in your values file:

```yaml
useExistingSecrets: true

```

Below are sample Kubernetes secret objects and corresponding guidelines on integrating them into your Anchore Enterprise configuration.

```yaml
---
apiVersion: v1
kind: Secret
metadata:
  name: anchore-enterprise-env
type: Opaque
stringData:
  ANCHORE_ADMIN_PASSWORD: foobar1234
  ANCHORE_DB_NAME: anchore
  ANCHORE_DB_USER: anchore
  ANCHORE_DB_HOST: anchore-postgresql
  ANCHORE_DB_PORT: 5432
  ANCHORE_DB_PASSWORD: anchore-postgres,123
  # (if applicable) ANCHORE_SAML_SECRET: foobar,saml1234


---
apiVersion: v1
kind: Secret
metadata:
  name: anchore-enterprise-ui-env
type: Opaque
stringData:
  # if using TLS to connect to Postgresql you must add the ?ssl=[require|verify-ca|verify-full] parameter to the end of the URI
  ANCHORE_APPDB_URI: postgresql://anchoreengine:anchore-postgres,123@anchore-postgresql:5432/anchore
  ANCHORE_REDIS_URI: redis://:anchore-redis,123@anchore-ui-redis-master:6379

```

### Ingress

[Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/) serves as the gateway to expose HTTP and HTTPS routes from outside the Kubernetes cluster to services within it. Routing is governed by rules specified in the Ingress resource. Kubernetes supports a variety of ingress controllers, such as AWS ALB and GCE controllers.

This Helm chart includes a foundational ingress configuration that is customizable. You can expose various Anchore Enterprise external APIs, including the core API, UI, and Reporting by editing the `ingress` section in your values file.

Ingress is disabled by default in this Helm chart. To enable it, along with the [NGINX ingress controller](https://kubernetes.github.io/ingress-nginx/) for core API and UI routes, set the `ingress.enabled` value to `true`.

```yaml
ingress:
  enabled: true
```

#### ALB Ingress Controller

The [Kubernetes ALB ingress controller](https://docs.aws.amazon.com/eks/latest/userguide/alb-ingress.html) must be installed into the cluster for this configuration to work.

```yaml
ingress:
  enabled: true
  annotations:
    alb.ingress.kubernetes.io/scheme: internet-facing
  ingressClassName: alb

  apiHosts:
    - anchore-api.example.com
  uiHosts:
    - anchore-ui.example.com

api:
  service:
    type: NodePort

ui:
  service:
    type: NodePort
```

#### GCE Ingress Controller

The [Kubernetes GCE ingress controller](https://cloud.google.com/kubernetes-engine/docs/concepts/ingress) must be installed into the cluster for this configuration to work.

```yaml
ingress:
  enabled: true
  ingressClassName: gce
  apiPaths:
    - /v1/*
    - /v2/*
    - /version/*
  uiPath: /*

  apiHosts:
    - anchore-api.example.com
  uiHosts:
    - anchore-ui.example.com

api:
  service:
    type: NodePort

ui:
  service:
    type: NodePort
```

### Prometheus Metrics

Anchore Enterprise offers native support for exporting Prometheus metrics from each of its containers. When this feature is enabled, each service exposes metrics via its existing service port. If you're adding Prometheus manually to your deployment, you'll need to configure it to recognize each pod and its corresponding ports.

```yaml
anchoreConfig:
  metrics:
    enabled: true
    auth_disabled: true
```

For those using the [Prometheus operator](https://github.com/prometheus-operator/prometheus-operator/blob/main/Documentation/developer/getting-started.md), a ServiceMonitor can be deployed within the same namespace as your Anchore Enterprise release. Once deployed, the Prometheus operator will automatically begin scraping the pre-configured endpoints for metrics.

#### Prometheus Metrics Internal Scraping (Optional) - *Beta Feature*

**Note:** This feature is currently in **BETA**. More features, functionality, and support for this is planned.

Enabling this feature is optional. It provides a built-in Prometheus instance configured for monitoring Anchore Enterprise. It is setup to be internal only, scrape targets internally, and the intention is to provide service information and metrics for debugging and troubleshooting purposes. There is no ingress created for this Prometheus instance by default. There are also no dashboards or other human-friendly configurations set inside Prometheus since this iteration is intended to support automated tooling only, not direct human use.

**If you are looking to add Prometheus monitoring to your deployment for Operational purposes, it is recommended to use an external Prometheus instance and configure it to scrape the Anchore Enterprise services as shown above in the "Prometheus Metrics" section above.*

This chart uses the community Prometheus chart and sets up a ConfigMap containing a working `prometheus.yml` with a scalable scrape configuration for Anchore Enterprise and common Kubernetes targets automatically.

- Toggle with `prometheus.chartEnabled` (default: `false`).
- You **MUST** enable the Anchore metrics endpoint as shown above for the Enterprise services to expose metrics.

**Example usage:**

Minimal example to enable metrics and the internal Prometheus:

```yaml
anchoreConfig:
  metrics:
    enabled: true
    # Note: The current beta Prometheus implementation requires metrics to be unauthenticated.
    auth_disabled: true

prometheus:
  chartEnabled: true
```

**Obtaining more detail by enabling the Node Exporter**

Additionally, adding the optional Node Exporter with this Prometheus deployment can provide additional node-level metrics for your Anchore Enterprise deployment.

Minimal example to enable metrics, the internal Prometheus, and the Node Exporter:

```yaml
anchoreConfig:
  metrics:
    enabled: true
    # Note: The current beta Prometheus implementation requires metrics to be unauthenticated.
    auth_disabled: true
prometheus:
  chartEnabled: true
  prometheus-node-exporter:
    enabled: true
```

#### Example ServiceMonitor Configuration

The `targetPort` values in this example use the default Anchore Enterprise service ports.

You will require a ServiceAccount for Prometheus (referenced in the Prometheus configuration below).

```yaml
---
apiVersion: monitoring.coreos.com/v1
kind: Prometheus
metadata:
  name: prometheus
  namespace: <your-namespace>
  labels:
    prometheus: prometheus
spec:
  replicas: 1
  serviceAccountName: prometheus
  serviceMonitorSelector:
    matchLabels:
      serviceMonitorName: anchore

---
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: anchore-prom-metrics
  namespace: <your-namespace>
  labels:
    serviceMonitorName: anchore # from Prometheus configuration above
spec:
  namespaceSelector:
    matchNames:
    - <your-namespace>
  selector:
    matchLabels:
      app.kubernetes.io/instance: <your-anchore-helm-release-name>
  endpoints:
  # api
  - targetPort: 8228
    interval: 30s
    path: /metrics
    scheme: http
  # catalog
  - targetPort: 8082
    interval: 30s
    path: /metrics
    scheme: http
  # policy engine
  - targetPort: 8087
    interval: 30s
    path: /metrics
    scheme: http
  # simple queue
  - targetPort: 8083
    interval: 30s
    path: /metrics
    scheme: http
  # reports
  - targetPort: 8558
    interval: 30s
    path: /metrics
    scheme: http
  # notifications
  - targetPort: 8668
    interval: 30s
    path: /metrics
    scheme: http
```

### Scaling Individual Services

Anchore Enterprise services can be scaled by adjusting replica counts:

```yaml
analyzer:
  replicaCount: 5

policyEngine:
  replicaCount: 3
```

> **Note:** Contact [Anchore Support](https://get.anchore.com/contact/) for assistance in scaling and tuning your Anchore Enterprise installation.

### Using TLS Internally

Anchore Enterprise supports TLS for secure communication between its services. For detailed configuration steps, refer to the [Anchore TLS documentation](https://docs.anchore.com/current/docs/configuration/tls_ssl/).

To implement this, create a Kubernetes secret in the same namespace where the Helm chart is installed. This secret should encapsulate all custom certificates, including CA certificates and those used for internal TLS communication.

The Kubernetes secret will be mounted into all Anchore Enterprise containers at the path `/home/anchore/certs`. Anchore Enterprise's entrypoint script will auto-configure all certificates located in this directory, supplementing them with the operating system's default CA bundle.

```yaml
---
apiVersion: v1
kind: Secret
metadata:
  name: anchore-tls-certs
  namespace: ...
type: Opaque
data:
  rds-combined-ca-cert-bundle.pem:
[base64 encoded text]
  internal-cert.pem:
[base64 encoded text]
  internal-cert-key.pem:
[base64 encoded text]
  ldap-combined-ca-cert-bundle.pem:
[base64 encoded text]
```

Values configuration corresponding to above example secret:

```yaml
certStoreSecretName: anchore-tls-certs

anchoreConfig:
  database:
    timeout: 120
    ssl: true
    sslMode: verify-full
    # sslRootCertName is the name of the Postgres root CA certificate stored in certStoreSecretName
    sslRootCertFileName: rds-combined-ca-cert-bundle.pem

  # Enable cert verification for internal service-to-service SSL communication.
  # Set to false to allow self-signed certs.
  internal_ssl_verify: true

  # Enable SSL on the Anchore service ports. Paths are relative to the mount
  # point of certStoreSecretName (/home/anchore/certs). The same block can be
  # set per-service under anchoreConfig.<service>.server to override these.
  server:
    ssl_enable: true
    ssl_cert: /home/anchore/certs/internal-cert.pem
    ssl_key: /home/anchore/certs/internal-cert-key.pem
    # ssl_chain is optional; leave as "" if not used
    ssl_chain: ""

ui:
  # Specify an LDAP CA cert if using LDAP authenication.
  # Note if using an internal ca cert for internal service TLS, combine that into the ldap-combined-ca-cert-bundle.pem
  ldapsRootCaCertName: ldap-combined-ca-cert-bundle.pem
```

## Object Storage Migration

To cleanly migrate data from one archive driver to another, Anchore Enterprise includes some tooling that automates the process in the ‘anchore-enterprise-manager’ tool packaged with the system.
The enterprise helm chart provides a way to run the migration steps listed in the [object store migration docs](https://docs.anchore.com/current/docs/configuration/storage/object_store/migration/#migrating-analysis-archive-data)
automatically by spinning up a job and crafting the configs required and running the necessary migration commands.

The source's config.yaml uses the `anchoreConfig.catalog.object_store` and `anchoreConfig.catalog.analysis_archive` objects as it's configs. This is currently what your system is deployed with.

The dest-config.yaml uses the `osaaMigrationJob.objectStoreMigration.object_store` and `osaaMigrationJob.analysisArchiveMigration.analysis_archive` respectively to know what it will be migrating to.

To enable the job that runs the migration, update the osaaMigrationJob's values as needed, then run a `helm upgrade`. This will create a job using the pre-upgrade hook to ensure all services are spun down before the migration is ran. It uses the same service account as the upgrade job unless specified otherwise. This service account must have permissions to list and scale down deployments and pods. As the upgrade may take a while, you may want to run your helm upgrade using a longer `--timeout` option to allow the upgrade job to run through without failing due to the timeout.

```yaml
# example config
osaaMigrationJob:
  enabled: true # note that we are enabling the migration job
  analysisArchiveMigration:
    run: true # we are specifying to run the analysis_archive migration
    bucket: "analysis_archive"
    mode: to_analysis_archive
    # the deployment will be migrated to use the following configs for catalog.analysis_archive
    analysis_archive:
      enabled: true
      compression:
        enabled: true
        min_size_kbytes: 100
      storage_driver:
        name: s3
        config:
          access_key: my_access_key
          secret_key: my_secret_key
          url: 'http://myminio.mynamespace.svc.cluster.local:9000'
          region: null
          bucket: analysisarchive
  objectStoreMigration:
    run: true
    # note that since this is the same as anchoreConfig.catalog.object_store, the migration
    # command for migrating the object store will still run, but it will not do anything as there
    # is nothing to be done
    object_store:
      verify_content_digests: true
      compression:
        enabled: false
        min_size_kbytes: 100
      storage_driver:
        name: db
        config: {}

# the deployment was previously deployed using the following configs
anchoreConfig:
  default_admin_password: foobar
  catalog:
    analysis_archive:
      enabled: true
      compression:
        enabled: true
        min_size_kbytes: 100
      storage_driver:
        name: db
        config: {}
    object_store:
      verify_content_digests: true
      compression:
        enabled: true
        min_size_kbytes: 100
      storage_driver:
        name: db
        config: {}
```

After the migration is complete, the deployment of Anchore will use the `osaaMigrationJob`'s `analysis_archive` and `object_store` configs depending on if you specified to `run` the migration for the respective config. Since the migration only needs to be ran once, you should update your values.yaml to replace your old `anchoreConfig.catalog.analysis_archive` and `anchoreConfig.catalog.object_store` sections with what you declared in the `osaaMigrationJob` section. You can then set the `osaaMigrationJob.enabled` value to false as to not spin up the job anymore since it is no longer needed.

### Object Storage Migration Rollback

To restore your deployment to using your previous driver configurations:

1. put your original `catalog.analysis_archive` and `catalog.object_store` configs in the `osaaMigrationJob` configs. Your `catalog.analysis_archive` and `catalog.object_store` should currently be what you tried to migrate to (what was in the `osaaMigrationJob` configs) as per the instructions above saying
    - """Since the migration only needs to be ran once, you should update your values.yaml to replace your old `anchoreConfig.catalog.analysis_archive` and `anchoreConfig.catalog.object_store` sections with what you declared in the `osaaMigrationJob` section.""""
2. set to true, `osaaMigrationJob.enable` and (`osaaMigrationJob.objectStoreMigration.run` and/or `osaaMigrationJob.analysisArchiveMigration.run`)
3. set `osaaMigrationJob.analysisArchiveMigration.mode=from_analysis_archive`
4. do a `helm upgrade` (remember to increase your timeout based on how much data is being migrated)
5. Once the migration completes, move your original configs (what is currently in `osaaMigrationJob`) to `anchoreConfig.catalog.analysis_archive` and `anchoreConfig.catalog.object_store`, and update your values file to set `osaaMigrationJob.enabled=false`

## Parameters

### Global Resource Parameters

| Name                       | Description                                                       | Value       |
| -------------------------- | ----------------------------------------------------------------- | ----------- |
| `global.fullnameOverride`  | overrides the fullname set on resources                           | `""`        |
| `global.nameOverride`      | overrides the name set on resources                               | `""`        |
| `global.imageRegistryHost` | registry host used by every image value that does not set its own | `docker.io` |

### Common Resource Parameters

| Name                                               | Description                                                                                                                                                                                                                                                  | Value                                                                     |
| -------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------- |
| `image.registry`                                   | Registry for the Anchore Enterprise image. Empty means take it from global.imageRegistryHost; set it to pull this one image from a different registry                                                                                                        | `""`                                                                      |
| `image.repository`                                 | Repository for the Anchore Enterprise image                                                                                                                                                                                                                  | `anchore/enterprise`                                                      |
| `image.digest`                                     | Digest for the Anchore Enterprise image. Used when image.tag is not set                                                                                                                                                                                      | `sha256:0548b9fa3af0f3f2ee4c732f110049b9e177ddb106da07322290e0b02d78740e` |
| `image.tag`                                        | Tag for the Anchore Enterprise image. Set it to deploy a specific version instead of the digest the chart pins; quote the value so it is read as a string                                                                                                    | `""`                                                                      |
| `imagePullPolicy`                                  | Image pull policy used by all deployments                                                                                                                                                                                                                    | `IfNotPresent`                                                            |
| `imagePullSecretName`                              | Name of Docker credentials secret for access to private repos                                                                                                                                                                                                | `anchore-enterprise-pullcreds`                                            |
| `kubectlImage.registry`                            | Registry for the kubectl image. Empty means take it from global.imageRegistryHost                                                                                                                                                                            | `""`                                                                      |
| `kubectlImage.repository`                          | Repository for the kubectl image                                                                                                                                                                                                                             | `bitnamilegacy/kubectl`                                                   |
| `kubectlImage.tag`                                 | Tag for the kubectl image                                                                                                                                                                                                                                    | `1.30`                                                                    |
| `kubectlImage.shell`                               | Shell used by the scale-down step. Set to `""` for a distroless kubectl image                                                                                                                                                                                | `/bin/bash`                                                               |
| `useExistingPullCredSecret`                        | forgoes pullcred secret creation and uses the secret defined in imagePullSecretName                                                                                                                                                                          | `true`                                                                    |
| `imageCredentials.registry`                        | The registry URL for the image pull secret                                                                                                                                                                                                                   | `""`                                                                      |
| `imageCredentials.username`                        | The username for the image pull secret                                                                                                                                                                                                                       | `""`                                                                      |
| `imageCredentials.password`                        | The password for the image pull secret                                                                                                                                                                                                                       | `""`                                                                      |
| `imageCredentials.email`                           | The email for the image pull secret                                                                                                                                                                                                                          | `""`                                                                      |
| `createServiceAccount`                             | Create a service account for Anchore pods. The service account name will be the fullname of the release.                                                                                                                                                     | `false`                                                                   |
| `serviceAccountName`                               | Name of a service account used to run all Anchore pods. If createServiceAccount is true and this is empty, the chart-generated name is used.                                                                                                                 | `""`                                                                      |
| `injectSecretsViaEnv`                              | Enable secret injection into pod via environment variables instead of via k8s secrets                                                                                                                                                                        | `false`                                                                   |
| `license`                                          | License for Anchore Enterprise                                                                                                                                                                                                                               | `{}`                                                                      |
| `licenseSecretName`                                | Name of the Kubernetes secret containing your license.yaml file                                                                                                                                                                                              | `anchore-enterprise-license`                                              |
| `useExistingLicenseSecret`                         | forgoes license secret creation and uses the secret defined in licenseSecretName                                                                                                                                                                             | `true`                                                                    |
| `certStoreSecretName`                              | Name of secret containing the certificates & keys used for SSL, SAML & CAs                                                                                                                                                                                   | `""`                                                                      |
| `extraEnv`                                         | Common environment variables set on all containers                                                                                                                                                                                                           | `[]`                                                                      |
| `useExistingSecrets`                               | forgoes secret creation and uses the secret defined in existingSecretName                                                                                                                                                                                    | `false`                                                                   |
| `existingSecretName`                               | Name of an existing secret to be used for Anchore core services, excluding Anchore UI                                                                                                                                                                        | `anchore-enterprise-env`                                                  |
| `labels`                                           | Common labels set on all Kubernetes resources                                                                                                                                                                                                                | `{}`                                                                      |
| `annotations`                                      | Common annotations set on all Kubernetes resources                                                                                                                                                                                                           | `{}`                                                                      |
| `nodeSelector`                                     | Common nodeSelector set on all Kubernetes pods                                                                                                                                                                                                               | `{}`                                                                      |
| `tolerations`                                      | Common tolerations set on all Kubernetes pods                                                                                                                                                                                                                | `[]`                                                                      |
| `affinity`                                         | Common affinity set on all Kubernetes pods                                                                                                                                                                                                                   | `{}`                                                                      |
| `topologySpreadConstraints`                        | Common topologySpreadConstraints set on all Kubernetes pods.                                                                                                                                                                                                 | `[]`                                                                      |
| `scratchVolume.mountPath`                          | The mount path of an external volume for scratch space. This top level value will set it for ALL anchore pods. For specific components, you can override this value using the component's scratchVolume object (e.g. .Values.analyzer.scratchVolume.details) | `/analysis_scratch`                                                       |
| `scratchVolume.fixGroupPermissions`                | Enable an initContainer that will fix the fsGroup permissions on all scratch volumes                                                                                                                                                                         | `false`                                                                   |
| `scratchVolume.fixerInitContainerImage.registry`   | Registry for the mode-fixer initContainer image. Empty means take it from global.imageRegistryHost                                                                                                                                                           | `""`                                                                      |
| `scratchVolume.fixerInitContainerImage.repository` | Repository for the mode-fixer initContainer image                                                                                                                                                                                                            | `library/alpine`                                                          |
| `scratchVolume.fixerInitContainerImage.tag`        | Tag for the mode-fixer initContainer image                                                                                                                                                                                                                   | `3.21`                                                                    |
| `scratchVolume.details`                            | Details for the k8s volume to be created (defaults to default emptyDir)                                                                                                                                                                                      | `{}`                                                                      |
| `extraVolumes`                                     | mounts additional volumes to each pod                                                                                                                                                                                                                        | `[]`                                                                      |
| `extraVolumeMounts`                                | mounts additional volumes to each pod                                                                                                                                                                                                                        | `[]`                                                                      |
| `initContainers`                                   | Add custom initContainer containers to all Anchore Enterprise pods                                                                                                                                                                                           | `[]`                                                                      |
| `hostAliases`                                      | Add /etc/hosts entries to all Anchore Enterprise pods                                                                                                                                                                                                        | `[]`                                                                      |
| `securityContext.runAsUser`                        | The securityContext runAsUser for all Anchore pods                                                                                                                                                                                                           | `1000`                                                                    |
| `securityContext.runAsGroup`                       | The securityContext runAsGroup for all Anchore pods                                                                                                                                                                                                          | `1000`                                                                    |
| `securityContext.fsGroup`                          | The securityContext fsGroup for all Anchore pods                                                                                                                                                                                                             | `1000`                                                                    |
| `containerSecurityContext`                         | The securityContext for all containers                                                                                                                                                                                                                       | `{}`                                                                      |
| `probes.liveness.initialDelaySeconds`              | Initial delay seconds for liveness probe                                                                                                                                                                                                                     | `120`                                                                     |
| `probes.liveness.timeoutSeconds`                   | Timeout seconds for liveness probe                                                                                                                                                                                                                           | `10`                                                                      |
| `probes.liveness.periodSeconds`                    | Period seconds for liveness probe                                                                                                                                                                                                                            | `10`                                                                      |
| `probes.liveness.failureThreshold`                 | Failure threshold for liveness probe                                                                                                                                                                                                                         | `6`                                                                       |
| `probes.liveness.successThreshold`                 | Success threshold for liveness probe                                                                                                                                                                                                                         | `1`                                                                       |
| `probes.readiness.timeoutSeconds`                  | Timeout seconds for the readiness probe                                                                                                                                                                                                                      | `10`                                                                      |
| `probes.readiness.periodSeconds`                   | Period seconds for the readiness probe                                                                                                                                                                                                                       | `10`                                                                      |
| `probes.readiness.failureThreshold`                | Failure threshold for the readiness probe                                                                                                                                                                                                                    | `3`                                                                       |
| `probes.readiness.successThreshold`                | Success threshold for the readiness probe                                                                                                                                                                                                                    | `1`                                                                       |
| `listenAddress`                                    | The listen address for all Anchore services if not overridden at the service level                                                                                                                                                                           | `0.0.0.0`                                                                 |
| `setServiceAppProtocol`                            | Enable setting appProtocol on service ports. Useful for Istio and other service meshes.                                                                                                                                                                      | `false`                                                                   |
| `doSourceAtEntry.enabled`                          | Does a `source` of the file path defined before starting Anchore services                                                                                                                                                                                    | `false`                                                                   |
| `doSourceAtEntry.filePaths`                        | List of file paths to `source` before starting Anchore services                                                                                                                                                                                              | `[]`                                                                      |
| `configOverride`                                   | Allows for overriding the default Anchore configuration file                                                                                                                                                                                                 | `""`                                                                      |
| `scripts`                                          | Collection of helper scripts usable in all anchore enterprise pods                                                                                                                                                                                           | `{}`                                                                      |
| `domainSuffix`                                     | domain suffix for appending to the ANCHORE_ENDPOINT_HOSTNAME. If blank, domainSuffix will be "namespace.svc.cluster.local".                                                                                                                                  | `""`                                                                      |
| `dnsConfig.ndots`                                  | ndots value for the DNS config                                                                                                                                                                                                                               | `2`                                                                       |

### Anchore Configuration Parameters

| Name                                                                                                       | Description                                                                                                                                                                                                                        | Value                       |
| ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------- |
| `anchoreConfig.service_dir`                                                                                | Path to directory where default Anchore config files are placed at startup                                                                                                                                                         | `/anchore_service`          |
| `anchoreConfig.log_level`                                                                                  | The log level for Anchore services: NOTE: This is deprecated, use logging.log_level                                                                                                                                                | `<ALLOW_API_CONFIGURATION>` |
| `anchoreConfig.internal_ssl_verify`                                                                        | Enable cert verification for internal service-to-service SSL communication                                                                                                                                                         | `false`                     |
| `anchoreConfig.global_client_read_timeout`                                                                 | Global client read timeout                                                                                                                                                                                                         | `0`                         |
| `anchoreConfig.global_client_connect_timeout`                                                              | Global client connect timeout                                                                                                                                                                                                      | `0`                         |
| `anchoreConfig.logging.colored_logging`                                                                    | Enable colored output in the logs                                                                                                                                                                                                  | `false`                     |
| `anchoreConfig.logging.exception_backtrace_logging`                                                        | Enable stack traces in the logs                                                                                                                                                                                                    | `false`                     |
| `anchoreConfig.logging.exception_diagnose_logging`                                                         | Enable detailed exception information in the logs                                                                                                                                                                                  | `false`                     |
| `anchoreConfig.logging.file_rotation_rule`                                                                 | Maximum size of a log file before it is rotated                                                                                                                                                                                    | `10 MB`                     |
| `anchoreConfig.logging.file_retention_rule`                                                                | Number of log files to retain before deleting the oldest                                                                                                                                                                           | `10`                        |
| `anchoreConfig.logging.log_level`                                                                          | Log level for the service code                                                                                                                                                                                                     | `<ALLOW_API_CONFIGURATION>` |
| `anchoreConfig.logging.server_access_logging`                                                              | Set whether to print server access to logging                                                                                                                                                                                      | `true`                      |
| `anchoreConfig.logging.server_response_debug_logging`                                                      | Log the elapsed time to process the request and the response size (debug log level)                                                                                                                                                | `false`                     |
| `anchoreConfig.logging.server_log_level`                                                                   | Log level specifically for the server (uvicorn)                                                                                                                                                                                    | `info`                      |
| `anchoreConfig.logging.structured_logging`                                                                 | Enable structured logging output (JSON)                                                                                                                                                                                            | `false`                     |
| `anchoreConfig.server.max_connection_backlog`                                                              | Max connections permitted in the backlog before dropping                                                                                                                                                                           | `2048`                      |
| `anchoreConfig.server.max_wsgi_middleware_worker_queue_size`                                               | Max number of requests to queue for processing by ASGI2WSGI middleware                                                                                                                                                             | `100`                       |
| `anchoreConfig.server.max_wsgi_middleware_worker_count`                                                    | Max number of workers to have in the ASGI2WSGI middleware worker pool                                                                                                                                                              | `50`                        |
| `anchoreConfig.server.timeout_graceful_shutdown`                                                           | Seconds to permit for graceful shutdown or false to disable                                                                                                                                                                        | `false`                     |
| `anchoreConfig.server.timeout_keep_alive`                                                                  | Seconds to keep a connection alive before closing                                                                                                                                                                                  | `5`                         |
| `anchoreConfig.server.process_worker_count`                                                                | Number of worker processes for the server                                                                                                                                                                                          | `1`                         |
| `anchoreConfig.server.ssl_cert`                                                                            | Path to the SSL certificate file, or an empty string to disable                                                                                                                                                                    | `""`                        |
| `anchoreConfig.server.ssl_chain`                                                                           | Path to the SSL certificate chain file, or an empty string to disable                                                                                                                                                              | `""`                        |
| `anchoreConfig.server.ssl_enable`                                                                          | Enable SSL for the server                                                                                                                                                                                                          | `false`                     |
| `anchoreConfig.server.ssl_key`                                                                             | Path to the SSL key file, or an empty string to disable                                                                                                                                                                            | `""`                        |
| `anchoreConfig.audit.enabled`                                                                              | Enable audit logging                                                                                                                                                                                                               | `true`                      |
| `anchoreConfig.audit.additionalResourceURIs`                                                               | Additional resource URIs to audit                                                                                                                                                                                                  | `[]`                        |
| `anchoreConfig.allow_awsecr_iam_auto`                                                                      | Enable AWS IAM instance role for ECR auth                                                                                                                                                                                          | `true`                      |
| `anchoreConfig.api_driven_configuration_enabled`                                                           | Enable API-driven configuration                                                                                                                                                                                                    | `true`                      |
| `anchoreConfig.image_analyze_timeout_seconds`                                                              | Timeout in seconds for image analysis                                                                                                                                                                                              | `36000`                     |
| `anchoreConfig.max_compressed_image_size_mb`                                                               | Maximum compressed image size in MB (-1 for unlimited)                                                                                                                                                                             | `-1`                        |
| `anchoreConfig.max_import_content_size_mb`                                                                 | Maximum import content size in MB                                                                                                                                                                                                  | `100`                       |
| `anchoreConfig.max_source_import_size_mb`                                                                  | Maximum source import size in MB                                                                                                                                                                                                   | `100`                       |
| `anchoreConfig.keys.secret`                                                                                | The shared secret used for signing & encryption, auto-generated by Helm if not set.                                                                                                                                                | `""`                        |
| `anchoreConfig.keys.privateKeyFileName`                                                                    | The file name of the private key used for signing & encryption, found in the k8s secret specified in .Values.certStoreSecretName                                                                                                   | `""`                        |
| `anchoreConfig.keys.publicKeyFileName`                                                                     | The file name of the public key used for signing & encryption, found in the k8s secret specified in .Values.certStoreSecretName                                                                                                    | `""`                        |
| `anchoreConfig.user_authentication.oauth.default_token_expiration_seconds`                                 | The expiration, in seconds, for OAuth tokens                                                                                                                                                                                       | `3600`                      |
| `anchoreConfig.user_authentication.oauth.refresh_token_expiration_seconds`                                 | The expiration, in seconds, for OAuth refresh tokens                                                                                                                                                                               | `86400`                     |
| `anchoreConfig.user_authentication.allow_api_keys_for_saml_users`                                          | Enable API key generation and authentication for SAML users                                                                                                                                                                        | `false`                     |
| `anchoreConfig.user_authentication.max_api_key_age_days`                                                   | The maximum age, in days, for API keys                                                                                                                                                                                             | `365`                       |
| `anchoreConfig.user_authentication.max_api_keys_per_user`                                                  | The maximum number of API keys per user                                                                                                                                                                                            | `100`                       |
| `anchoreConfig.user_authentication.remove_deleted_user_api_keys_older_than_days`                           | The number of days elapsed after a user API key is deleted before it is garbage collected (-1 to disable)                                                                                                                          | `365`                       |
| `anchoreConfig.user_authentication.sso_require_existing_users`                                             | set to true in order to disable the SSO JIT provisioning during authentication                                                                                                                                                     | `false`                     |
| `anchoreConfig.user_authentication.disallow_native_users`                                                  | Disallow native users to authenticate by any method. Only SSO/'saml' users will be able to access the system.                                                                                                                      | `false`                     |
| `anchoreConfig.user_authentication.log_saml_assertions`                                                    | Enable logging of received SAML assertions at INFO level for SSO debugging in API container.                                                                                                                                       | `false`                     |
| `anchoreConfig.metrics.enabled`                                                                            | Enable Prometheus metrics for all Anchore services                                                                                                                                                                                 | `false`                     |
| `anchoreConfig.metrics.auth_disabled`                                                                      | Disable auth on Prometheus metrics for all Anchore services                                                                                                                                                                        | `false`                     |
| `anchoreConfig.default_admin_password`                                                                     | The password for the Anchore Enterprise admin user                                                                                                                                                                                 | `""`                        |
| `anchoreConfig.default_admin_email`                                                                        | The email address used for the Anchore Enterprise admin user                                                                                                                                                                       | `admin@myanchore`           |
| `anchoreConfig.database.timeout`                                                                           |                                                                                                                                                                                                                                    | `120`                       |
| `anchoreConfig.database.ssl`                                                                               | Enable SSL/TLS for the database connection                                                                                                                                                                                         | `false`                     |
| `anchoreConfig.database.sslMode`                                                                           | The SSL mode to use for database connection                                                                                                                                                                                        | `verify-full`               |
| `anchoreConfig.database.sslRootCertFileName`                                                               | File name of the database root CA certificate stored in the k8s secret specified with .Values.certStoreSecretName                                                                                                                  | `""`                        |
| `anchoreConfig.database.db_pool_size`                                                                      | The database max connection pool size                                                                                                                                                                                              | `30`                        |
| `anchoreConfig.database.db_pool_max_overflow`                                                              | The maximum overflow size of the database connection pool                                                                                                                                                                          | `100`                       |
| `anchoreConfig.database.engineArgs`                                                                        | Set custom database engine arguments for SQLAlchemy (legacy/psycopg2)                                                                                                                                                              | `{}`                        |
| `anchoreConfig.database.dbConnectArgs`                                                                     | Set custom database connection args (legacy/psycopg2); If specified, this overrides other database connection settings                                                                                                             | `{}`                        |
| `anchoreConfig.database.ngEngineArgs`                                                                      | Set custom database engine arguments (ng/psycopg3); If specified, this overrides pool_size and max_overflow for ng services                                                                                                        | `{}`                        |
| `anchoreConfig.database.ngDbConnectArgs`                                                                   | Set custom database connection args (ng/psycopg3); If specified, this overrides other database connection settings for ng services                                                                                                 | `{}`                        |
| `anchoreConfig.database.encryption.existingSecret`                                                         | Name of an existing Kubernetes secret containing the encryption keys. Ignored when useExistingSecrets=true (keys are then expected in the top-level existing secret).                                                              | `""`                        |
| `anchoreConfig.database.encryption.currentKeySecretKey`                                                    | Key within the existing secret that holds the current encryption key.                                                                                                                                                              | `currentKey`                |
| `anchoreConfig.database.encryption.previousKeySecretKey`                                                   | Key within the existing secret that holds the previous encryption key.                                                                                                                                                             | `previousKey`               |
| `anchoreConfig.policyBundles`                                                                              | Include custom Anchore policy bundles                                                                                                                                                                                              | `{}`                        |
| `anchoreConfig.vex_annotation_author`                                                                      | The default author to use for generated VEX documents"                                                                                                                                                                             | `<ALLOW_API_CONFIGURATION>` |
| `anchoreConfig.object_store.direct_access`                                                                 | Directly access object store from each service instead of routing via Catalog                                                                                                                                                      | `false`                     |
| `anchoreConfig.extendedConfig`                                                                             | appends additional configs to the root config for enterprise. This should only be used with guidance from Anchore CS.                                                                                                              | `{}`                        |
| `anchoreConfig.domains.catalog`                                                                            | Catalog domain configuration                                                                                                                                                                                                       | `{}`                        |
| `anchoreConfig.domains.gc.job_framework_audit_retention_days`                                              | Retention window (days) for finished job-framework audit records                                                                                                                                                                   | `14`                        |
| `anchoreConfig.domains.jobs.pool_size`                                                                     | Number of concurrent job workers                                                                                                                                                                                                   | `8`                         |
| `anchoreConfig.domains.artifact_lifecycle.evaluation_cycle_seconds`                                        | Seconds between artifact lifecycle policy evaluation cycles (replaces legacy catalog.cycle_timers.artifact_lifecycle_policy_tasks)                                                                                                 | `43200`                     |
| `anchoreConfig.apiext.extendedConfig`                                                                      | appends additional configs to the apiext service's Anchore configs                                                                                                                                                                 | `{}`                        |
| `anchoreConfig.apiext.server`                                                                              | Server configuration for the service                                                                                                                                                                                               | `{}`                        |
| `anchoreConfig.apiext.external_hostname`                                                                   | External hostname for the service                                                                                                                                                                                                  | `nil`                       |
| `anchoreConfig.apiext.external_port`                                                                       | External port for the service                                                                                                                                                                                                      | `nil`                       |
| `anchoreConfig.apiext.cycle_timers`                                                                        | Cycle timers for the apiext service                                                                                                                                                                                                | `{}`                        |
| `anchoreConfig.apiext.image_content.remove_license_content_from_sbom_return`                               | Remove license content from SBOM downloads                                                                                                                                                                                         | `<ALLOW_API_CONFIGURATION>` |
| `anchoreConfig.analyzer.extendedConfig`                                                                    | appends additional configs to the analyzer service's Anchore configs                                                                                                                                                               | `{}`                        |
| `anchoreConfig.analyzer.server`                                                                            | Server configuration for the service                                                                                                                                                                                               | `{}`                        |
| `anchoreConfig.analyzer.external_hostname`                                                                 | External hostname for the service                                                                                                                                                                                                  | `nil`                       |
| `anchoreConfig.analyzer.external_port`                                                                     | External port for the service                                                                                                                                                                                                      | `nil`                       |
| `anchoreConfig.analyzer.logging.log_level`                                                                 | Log level for the analyzer service                                                                                                                                                                                                 | `<ALLOW_API_CONFIGURATION>` |
| `anchoreConfig.analyzer.cycle_timers.image_analyzer`                                                       | The interval between checks of the work queue for new analysis jobs                                                                                                                                                                | `1`                         |
| `anchoreConfig.analyzer.cycle_timers.sync_clamav_db`                                                       | The time in seconds between ClamAV database syncs                                                                                                                                                                                  | `60`                        |
| `anchoreConfig.analyzer.cycle_timers.analysis_data_disk_gc`                                                | Interval in seconds between analysis data disk garbage collection runs                                                                                                                                                             | `3600`                      |
| `anchoreConfig.analyzer.cycle_timers.handle_metrics`                                                       | Interval in seconds between metrics collection cycles                                                                                                                                                                              | `15`                        |
| `anchoreConfig.analyzer.cycle_timers.service_heartbeat`                                                    | Interval in seconds between service heartbeat checks                                                                                                                                                                               | `60`                        |
| `anchoreConfig.analyzer.cycle_timers.system_config_environment_watcher`                                    | Interval in seconds between environment config watch cycles                                                                                                                                                                        | `20`                        |
| `anchoreConfig.analyzer.cycle_timers.system_config_refresh_watcher`                                        | Interval in seconds between config refresh watch cycles                                                                                                                                                                            | `20`                        |
| `anchoreConfig.analyzer.layer_cache_max_gigabytes`                                                         | Specify a cache size > 0GB to enable image layer caching                                                                                                                                                                           | `0`                         |
| `anchoreConfig.analyzer.enable_hints`                                                                      | Enable a user-supplied 'hints' file to override and/or augment the software artifacts found during analysis                                                                                                                        | `false`                     |
| `anchoreConfig.analyzer.configFile`                                                                        | Custom Anchore Analyzer configuration file contents in YAML                                                                                                                                                                        | `{}`                        |
| `anchoreConfig.catalog.extendedConfig`                                                                     | appends additional configs to the catalog service's Anchore configs                                                                                                                                                                | `{}`                        |
| `anchoreConfig.catalog.server`                                                                             | Server configuration for the service                                                                                                                                                                                               | `{}`                        |
| `anchoreConfig.catalog.external_hostname`                                                                  | External hostname for the service                                                                                                                                                                                                  | `nil`                       |
| `anchoreConfig.catalog.external_port`                                                                      | External port for the service                                                                                                                                                                                                      | `nil`                       |
| `anchoreConfig.catalog.account_prometheus_metrics`                                                         | Enable per-account image status prometheus metrics.                                                                                                                                                                                | `<ALLOW_API_CONFIGURATION>` |
| `anchoreConfig.catalog.analysis_queue_priority`                                                            | Allow prioritization of new analysis jobs based on the ingress method.                                                                                                                                                             | `<ALLOW_API_CONFIGURATION>` |
| `anchoreConfig.catalog.sbom_memory_budget_mb`                                                              | Soft cap (MiB) on concurrent SBOM memory in the catalog. 0 disables; a positive value sets MiB (around 85% of container memory, at least 1 GiB headroom); -1 auto-sizes from the container memory limit at startup                 | `<ALLOW_API_CONFIGURATION>` |
| `anchoreConfig.catalog.cycle_timers`                                                                       | Cycle timers for the catalog service                                                                                                                                                                                               | `{}`                        |
| `anchoreConfig.catalog.event_log`                                                                          | Event log for webhooks, YAML configuration                                                                                                                                                                                         | `{}`                        |
| `anchoreConfig.catalog.document_views`                                                                     | Document views generation configuration                                                                                                                                                                                            | `{}`                        |
| `anchoreConfig.catalog.system_logs`                                                                        | System logs configuration                                                                                                                                                                                                          | `{}`                        |
| `anchoreConfig.catalog.analysis_archive`                                                                   | Custom analysis archive YAML configuration                                                                                                                                                                                         | `{}`                        |
| `anchoreConfig.catalog.object_store`                                                                       | Custom object storage YAML configuration                                                                                                                                                                                           | `{}`                        |
| `anchoreConfig.catalog.runtime_inventory.inventory_ttl_days`                                               | TTL for runtime inventory.                                                                                                                                                                                                         | `120`                       |
| `anchoreConfig.catalog.runtime_inventory.inventory_ingest_overwrite`                                       | force runtime inventory to be overwritten upon every update for that reported context.                                                                                                                                             | `false`                     |
| `anchoreConfig.catalog.integrations.integration_health_report_ttl_days`                                    | TTL for integration health reports.                                                                                                                                                                                                | `2`                         |
| `anchoreConfig.catalog.image_gc.max_worker_threads`                                                        | Number of worker threads for image garbage collection                                                                                                                                                                              | `4`                         |
| `anchoreConfig.catalog.import_operation_expiration_days`                                                   | Number of days before incomplete import operations expire                                                                                                                                                                          | `7`                         |
| `anchoreConfig.component_catalog.global_client_connect_timeout`                                            | Global timeout for client connections                                                                                                                                                                                              | `0`                         |
| `anchoreConfig.component_catalog.global_client_read_timeout`                                               | Global timeout for client reads                                                                                                                                                                                                    | `0`                         |
| `anchoreConfig.component_catalog.server`                                                                   | Server configuration for the component catalog. Falls back to anchoreConfig.server if empty.                                                                                                                                       | `{}`                        |
| `anchoreConfig.component_catalog.logging`                                                                  | Logging configuration for the component catalog. Falls back to anchoreConfig.logging if empty.                                                                                                                                     | `{}`                        |
| `anchoreConfig.policy_engine.extendedConfig`                                                               | appends additional configs to the policy_engine service's Anchore configs                                                                                                                                                          | `{}`                        |
| `anchoreConfig.policy_engine.policy_evaluation_cache_ttl`                                                  | TTL in seconds for policy evaluation cache                                                                                                                                                                                         | `3600`                      |
| `anchoreConfig.policy_engine.sbom_memory_budget_mb`                                                        | Soft cap (MiB) on concurrent SBOM load+scan memory in the policy engine. 0 disables; a positive value sets MiB (around 85% of container memory, at least 1 GiB headroom); -1 auto-sizes from the container memory limit at startup | `0`                         |
| `anchoreConfig.policy_engine.vulnerabilities.scan_wait_timeout_seconds`                                    | Max seconds a request waits for an in-flight vulnerability scan of the same image before scanning on its own; 0 disables waiting so concurrent requests always scan concurrently                                                   | `1800`                      |
| `anchoreConfig.policy_engine.vulnerabilities.matching.exclude.providers`                                   | List of providers to exclude from matching                                                                                                                                                                                         | `nil`                       |
| `anchoreConfig.policy_engine.vulnerabilities.matching.exclude.package_types`                               | List of package types to exclude from matching                                                                                                                                                                                     | `nil`                       |
| `anchoreConfig.policy_engine.vulnerabilities.extended_support.rhel.enabled`                                | Account for RHEL Extended Update Support (EUS) releases when matching vulnerabilities                                                                                                                                              | `<ALLOW_API_CONFIGURATION>` |
| `anchoreConfig.policy_engine.vulnerabilities.extended_support.rhel.versions`                               | RHEL versions for which to apply Extended Update Support (EUS) releases when matching                                                                                                                                              | `<ALLOW_API_CONFIGURATION>` |
| `anchoreConfig.policy_engine.vulnerabilities.extended_support.ubuntu.enabled`                              | Account for Ubuntu Expanded Security Maintenance (ESM) releases when matching vulnerabilities                                                                                                                                      | `<ALLOW_API_CONFIGURATION>` |
| `anchoreConfig.policy_engine.vulnerabilities.extended_support.ubuntu.versions`                             | Ubuntu versions for which to apply Expanded Security Maintenance (ESM) releases when matching vulnerabilities                                                                                                                      | `<ALLOW_API_CONFIGURATION>` |
| `anchoreConfig.policy_engine.vulnerabilities.matching.default.search.by_cpe.enabled`                       | Enable default search by CPE for vulnerability matching                                                                                                                                                                            | `<ALLOW_API_CONFIGURATION>` |
| `anchoreConfig.policy_engine.vulnerabilities.matching.ecosystem_specific.dotnet.search.by_cpe.enabled`     | Enable CPE-based vulnerability matching for dotnet packages                                                                                                                                                                        | `<ALLOW_API_CONFIGURATION>` |
| `anchoreConfig.policy_engine.vulnerabilities.matching.ecosystem_specific.golang.search.by_cpe.enabled`     | Enable CPE-based vulnerability matching for golang packages                                                                                                                                                                        | `<ALLOW_API_CONFIGURATION>` |
| `anchoreConfig.policy_engine.vulnerabilities.matching.ecosystem_specific.java.search.by_cpe.enabled`       | Enable CPE-based vulnerability matching for java packages                                                                                                                                                                          | `<ALLOW_API_CONFIGURATION>` |
| `anchoreConfig.policy_engine.vulnerabilities.matching.ecosystem_specific.javascript.search.by_cpe.enabled` | Enable CPE-based vulnerability matching for javascript packages                                                                                                                                                                    | `<ALLOW_API_CONFIGURATION>` |
| `anchoreConfig.policy_engine.vulnerabilities.matching.ecosystem_specific.jvm.search.by_cpe.enabled`        | Enable CPE-based vulnerability matching for JVM packages                                                                                                                                                                           | `<ALLOW_API_CONFIGURATION>` |
| `anchoreConfig.policy_engine.vulnerabilities.matching.ecosystem_specific.python.search.by_cpe.enabled`     | Enable CPE-based vulnerability matching for python packages                                                                                                                                                                        | `<ALLOW_API_CONFIGURATION>` |
| `anchoreConfig.policy_engine.vulnerabilities.matching.ecosystem_specific.ruby.search.by_cpe.enabled`       | Enable CPE-based vulnerability matching for ruby packages                                                                                                                                                                          | `<ALLOW_API_CONFIGURATION>` |
| `anchoreConfig.policy_engine.vulnerabilities.matching.ecosystem_specific.rust.search.by_cpe.enabled`       | Enable CPE-based vulnerability matching for rust packages                                                                                                                                                                          | `<ALLOW_API_CONFIGURATION>` |
| `anchoreConfig.policy_engine.vulnerabilities.matching.ecosystem_specific.dotnet.search.by_cpe.enabled`     | Enable CPE-based vulnerability matching for dotnet packages                                                                                                                                                                        | `<ALLOW_API_CONFIGURATION>` |
| `anchoreConfig.policy_engine.vulnerabilities.matching.ecosystem_specific.dpkg.search.by_cpe.enabled`       | Enable CPE-based vulnerability matching for dpkg packages                                                                                                                                                                          | `<ALLOW_API_CONFIGURATION>` |
| `anchoreConfig.policy_engine.vulnerabilities.matching.ecosystem_specific.golang.search.by_cpe.enabled`     | Enable CPE-based vulnerability matching for golang packages                                                                                                                                                                        | `<ALLOW_API_CONFIGURATION>` |
| `anchoreConfig.policy_engine.vulnerabilities.matching.ecosystem_specific.hex.search.by_cpe.enabled`        | Enable CPE-based vulnerability matching for hex packages                                                                                                                                                                           | `<ALLOW_API_CONFIGURATION>` |
| `anchoreConfig.policy_engine.vulnerabilities.matching.ecosystem_specific.java.search.by_cpe.enabled`       | Enable CPE-based vulnerability matching for java packages                                                                                                                                                                          | `<ALLOW_API_CONFIGURATION>` |
| `anchoreConfig.policy_engine.vulnerabilities.matching.ecosystem_specific.javascript.search.by_cpe.enabled` | Enable CPE-based vulnerability matching for javascript packages                                                                                                                                                                    | `<ALLOW_API_CONFIGURATION>` |
| `anchoreConfig.policy_engine.vulnerabilities.matching.ecosystem_specific.jvm.search.by_cpe.enabled`        | Enable CPE-based vulnerability matching for JVM packages                                                                                                                                                                           | `<ALLOW_API_CONFIGURATION>` |
| `anchoreConfig.policy_engine.vulnerabilities.matching.ecosystem_specific.python.search.by_cpe.enabled`     | Enable CPE-based vulnerability matching for python packages                                                                                                                                                                        | `<ALLOW_API_CONFIGURATION>` |
| `anchoreConfig.policy_engine.vulnerabilities.matching.ecosystem_specific.rpm.search.by_cpe.enabled`        | Enable CPE-based vulnerability matching for rpm packages                                                                                                                                                                           | `<ALLOW_API_CONFIGURATION>` |
| `anchoreConfig.policy_engine.vulnerabilities.matching.ecosystem_specific.ruby.search.by_cpe.enabled`       | Enable CPE-based vulnerability matching for ruby packages                                                                                                                                                                          | `<ALLOW_API_CONFIGURATION>` |
| `anchoreConfig.policy_engine.vulnerabilities.matching.ecosystem_specific.rust.search.by_cpe.enabled`       | Enable CPE-based vulnerability matching for rust packages                                                                                                                                                                          | `<ALLOW_API_CONFIGURATION>` |
| `anchoreConfig.policy_engine.vulnerabilities.matching.ecosystem_specific.stock.search.by_cpe.enabled`      | Enable CPE-based vulnerability matching for stock (binary-only) packages                                                                                                                                                           | `<ALLOW_API_CONFIGURATION>` |
| `anchoreConfig.policy_engine.vulnerabilities.nvd_fallback_to_secondary_cvss`                               | Configuration to return the highest secondary CVSS score from NVD, when the primary score is unavailable                                                                                                                           | `<ALLOW_API_CONFIGURATION>` |
| `anchoreConfig.policy_engine.enable_package_db_load`                                                       | Enable loading package data into the policy engine database                                                                                                                                                                        | `false`                     |
| `anchoreConfig.policy_engine.enable_user_base_image`                                                       | Enables usage of Well Known Annotation to identify base image for use in ancestry calculations                                                                                                                                     | `true`                      |
| `anchoreConfig.policy_engine.server`                                                                       | Server configuration for the service                                                                                                                                                                                               | `{}`                        |
| `anchoreConfig.policy_engine.external_hostname`                                                            | External hostname for the service                                                                                                                                                                                                  | `nil`                       |
| `anchoreConfig.policy_engine.external_port`                                                                | External port for the service                                                                                                                                                                                                      | `nil`                       |
| `anchoreConfig.policy_engine.cycle_timers`                                                                 | Cycle timers for the policy engine service                                                                                                                                                                                         | `{}`                        |
| `anchoreConfig.notifications.extendedConfig`                                                               | appends additional configs to the notifications service's Anchore configs                                                                                                                                                          | `{}`                        |
| `anchoreConfig.notifications.server`                                                                       | Server configuration for the service                                                                                                                                                                                               | `{}`                        |
| `anchoreConfig.notifications.external_hostname`                                                            | External hostname for the service                                                                                                                                                                                                  | `nil`                       |
| `anchoreConfig.notifications.external_port`                                                                | External port for the service                                                                                                                                                                                                      | `nil`                       |
| `anchoreConfig.notifications.cycle_timers`                                                                 | Cycle timers for the notifications service                                                                                                                                                                                         | `{}`                        |
| `anchoreConfig.notifications.ui_url`                                                                       | Set the UI URL that is included in the notification, defaults to the Enterprise UI service name                                                                                                                                    | `""`                        |
| `anchoreConfig.reports.extendedConfig`                                                                     | appends additional configs to the reports service's Anchore configs                                                                                                                                                                | `{}`                        |
| `anchoreConfig.reports.server`                                                                             | Server configuration for the service                                                                                                                                                                                               | `{}`                        |
| `anchoreConfig.reports.external_hostname`                                                                  | External hostname for the service                                                                                                                                                                                                  | `nil`                       |
| `anchoreConfig.reports.external_port`                                                                      | External port for the service                                                                                                                                                                                                      | `nil`                       |
| `anchoreConfig.reports.enable_graphiql`                                                                    | Enable GraphiQL, a GUI for editing and testing GraphQL queries and mutations                                                                                                                                                       | `true`                      |
| `anchoreConfig.reports.async_execution_timeout`                                                            | Configure how long a scheduled query must be running for before it is considered timed out                                                                                                                                         | `48h`                       |
| `anchoreConfig.reports.max_async_execution_threads`                                                        | Maximum number of threads for async report execution                                                                                                                                                                               | `1`                         |
| `anchoreConfig.reports.cycle_timers`                                                                       | Cycle timers for the reports service                                                                                                                                                                                               | `{}`                        |
| `anchoreConfig.reports.use_volume`                                                                         | Configure the reports service to buffer report generation to disk instead of in memory                                                                                                                                             | `false`                     |
| `anchoreConfig.reports_worker.extendedConfig`                                                              | appends additional configs to the reports_worker service's Anchore configs                                                                                                                                                         | `{}`                        |
| `anchoreConfig.reports_worker.server`                                                                      | Server configuration for the service                                                                                                                                                                                               | `{}`                        |
| `anchoreConfig.reports_worker.external_hostname`                                                           | External hostname for the service                                                                                                                                                                                                  | `nil`                       |
| `anchoreConfig.reports_worker.external_port`                                                               | External port for the service                                                                                                                                                                                                      | `nil`                       |
| `anchoreConfig.reports_worker.ingress_images_max_workers`                                                  | The maximum number of concurrent threads to ingress images                                                                                                                                                                         | `10`                        |
| `anchoreConfig.reports_worker.enable_data_ingress`                                                         | Enable periodically syncing data into the Anchore Reports Service                                                                                                                                                                  | `true`                      |
| `anchoreConfig.reports_worker.enable_data_egress`                                                          | Periodically remove reporting data that has been removed in other parts of system                                                                                                                                                  | `<ALLOW_API_CONFIGURATION>` |
| `anchoreConfig.reports_worker.data_egress_window`                                                          | defines a number of days to keep reporting data following its deletion in the rest of system.                                                                                                                                      | `<ALLOW_API_CONFIGURATION>` |
| `anchoreConfig.reports_worker.data_refresh_max_workers`                                                    | The maximum number of concurrent threads to refresh existing results (etl vulnerabilities and evaluations) in reports service.                                                                                                     | `10`                        |
| `anchoreConfig.reports_worker.data_load_max_workers`                                                       | The maximum number of concurrent threads to load new results (etl vulnerabilities and evaluations) to reports service.                                                                                                             | `10`                        |
| `anchoreConfig.reports_worker.runtime_report_generation`                                                   | Runtime report generation configuration                                                                                                                                                                                            | `{}`                        |
| `anchoreConfig.reports_worker.cycle_timers`                                                                | Cycle timers for the reports worker service                                                                                                                                                                                        | `{}`                        |
| `anchoreConfig.simplequeue.extendedConfig`                                                                 | appends additional configs to the simplequeue service's Anchore configs                                                                                                                                                            | `{}`                        |
| `anchoreConfig.simplequeue.server`                                                                         | Server configuration for the service                                                                                                                                                                                               | `{}`                        |
| `anchoreConfig.simplequeue.external_hostname`                                                              | External hostname for the service                                                                                                                                                                                                  | `nil`                       |
| `anchoreConfig.simplequeue.external_port`                                                                  | External port for the service                                                                                                                                                                                                      | `nil`                       |
| `anchoreConfig.simplequeue.cycle_timers`                                                                   | Cycle timers for the simplequeue service                                                                                                                                                                                           | `{}`                        |
| `anchoreConfig.data_syncer.auto_sync_enabled`                                                              | Enable automatic data synchronization                                                                                                                                                                                              | `true`                      |
| `anchoreConfig.data_syncer.extendedConfig`                                                                 | appends additional configs to the data_syncer service's Anchore configs                                                                                                                                                            | `{}`                        |
| `anchoreConfig.data_syncer.server`                                                                         | Server configuration for the service                                                                                                                                                                                               | `{}`                        |
| `anchoreConfig.data_syncer.external_hostname`                                                              | External hostname for the service                                                                                                                                                                                                  | `nil`                       |
| `anchoreConfig.data_syncer.external_port`                                                                  | External port for the service                                                                                                                                                                                                      | `nil`                       |
| `anchoreConfig.data_syncer.cycle_timers`                                                                   | Cycle timers for the data syncer service                                                                                                                                                                                           | `{}`                        |
| `anchoreConfig.ui.enable_proxy`                                                                            | Trust a reverse proxy when setting secure cookies (via the `X-Forwarded-Proto` header)                                                                                                                                             | `false`                     |
| `anchoreConfig.ui.enable_ssl`                                                                              | Enable SSL in the Anchore UI container                                                                                                                                                                                             | `false`                     |
| `anchoreConfig.ui.enable_shared_login`                                                                     | Allow single user to start multiple Anchore UI sessions                                                                                                                                                                            | `true`                      |
| `anchoreConfig.ui.redis_flushdb`                                                                           | Flush user session keys and empty data on Anchore UI startup                                                                                                                                                                       | `true`                      |
| `anchoreConfig.ui.force_websocket`                                                                         | Force WebSocket protocol for socket message communications                                                                                                                                                                         | `false`                     |
| `anchoreConfig.ui.authentication_lock.count`                                                               | Number of failed authentication attempts allowed before a temporary lock is applied                                                                                                                                                | `5`                         |
| `anchoreConfig.ui.authentication_lock.expires`                                                             | Authentication lock duration                                                                                                                                                                                                       | `300`                       |
| `anchoreConfig.ui.sso_auth_only`                                                                           | Enable SSO authentication only                                                                                                                                                                                                     | `false`                     |
| `anchoreConfig.ui.custom_links`                                                                            | List of up to 10 external links provided                                                                                                                                                                                           | `{}`                        |
| `anchoreConfig.ui.enable_add_repositories`                                                                 | Specify what users can add image repositories to the Anchore UI                                                                                                                                                                    | `{}`                        |
| `anchoreConfig.ui.custom_message`                                                                          | Custom message to display on the login page                                                                                                                                                                                        | `{}`                        |
| `anchoreConfig.ui.banners`                                                                                 | Provide messages that will be displayed as a banner at the top and/or bottom of the application or only the login page.                                                                                                            | `{}`                        |
| `anchoreConfig.ui.log_level`                                                                               | Descriptive detail of the application log output                                                                                                                                                                                   | `http`                      |
| `anchoreConfig.ui.log_format`                                                                              | Rendering of the application log output                                                                                                                                                                                            | `text`                      |
| `anchoreConfig.ui.enrich_inventory_view`                                                                   | aggregate and include compliance and vulnerability data from the reports service.                                                                                                                                                  | `true`                      |
| `anchoreConfig.ui.appdb_config.native`                                                                     | toggle the postgreSQL drivers used to connect to the database between the native and the NodeJS drivers.                                                                                                                           | `true`                      |
| `anchoreConfig.ui.appdb_config.pool.max`                                                                   | maximum number of simultaneous connections allowed in the connection pool                                                                                                                                                          | `10`                        |
| `anchoreConfig.ui.appdb_config.pool.min`                                                                   | minimum number of connections                                                                                                                                                                                                      | `0`                         |
| `anchoreConfig.ui.appdb_config.pool.acquire`                                                               | the timeout in milliseconds used when acquiring a new connection                                                                                                                                                                   | `30000`                     |
| `anchoreConfig.ui.appdb_config.pool.idle`                                                                  | the maximum time that a connection can be idle before being released                                                                                                                                                               | `10000`                     |
| `anchoreConfig.ui.dbUser`                                                                                  | allows overriding and separation of the ui database user.                                                                                                                                                                          | `""`                        |
| `anchoreConfig.ui.dbPassword`                                                                              | allows overriding and separation of the ui database user authentication                                                                                                                                                            | `""`                        |

### Anchore Analyzer k8s Deployment Parameters

| Name                                 | Description                                                                                                                                                                  | Value  |
| ------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------ |
| `analyzer.replicaCount`              | Number of replicas for the Anchore Analyzer deployment                                                                                                                       | `1`    |
| `analyzer.service.port`              | The port used for gatherings metrics when .Values.metricsEnabled=true                                                                                                        | `8084` |
| `analyzer.service.domainSuffix`      | domain suffix for appending to the ANCHORE_ENDPOINT_HOSTNAME. If blank, domainSuffix will be "namespace.svc.cluster.local". Takes precedence over the top level domainSuffix | `""`   |
| `analyzer.extraEnv`                  | Set extra environment variables for Anchore Analyzer pods                                                                                                                    | `[]`   |
| `analyzer.extraVolumes`              | Define additional volumes for Anchore Analyzer pods                                                                                                                          | `[]`   |
| `analyzer.extraVolumeMounts`         | Define additional volume mounts for Anchore Analyzer pods                                                                                                                    | `[]`   |
| `analyzer.initContainers`            | Define additional initContainer containers for Anchore Analyzer pods                                                                                                         | `[]`   |
| `analyzer.hostAliases`               | Define custom /etc/hosts entries for Anchore Analyzer pods                                                                                                                   | `[]`   |
| `analyzer.resources`                 | Resource requests and limits for Anchore Analyzer pods                                                                                                                       | `{}`   |
| `analyzer.labels`                    | Labels for Anchore Analyzer pods                                                                                                                                             | `{}`   |
| `analyzer.annotations`               | Annotation for Anchore Analyzer pods                                                                                                                                         | `{}`   |
| `analyzer.nodeSelector`              | Node labels for Anchore Analyzer pod assignment                                                                                                                              | `{}`   |
| `analyzer.tolerations`               | Tolerations for Anchore Analyzer pod assignment                                                                                                                              | `[]`   |
| `analyzer.affinity`                  | Affinity for Anchore Analyzer pod assignment                                                                                                                                 | `{}`   |
| `analyzer.topologySpreadConstraints` | Topology spread constraints for Anchore Analyzer pod assignment                                                                                                              | `[]`   |
| `analyzer.serviceAccountName`        | Service account name for Anchore API pods                                                                                                                                    | `""`   |
| `analyzer.containerSecurityContext`  | Security context for the Anchore Analyzer containers                                                                                                                         | `{}`   |
| `analyzer.scratchVolume.details`     | Details for the k8s volume to be created for Anchore Analyzer scratch space                                                                                                  | `{}`   |

### Anchore API k8s Deployment Parameters

| Name                            | Description                                                                                                                                                                  | Value       |
| ------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------- |
| `api.replicaCount`              | Number of replicas for Anchore API deployment                                                                                                                                | `1`         |
| `api.service.type`              | Service type for Anchore API                                                                                                                                                 | `ClusterIP` |
| `api.service.port`              | Service port for Anchore API                                                                                                                                                 | `8228`      |
| `api.service.annotations`       | Annotations for Anchore API service                                                                                                                                          | `{}`        |
| `api.service.labels`            | Labels for Anchore API service                                                                                                                                               | `{}`        |
| `api.service.nodePort`          | nodePort for Anchore API service                                                                                                                                             | `""`        |
| `api.service.domainSuffix`      | domain suffix for appending to the ANCHORE_ENDPOINT_HOSTNAME. If blank, domainSuffix will be "namespace.svc.cluster.local". Takes precedence over the top level domainSuffix | `""`        |
| `api.extraEnv`                  | Set extra environment variables for Anchore API pods                                                                                                                         | `[]`        |
| `api.extraVolumes`              | Define additional volumes for Anchore API pods                                                                                                                               | `[]`        |
| `api.extraVolumeMounts`         | Define additional volume mounts for Anchore API pods                                                                                                                         | `[]`        |
| `api.initContainers`            | Define additional initContainer containers for Anchore API pods                                                                                                              | `[]`        |
| `api.hostAliases`               | Define custom /etc/hosts entries for Anchore API pods                                                                                                                        | `[]`        |
| `api.resources`                 | Resource requests and limits for Anchore API pods                                                                                                                            | `{}`        |
| `api.labels`                    | Labels for Anchore API pods                                                                                                                                                  | `{}`        |
| `api.annotations`               | Annotation for Anchore API pods                                                                                                                                              | `{}`        |
| `api.nodeSelector`              | Node labels for Anchore API pod assignment                                                                                                                                   | `{}`        |
| `api.tolerations`               | Tolerations for Anchore API pod assignment                                                                                                                                   | `[]`        |
| `api.affinity`                  | Affinity for Anchore API pod assignment                                                                                                                                      | `{}`        |
| `api.topologySpreadConstraints` | Topology spread constraints for Anchore API pod assignment                                                                                                                   | `[]`        |
| `api.serviceAccountName`        | Service account name for Anchore API pods                                                                                                                                    | `""`        |
| `api.containerSecurityContext`  | Security context for the Anchore API containers                                                                                                                              | `{}`        |
| `api.scratchVolume.details`     | Details for the k8s volume to be created for Anchore API scratch space                                                                                                       | `{}`        |

### Anchore Catalog k8s Deployment Parameters

| Name                                | Description                                                                                                                                                                  | Value       |
| ----------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------- |
| `catalog.replicaCount`              | Number of replicas for the Anchore Catalog deployment                                                                                                                        | `1`         |
| `catalog.service.type`              | Service type for Anchore Catalog                                                                                                                                             | `ClusterIP` |
| `catalog.service.port`              | Service port for Anchore Catalog                                                                                                                                             | `8082`      |
| `catalog.service.annotations`       | Annotations for Anchore Catalog service                                                                                                                                      | `{}`        |
| `catalog.service.labels`            | Labels for Anchore Catalog service                                                                                                                                           | `{}`        |
| `catalog.service.nodePort`          | nodePort for Anchore Catalog service                                                                                                                                         | `""`        |
| `catalog.service.domainSuffix`      | domain suffix for appending to the ANCHORE_ENDPOINT_HOSTNAME. If blank, domainSuffix will be "namespace.svc.cluster.local". Takes precedence over the top level domainSuffix | `""`        |
| `catalog.extraEnv`                  | Set extra environment variables for Anchore Catalog pods                                                                                                                     | `[]`        |
| `catalog.extraVolumes`              | Define additional volumes for Anchore Catalog pods                                                                                                                           | `[]`        |
| `catalog.extraVolumeMounts`         | Define additional volume mounts for Anchore Catalog pods                                                                                                                     | `[]`        |
| `catalog.initContainers`            | Define additional initContainer containers for Anchore Catalog pods                                                                                                          | `[]`        |
| `catalog.hostAliases`               | Define custom /etc/hosts entries for Anchore Catalog pods                                                                                                                    | `[]`        |
| `catalog.resources`                 | Resource requests and limits for Anchore Catalog pods                                                                                                                        | `{}`        |
| `catalog.labels`                    | Labels for Anchore Catalog pods                                                                                                                                              | `{}`        |
| `catalog.annotations`               | Annotation for Anchore Catalog pods                                                                                                                                          | `{}`        |
| `catalog.nodeSelector`              | Node labels for Anchore Catalog pod assignment                                                                                                                               | `{}`        |
| `catalog.tolerations`               | Tolerations for Anchore Catalog pod assignment                                                                                                                               | `[]`        |
| `catalog.affinity`                  | Affinity for Anchore Catalog pod assignment                                                                                                                                  | `{}`        |
| `catalog.topologySpreadConstraints` | Topology spread constraints for Anchore Catalog pod assignment                                                                                                               | `[]`        |
| `catalog.serviceAccountName`        | Service account name for Anchore Catalog pods                                                                                                                                | `""`        |
| `catalog.containerSecurityContext`  | Security context for the Anchore Catalog containers                                                                                                                          | `{}`        |
| `catalog.scratchVolume.details`     | Details for the k8s volume to be created for Anchore Catalog scratch space                                                                                                   | `{}`        |

### Anchore Component Catalog k8s Deployment Parameters

| Name                                         | Description                                                                                                                                                                  | Value       |
| -------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------- |
| `componentCatalog.service.type`              | Service type for Anchore Component Catalog                                                                                                                                   | `ClusterIP` |
| `componentCatalog.service.port`              | Service port for Anchore Component Catalog                                                                                                                                   | `8228`      |
| `componentCatalog.service.annotations`       | Annotations for Anchore Component Catalog service                                                                                                                            | `{}`        |
| `componentCatalog.service.labels`            | Labels for Anchore Component Catalog service                                                                                                                                 | `{}`        |
| `componentCatalog.service.nodePort`          | nodePort for Anchore Component Catalog service                                                                                                                               | `""`        |
| `componentCatalog.service.domainSuffix`      | domain suffix for appending to the ANCHORE_ENDPOINT_HOSTNAME. If blank, domainSuffix will be "namespace.svc.cluster.local". Takes precedence over the top level domainSuffix | `""`        |
| `componentCatalog.extraEnv`                  | Set extra environment variables for Anchore Component Catalog pods                                                                                                           | `[]`        |
| `componentCatalog.extraVolumes`              | Define additional volumes for Anchore Component Catalog pods                                                                                                                 | `[]`        |
| `componentCatalog.extraVolumeMounts`         | Define additional volume mounts for Anchore Component Catalog pods                                                                                                           | `[]`        |
| `componentCatalog.initContainers`            | Define additional initContainer containers for Anchore Component Catalog pods                                                                                                | `[]`        |
| `componentCatalog.hostAliases`               | Define custom /etc/hosts entries for Anchore Component Catalog pods                                                                                                          | `[]`        |
| `componentCatalog.resources`                 | Resource requests and limits for Anchore Component Catalog pods                                                                                                              | `{}`        |
| `componentCatalog.labels`                    | Labels for Anchore Component Catalog pods                                                                                                                                    | `{}`        |
| `componentCatalog.annotations`               | Annotation for Anchore Component Catalog pods                                                                                                                                | `{}`        |
| `componentCatalog.nodeSelector`              | Node labels for Anchore Component Catalog pod assignment                                                                                                                     | `{}`        |
| `componentCatalog.tolerations`               | Tolerations for Anchore Component Catalog pod assignment                                                                                                                     | `[]`        |
| `componentCatalog.affinity`                  | Affinity for Anchore Component Catalog pod assignment                                                                                                                        | `{}`        |
| `componentCatalog.topologySpreadConstraints` | Topology spread constraints for Anchore Component Catalog pod assignment                                                                                                     | `[]`        |
| `componentCatalog.serviceAccountName`        | Service account name for Anchore Component Catalog pods                                                                                                                      | `""`        |
| `componentCatalog.containerSecurityContext`  | Security context for the Anchore Component Catalog containers                                                                                                                | `{}`        |
| `componentCatalog.scratchVolume.details`     | Details for the k8s volume to be created for Anchore Component Catalog scratch space                                                                                         | `{}`        |

### Anchore DataSyncer k8s Deployment Parameters

| Name                                   | Description                                                                                                                                                                  | Value       |
| -------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------- |
| `dataSyncer.replicaCount`              | Number of replicas for the Anchore DataSyncer deployment                                                                                                                     | `1`         |
| `dataSyncer.service.type`              | Service type for Anchore DataSyncer                                                                                                                                          | `ClusterIP` |
| `dataSyncer.service.port`              | Service port for Anchore DataSyncer                                                                                                                                          | `8778`      |
| `dataSyncer.service.annotations`       | Annotations for Anchore DataSyncer service                                                                                                                                   | `{}`        |
| `dataSyncer.service.labels`            | Labels for Anchore DataSyncer service                                                                                                                                        | `{}`        |
| `dataSyncer.service.nodePort`          | nodePort for Anchore DataSyncer service                                                                                                                                      | `""`        |
| `dataSyncer.service.domainSuffix`      | domain suffix for appending to the ANCHORE_ENDPOINT_HOSTNAME. If blank, domainSuffix will be "namespace.svc.cluster.local". Takes precedence over the top level domainSuffix | `""`        |
| `dataSyncer.extraEnv`                  | Set extra environment variables for Anchore DataSyncer pods                                                                                                                  | `[]`        |
| `dataSyncer.extraVolumes`              | Define additional volumes for Anchore DataSyncer pods                                                                                                                        | `[]`        |
| `dataSyncer.extraVolumeMounts`         | Define additional volume mounts for Anchore DataSyncer pods                                                                                                                  | `[]`        |
| `dataSyncer.initContainers`            | Define additional initContainer containers for Anchore Data Syncer pods                                                                                                      | `[]`        |
| `dataSyncer.hostAliases`               | Define custom /etc/hosts entries for Anchore Data Syncer pods                                                                                                                | `[]`        |
| `dataSyncer.resources`                 | Resource requests and limits for Anchore DataSyncer pods                                                                                                                     | `{}`        |
| `dataSyncer.labels`                    | Labels for Anchore DataSyncer pods                                                                                                                                           | `{}`        |
| `dataSyncer.annotations`               | Annotation for Anchore DataSyncer pods                                                                                                                                       | `{}`        |
| `dataSyncer.nodeSelector`              | Node labels for Anchore DataSyncer pod assignment                                                                                                                            | `{}`        |
| `dataSyncer.tolerations`               | Tolerations for Anchore DataSyncer pod assignment                                                                                                                            | `[]`        |
| `dataSyncer.affinity`                  | Affinity for Anchore DataSyncer pod assignment                                                                                                                               | `{}`        |
| `dataSyncer.topologySpreadConstraints` | Topology spread constraints for Anchore DataSyncer pod assignment                                                                                                            | `[]`        |
| `dataSyncer.serviceAccountName`        | Service account name for Anchore DataSyncer pods                                                                                                                             | `""`        |
| `dataSyncer.containerSecurityContext`  | Security context for the Anchore DataSyncer containers                                                                                                                       | `{}`        |
| `dataSyncer.scratchVolume.details`     | Details for the k8s volume to be created for Anchore DataSyncer scratch space                                                                                                | `{}`        |

### Anchore Notifications Parameters

| Name                                      | Description                                                                                                                                                                  | Value       |
| ----------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------- |
| `notifications.replicaCount`              | Number of replicas for the Anchore Notifications deployment                                                                                                                  | `1`         |
| `notifications.service.type`              | Service type for Anchore Notifications                                                                                                                                       | `ClusterIP` |
| `notifications.service.port`              | Service port for Anchore Notifications                                                                                                                                       | `8668`      |
| `notifications.service.annotations`       | Annotations for Anchore Notifications service                                                                                                                                | `{}`        |
| `notifications.service.labels`            | Labels for Anchore Notifications service                                                                                                                                     | `{}`        |
| `notifications.service.nodePort`          | nodePort for Anchore Notifications service                                                                                                                                   | `""`        |
| `notifications.service.domainSuffix`      | domain suffix for appending to the ANCHORE_ENDPOINT_HOSTNAME. If blank, domainSuffix will be "namespace.svc.cluster.local". Takes precedence over the top level domainSuffix | `""`        |
| `notifications.extraEnv`                  | Set extra environment variables for Anchore Notifications pods                                                                                                               | `[]`        |
| `notifications.extraVolumes`              | Define additional volumes for Anchore Notifications pods                                                                                                                     | `[]`        |
| `notifications.extraVolumeMounts`         | Define additional volume mounts for Anchore Notifications pods                                                                                                               | `[]`        |
| `notifications.initContainers`            | Define additional initContainer containers for Anchore Notification pods                                                                                                     | `[]`        |
| `notifications.hostAliases`               | Define custom /etc/hosts entries for Anchore Notifications pods                                                                                                              | `[]`        |
| `notifications.resources`                 | Resource requests and limits for Anchore Notifications pods                                                                                                                  | `{}`        |
| `notifications.labels`                    | Labels for Anchore Notifications pods                                                                                                                                        | `{}`        |
| `notifications.annotations`               | Annotation for Anchore Notifications pods                                                                                                                                    | `{}`        |
| `notifications.nodeSelector`              | Node labels for Anchore Notifications pod assignment                                                                                                                         | `{}`        |
| `notifications.tolerations`               | Tolerations for Anchore Notifications pod assignment                                                                                                                         | `[]`        |
| `notifications.affinity`                  | Affinity for Anchore Notifications pod assignment                                                                                                                            | `{}`        |
| `notifications.topologySpreadConstraints` | Topology spread constraints for Anchore Notifications pod assignment                                                                                                         | `[]`        |
| `notifications.containerSecurityContext`  | Security context for the Anchore Notifications containers                                                                                                                    | `{}`        |
| `notifications.serviceAccountName`        | Service account name for Anchore Notifications pods                                                                                                                          | `""`        |
| `notifications.scratchVolume.details`     | Details for the k8s volume to be created for Anchore Notifications scratch space                                                                                             | `{}`        |

### Anchore Policy Engine k8s Deployment Parameters

| Name                                     | Description                                                                                                                                                                  | Value       |
| ---------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------- |
| `policyEngine.replicaCount`              | Number of replicas for the Anchore Policy Engine deployment                                                                                                                  | `1`         |
| `policyEngine.service.type`              | Service type for Anchore Policy Engine                                                                                                                                       | `ClusterIP` |
| `policyEngine.service.port`              | Service port for Anchore Policy Engine                                                                                                                                       | `8087`      |
| `policyEngine.service.annotations`       | Annotations for Anchore Policy Engine service                                                                                                                                | `{}`        |
| `policyEngine.service.labels`            | Labels for Anchore Policy Engine service                                                                                                                                     | `{}`        |
| `policyEngine.service.nodePort`          | nodePort for Anchore Policy Engine service                                                                                                                                   | `""`        |
| `policyEngine.service.domainSuffix`      | domain suffix for appending to the ANCHORE_ENDPOINT_HOSTNAME. If blank, domainSuffix will be "namespace.svc.cluster.local". Takes precedence over the top level domainSuffix | `""`        |
| `policyEngine.extraEnv`                  | Set extra environment variables for Anchore Policy Engine pods                                                                                                               | `[]`        |
| `policyEngine.extraVolumes`              | Define additional volumes for Anchore Policy Engine pods                                                                                                                     | `[]`        |
| `policyEngine.extraVolumeMounts`         | Define additional volume mounts for Anchore Policy Engine pods                                                                                                               | `[]`        |
| `policyEngine.initContainers`            | Define additional initContainer containers for Anchore Policy Engine pods                                                                                                    | `[]`        |
| `policyEngine.hostAliases`               | Define custom /etc/hosts entries for Anchore Policy Engine pods                                                                                                              | `[]`        |
| `policyEngine.resources`                 | Resource requests and limits for Anchore Policy Engine pods                                                                                                                  | `{}`        |
| `policyEngine.labels`                    | Labels for Anchore Policy Engine pods                                                                                                                                        | `{}`        |
| `policyEngine.annotations`               | Annotation for Anchore Policy Engine pods                                                                                                                                    | `{}`        |
| `policyEngine.nodeSelector`              | Node labels for Anchore Policy Engine pod assignment                                                                                                                         | `{}`        |
| `policyEngine.tolerations`               | Tolerations for Anchore Policy Engine pod assignment                                                                                                                         | `[]`        |
| `policyEngine.affinity`                  | Affinity for Anchore Policy Engine pod assignment                                                                                                                            | `{}`        |
| `policyEngine.topologySpreadConstraints` | Topology spread constraints for Anchore Policy Engine pod assignment                                                                                                         | `[]`        |
| `policyEngine.serviceAccountName`        | Service account name for Anchore Policy Engine pods                                                                                                                          | `""`        |
| `policyEngine.containerSecurityContext`  | Security context for the Anchore Policy Engine containers                                                                                                                    | `{}`        |
| `policyEngine.scratchVolume.details`     | Details for the k8s volume to be created for Anchore Policy Engine scratch space                                                                                             | `{}`        |

### Anchore Reports Parameters

| Name                                | Description                                                                                                                                                                  | Value       |
| ----------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------- |
| `reports.replicaCount`              | Number of replicas for the Anchore Reports deployment                                                                                                                        | `1`         |
| `reports.service.type`              | Service type for Anchore Reports                                                                                                                                             | `ClusterIP` |
| `reports.service.port`              | Service port for Anchore Reports                                                                                                                                             | `8558`      |
| `reports.service.annotations`       | Annotations for Anchore Reports service                                                                                                                                      | `{}`        |
| `reports.service.labels`            | Labels for Anchore Reports service                                                                                                                                           | `{}`        |
| `reports.service.nodePort`          | nodePort for Anchore Reports service                                                                                                                                         | `""`        |
| `reports.service.domainSuffix`      | domain suffix for appending to the ANCHORE_ENDPOINT_HOSTNAME. If blank, domainSuffix will be "namespace.svc.cluster.local". Takes precedence over the top level domainSuffix | `""`        |
| `reports.extraEnv`                  | Set extra environment variables for Anchore Reports pods                                                                                                                     | `[]`        |
| `reports.extraVolumes`              | Define additional volumes for Anchore Reports pods                                                                                                                           | `[]`        |
| `reports.extraVolumeMounts`         | Define additional volume mounts for Anchore Reports pods                                                                                                                     | `[]`        |
| `reports.initContainers`            | Define additional initContainer containers for Anchore Reports pods                                                                                                          | `[]`        |
| `reports.hostAliases`               | Define custom /etc/hosts entries for Anchore Reports pods                                                                                                                    | `[]`        |
| `reports.resources`                 | Resource requests and limits for Anchore Reports pods                                                                                                                        | `{}`        |
| `reports.labels`                    | Labels for Anchore Reports pods                                                                                                                                              | `{}`        |
| `reports.annotations`               | Annotation for Anchore Reports pods                                                                                                                                          | `{}`        |
| `reports.nodeSelector`              | Node labels for Anchore Reports pod assignment                                                                                                                               | `{}`        |
| `reports.tolerations`               | Tolerations for Anchore Reports pod assignment                                                                                                                               | `[]`        |
| `reports.affinity`                  | Affinity for Anchore Reports pod assignment                                                                                                                                  | `{}`        |
| `reports.topologySpreadConstraints` | Topology spread constraints for Anchore Reports pod assignment                                                                                                               | `[]`        |
| `reports.serviceAccountName`        | Service account name for Anchore Reports pods                                                                                                                                | `""`        |
| `reports.containerSecurityContext`  | Security context for the Anchore Reports containers                                                                                                                          | `{}`        |
| `reports.scratchVolume.details`     | Details for the k8s volume to be created for Anchore Reports scratch space                                                                                                   | `{}`        |

### Anchore Reports Worker Parameters

| Name                                      | Description                                                                                                                                                                  | Value       |
| ----------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------- |
| `reportsWorker.replicaCount`              | Number of replicas for the Anchore Reports deployment                                                                                                                        | `1`         |
| `reportsWorker.service.type`              | Service type for Anchore Reports Worker                                                                                                                                      | `ClusterIP` |
| `reportsWorker.service.port`              | Service port for Anchore Reports Worker                                                                                                                                      | `8559`      |
| `reportsWorker.service.annotations`       | Annotations for Anchore Reports Worker service                                                                                                                               | `{}`        |
| `reportsWorker.service.labels`            | Labels for Anchore Reports Worker service                                                                                                                                    | `{}`        |
| `reportsWorker.service.nodePort`          | nodePort for Anchore Reports Worker service                                                                                                                                  | `""`        |
| `reportsWorker.service.domainSuffix`      | domain suffix for appending to the ANCHORE_ENDPOINT_HOSTNAME. If blank, domainSuffix will be "namespace.svc.cluster.local". Takes precedence over the top level domainSuffix | `""`        |
| `reportsWorker.extraEnv`                  | Set extra environment variables for Anchore Reports Worker pods                                                                                                              | `[]`        |
| `reportsWorker.extraVolumes`              | Define additional volumes for Anchore Reports Worker pods                                                                                                                    | `[]`        |
| `reportsWorker.extraVolumeMounts`         | Define additional volume mounts for Anchore Reports Worker pods                                                                                                              | `[]`        |
| `reportsWorker.initContainers`            | Define additional initContainer containers for Anchore Reports Worker pods                                                                                                   | `[]`        |
| `reportsWorker.hostAliases`               | Define custom /etc/hosts entries for Anchore Reports Worker pods                                                                                                             | `[]`        |
| `reportsWorker.resources`                 | Resource requests and limits for Anchore Reports Worker pods                                                                                                                 | `{}`        |
| `reportsWorker.labels`                    | Labels for Anchore Reports Worker pods                                                                                                                                       | `{}`        |
| `reportsWorker.annotations`               | Annotation for Anchore Reports Worker pods                                                                                                                                   | `{}`        |
| `reportsWorker.nodeSelector`              | Node labels for Anchore Reports Worker pod assignment                                                                                                                        | `{}`        |
| `reportsWorker.tolerations`               | Tolerations for Anchore Reports Worker pod assignment                                                                                                                        | `[]`        |
| `reportsWorker.affinity`                  | Affinity for Anchore Reports Worker pod assignment                                                                                                                           | `{}`        |
| `reportsWorker.topologySpreadConstraints` | Topology spread constraints for Anchore Reports Worker pod assignment                                                                                                        | `[]`        |
| `reportsWorker.serviceAccountName`        | Service account name for Anchore Reports Worker pods                                                                                                                         | `""`        |
| `reportsWorker.containerSecurityContext`  | Security context for the Anchore Reports Worker containers                                                                                                                   | `{}`        |
| `reportsWorker.scratchVolume.details`     | Details for the k8s volume to be created for Anchore Reports Worker scratch space                                                                                            | `{}`        |

### Anchore Simple Queue Parameters

| Name                                    | Description                                                                                                                                                                  | Value       |
| --------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------- |
| `simpleQueue.replicaCount`              | Number of replicas for the Anchore Simple Queue deployment                                                                                                                   | `1`         |
| `simpleQueue.service.type`              | Service type for Anchore Simple Queue                                                                                                                                        | `ClusterIP` |
| `simpleQueue.service.port`              | Service port for Anchore Simple Queue                                                                                                                                        | `8083`      |
| `simpleQueue.service.annotations`       | Annotations for Anchore Simple Queue service                                                                                                                                 | `{}`        |
| `simpleQueue.service.labels`            | Labels for Anchore Simple Queue service                                                                                                                                      | `{}`        |
| `simpleQueue.service.nodePort`          | nodePort for Anchore Simple Queue service                                                                                                                                    | `""`        |
| `simpleQueue.service.domainSuffix`      | domain suffix for appending to the ANCHORE_ENDPOINT_HOSTNAME. If blank, domainSuffix will be "namespace.svc.cluster.local". Takes precedence over the top level domainSuffix | `""`        |
| `simpleQueue.extraEnv`                  | Set extra environment variables for Anchore Simple Queue pods                                                                                                                | `[]`        |
| `simpleQueue.extraVolumes`              | Define additional volumes for Anchore Simple Queue pods                                                                                                                      | `[]`        |
| `simpleQueue.extraVolumeMounts`         | Define additional volume mounts for Anchore Simple Queue pods                                                                                                                | `[]`        |
| `simpleQueue.initContainers`            | Define additional initContainer containers for Anchore Simple Queue pods                                                                                                     | `[]`        |
| `simpleQueue.hostAliases`               | Define custom /etc/hosts entries for Anchore Simple Queue pods                                                                                                               | `[]`        |
| `simpleQueue.resources`                 | Resource requests and limits for Anchore Simple Queue pods                                                                                                                   | `{}`        |
| `simpleQueue.labels`                    | Labels for Anchore Simple Queue pods                                                                                                                                         | `{}`        |
| `simpleQueue.annotations`               | Annotation for Anchore Simple Queue pods                                                                                                                                     | `{}`        |
| `simpleQueue.nodeSelector`              | Node labels for Anchore Simple Queue pod assignment                                                                                                                          | `{}`        |
| `simpleQueue.tolerations`               | Tolerations for Anchore Simple Queue pod assignment                                                                                                                          | `[]`        |
| `simpleQueue.affinity`                  | Affinity for Anchore Simple Queue pod assignment                                                                                                                             | `{}`        |
| `simpleQueue.topologySpreadConstraints` | Topology spread constraints for Anchore Simple Queue pod assignment                                                                                                          | `[]`        |
| `simpleQueue.serviceAccountName`        | Service account name for Anchore Simple Queue pods                                                                                                                           | `""`        |
| `simpleQueue.containerSecurityContext`  | Security context for the Anchore Simple Queue containers                                                                                                                     | `{}`        |
| `simpleQueue.scratchVolume.details`     | Details for the k8s volume to be created for Anchore Simple Queue scratch space                                                                                              | `{}`        |

### Anchore UI Parameters

| Name                           | Description                                                                                                                                                                  | Value                                                                     |
| ------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| `ui.image.registry`            | Registry for the Anchore UI image. Empty means take it from global.imageRegistryHost; set it to pull this one image from a different registry                                | `""`                                                                      |
| `ui.image.repository`          | Repository for the Anchore UI image                                                                                                                                          | `anchore/enterprise-ui`                                                   |
| `ui.image.digest`              | Digest for the Anchore UI image. Used when ui.image.tag is not set                                                                                                           | `sha256:61ffd1f45e73a9e265061ebe092588b82adc0efb551c0b2ce9c8ee555583454a` |
| `ui.image.tag`                 | Tag for the Anchore UI image. Set it to deploy a specific version instead of the digest the chart pins; quote the value so it is read as a string                            | `""`                                                                      |
| `ui.imagePullPolicy`           | Image pull policy for Anchore UI image                                                                                                                                       | `IfNotPresent`                                                            |
| `ui.existingSecretName`        | Name of an existing secret to be used for Anchore UI DB and Redis endpoints                                                                                                  | `anchore-enterprise-ui-env`                                               |
| `ui.ldapsRootCaCertName`       | Name of the custom CA certificate file store in `.Values.certStoreSecretName`                                                                                                | `""`                                                                      |
| `ui.service.type`              | Service type for Anchore UI                                                                                                                                                  | `ClusterIP`                                                               |
| `ui.service.port`              | Service port for Anchore UI                                                                                                                                                  | `80`                                                                      |
| `ui.service.annotations`       | Annotations for Anchore UI service                                                                                                                                           | `{}`                                                                      |
| `ui.service.labels`            | Labels for Anchore UI service                                                                                                                                                | `{}`                                                                      |
| `ui.service.sessionAffinity`   | Session Affinity for Ui service                                                                                                                                              | `ClientIP`                                                                |
| `ui.service.nodePort`          | nodePort for Anchore UI service                                                                                                                                              | `""`                                                                      |
| `ui.service.domainSuffix`      | domain suffix for appending to the ANCHORE_ENDPOINT_HOSTNAME. If blank, domainSuffix will be "namespace.svc.cluster.local". Takes precedence over the top level domainSuffix | `""`                                                                      |
| `ui.extraEnv`                  | Set extra environment variables for Anchore UI pods                                                                                                                          | `[]`                                                                      |
| `ui.extraVolumes`              | Define additional volumes for Anchore UI pods                                                                                                                                | `[]`                                                                      |
| `ui.extraVolumeMounts`         | Define additional volume mounts for Anchore UI pods                                                                                                                          | `[]`                                                                      |
| `ui.initContainers`            | Define additional initContainer containers for Anchore UI pods                                                                                                               | `[]`                                                                      |
| `ui.hostAliases`               | Define custom /etc/hosts entries for Anchore UI pods                                                                                                                         | `[]`                                                                      |
| `ui.resources`                 | Resource requests and limits for Anchore UI pods                                                                                                                             | `{}`                                                                      |
| `ui.labels`                    | Labels for Anchore UI pods                                                                                                                                                   | `{}`                                                                      |
| `ui.annotations`               | Annotation for Anchore UI pods                                                                                                                                               | `{}`                                                                      |
| `ui.nodeSelector`              | Node labels for Anchore UI pod assignment                                                                                                                                    | `{}`                                                                      |
| `ui.tolerations`               | Tolerations for Anchore UI pod assignment                                                                                                                                    | `[]`                                                                      |
| `ui.affinity`                  | Affinity for Anchore ui pod assignment                                                                                                                                       | `{}`                                                                      |
| `ui.topologySpreadConstraints` | Topology spread constraints for Anchore UI pod assignment                                                                                                                    | `[]`                                                                      |
| `ui.containerSecurityContext`  | Security context for the Anchore UI containers                                                                                                                               | `{}`                                                                      |
| `ui.serviceAccountName`        | Service account name for Anchore UI pods                                                                                                                                     | `""`                                                                      |
| `ui.scratchVolume.details`     | Details for the k8s volume to be created for Anchore UI scratch space                                                                                                        | `{}`                                                                      |

### Anchore Pre-Install Job Parameters

| Name                                    | Description                                                                                                                                                                                                                | Value  |
| --------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------ |
| `preInstallJob.enabled`                 | Run the pre-install hook job that verifies database connectivity before installing. Disable if the chart cannot construct the DB connection (e.g. credentials injected as files rather than env vars via a Vault sidecar). | `true` |
| `preInstallJob.resources`               | Resource requests and limits for the Anchore pre-install job                                                                                                                                                               | `{}`   |
| `preInstallJob.nodeSelector`            | Node labels for the Anchore pre-install job pod assignment                                                                                                                                                                 | `{}`   |
| `preInstallJob.tolerations`             | Tolerations for the Anchore pre-install job pod assignment                                                                                                                                                                 | `[]`   |
| `preInstallJob.affinity`                | Affinity for the Anchore pre-install job pod assignment                                                                                                                                                                    | `{}`   |
| `preInstallJob.annotations`             | Annotations for the Anchore pre-install job                                                                                                                                                                                | `{}`   |
| `preInstallJob.labels`                  | Labels for the Anchore pre-install job                                                                                                                                                                                     | `{}`   |
| `preInstallJob.extraVolumes`            | Define additional volumes for Anchore pre-install job pods                                                                                                                                                                 | `[]`   |
| `preInstallJob.extraVolumeMounts`       | Define additional volume mounts for Anchore pre-install job pods                                                                                                                                                           | `[]`   |
| `preInstallJob.initContainers`          | Add custom initContainer containers to the Anchore pre-install job pods                                                                                                                                                    | `[]`   |
| `preInstallJob.hostAliases`             | Define custom /etc/hosts entries for Anchore pre-install job pods                                                                                                                                                          | `[]`   |
| `preInstallJob.ttlSecondsAfterFinished` | The time period in seconds the pre-install job, and its related pods should be retained for                                                                                                                                | `-1`   |

### Anchore Upgrade Job Parameters

| Name                                   | Description                                                                                                                                     | Value   |
| -------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| `upgradeJob.enabled`                   | Enable the Anchore Enterprise database upgrade job                                                                                              | `true`  |
| `upgradeJob.force`                     | Force the Anchore database upgrade job to run as a regular job instead of as a Helm hook                                                        | `false` |
| `upgradeJob.forceScaleDownDeployment`  | Force the Anchore upgrade job to scale down the anchore deployments before running the upgrade. By default                                      | `false` |
| `upgradeJob.rbacCreate`                | Create the ServiceAccount, Role and RoleBinding for the Anchore upgrade job                                                                     | `true`  |
| `upgradeJob.serviceAccountName`        | Name of the service account for the Anchore upgrade job                                                                                         | `""`    |
| `upgradeJob.usePostUpgradeHook`        | Use a Helm post-upgrade hook to run the upgrade job instead of the default pre-upgrade hook. This job does not require creating RBAC resources. | `false` |
| `upgradeJob.nodeSelector`              | Node labels for the Anchore upgrade job pod assignment                                                                                          | `{}`    |
| `upgradeJob.tolerations`               | Tolerations for the Anchore upgrade job pod assignment                                                                                          | `[]`    |
| `upgradeJob.affinity`                  | Affinity for the Anchore upgrade job pod assignment                                                                                             | `{}`    |
| `upgradeJob.topologySpreadConstraints` | Topology spread constraints for the Anchore upgrade job pod assignment                                                                          | `[]`    |
| `upgradeJob.containerSecurityContext`  | Security context for the Anchore upgrade job containers                                                                                         | `{}`    |
| `upgradeJob.annotations`               | Annotations for the Anchore upgrade job                                                                                                         | `{}`    |
| `upgradeJob.resources`                 | Resource requests and limits for the Anchore upgrade job                                                                                        | `{}`    |
| `upgradeJob.labels`                    | Labels for the Anchore upgrade job                                                                                                              | `{}`    |
| `upgradeJob.extraVolumes`              | Define additional volumes for Anchore Upgrade pods                                                                                              | `[]`    |
| `upgradeJob.extraVolumeMounts`         | Define additional volume mounts for Anchore Upgrade pods                                                                                        | `[]`    |
| `upgradeJob.initContainers`            | Add custom initContainer containers to the Anchore Upgrade pods                                                                                 | `[]`    |
| `upgradeJob.hostAliases`               | Define custom /etc/hosts entries for Anchore Upgrade pods                                                                                       | `[]`    |
| `upgradeJob.ttlSecondsAfterFinished`   | The time period in seconds the upgrade job, and it's related pods should be retained for                                                        | `-1`    |

### Ingress Parameters

| Name                       | Description                                                        | Value                          |
| -------------------------- | ------------------------------------------------------------------ | ------------------------------ |
| `ingress.enabled`          | Create an ingress resource for external Anchore service APIs       | `false`                        |
| `ingress.labels`           | Labels for the ingress resource                                    | `{}`                           |
| `ingress.annotations`      | Annotations for the ingress resource                               | `{}`                           |
| `ingress.apiHosts`         | List of custom hostnames for the Anchore API                       | `[]`                           |
| `ingress.apiPaths`         | The path used for accessing the Anchore API                        | `["/v2/","/version/","/exp/"]` |
| `ingress.uiHosts`          | List of custom hostnames for the Anchore UI                        | `[]`                           |
| `ingress.uiPath`           | The path used for accessing the Anchore UI                         | `/`                            |
| `ingress.tls`              | Configure tls for the ingress resource                             | `[]`                           |
| `ingress.ingressClassName` | sets the ingress class name. As of k8s v1.18, this should be nginx | `nginx`                        |

### Kubernetes Gateway API Parameters

| Name                                  | Description                                                            | Value   |
| ------------------------------------- | ---------------------------------------------------------------------- | ------- |
| `gatewayApi.enabled`                  | Enable Gateway API resources (HTTPRoutes and optionally Gateway)       | `false` |
| `gatewayApi.labels`                   | Common labels to add to all Gateway API resources                      | `{}`    |
| `gatewayApi.annotations`              | Common annotations to add to all Gateway API resources                 | `{}`    |
| `gatewayApi.gateway.create`           | Create a new Gateway resource. If false, reference an existing Gateway | `false` |
| `gatewayApi.gateway.name`             | Name of existing Gateway to reference (required if create=false)       | `""`    |
| `gatewayApi.gateway.namespace`        | Namespace of existing Gateway (for cross-namespace references)         | `""`    |
| `gatewayApi.gateway.sectionName`      | Specific listener section name on the Gateway                          | `""`    |
| `gatewayApi.gateway.gatewayClassName` | Gateway class name (required if create=true)                           | `""`    |
| `gatewayApi.gateway.listeners`        | Listener configuration when creating a Gateway                         | `[]`    |
| `gatewayApi.gateway.addresses`        | Gateway addresses configuration                                        | `[]`    |
| `gatewayApi.routes`                   | HTTPRoute definitions - each key creates an HTTPRoute resource         | `{}`    |

### Google CloudSQL DB Parameters

| Name                             | Description                                                                                                                                                                             | Value                       |
| -------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------- |
| `cloudsql.enabled`               | Use CloudSQL proxy container for GCP database access                                                                                                                                    | `false`                     |
| `cloudsql.image.registry`        | Registry for the GCE CloudSQL Proxy image. Stated because this is not a Docker Hub image, so global.imageRegistryHost does not apply to it. Override it to pull the proxy from a mirror | `gcr.io`                    |
| `cloudsql.image.repository`      | Repository for the GCE CloudSQL Proxy image                                                                                                                                             | `cloudsql-docker/gce-proxy` |
| `cloudsql.image.tag`             | Tag for the GCE CloudSQL Proxy image                                                                                                                                                    | `1.37.8`                    |
| `cloudsql.imagePullPolicy`       | Image Pull Policy to use for CloudSQL image                                                                                                                                             | `IfNotPresent`              |
| `cloudsql.instance`              | CloudSQL instance, eg: 'project:zone:instancename'                                                                                                                                      | `""`                        |
| `cloudsql.useSideCar`            | Run cloudsql proxy as a sidecar                                                                                                                                                         | `false`                     |
| `cloudsql.useExistingServiceAcc` | Use existing service account                                                                                                                                                            | `false`                     |
| `cloudsql.serviceAccSecretName`  |                                                                                                                                                                                         | `""`                        |
| `cloudsql.serviceAccJsonName`    |                                                                                                                                                                                         | `""`                        |
| `cloudsql.extraArgs`             | a list of extra arguments to be passed into the cloudsql container command. eg                                                                                                          | `[]`                        |

### Anchore UI Redis Parameters

| Name                                  | Description                                                                                      | Value                              |
| ------------------------------------- | ------------------------------------------------------------------------------------------------ | ---------------------------------- |
| `ui-redis.chartEnabled`               | Use the dependent chart for the UI Redis deployment                                              | `true`                             |
| `ui-redis.externalEndpoint`           | External Redis endpoint when not using Helm managed chart (eg redis://:<password>@hostname:6379) | `""`                               |
| `ui-redis.auth.password`              | Password used for connecting to Redis                                                            | `anchore-redis,123`                |
| `ui-redis.architecture`               | Redis deployment architecture                                                                    | `standalone`                       |
| `ui-redis.master.persistence.enabled` | enables persistence                                                                              | `false`                            |
| `ui-redis.image.registry`             | Specifies the image registry to use for this chart.                                              | `docker.io`                        |
| `ui-redis.image.repository`           | Specifies the image repository to use for this chart.                                            | `redis`                            |
| `ui-redis.image.tag`                  | Specifies the image to use for this chart.                                                       | `7.4.6`                            |
| `ui-redis.image.pullSecrets`          | Specifies the image pull secrets to use for this chart.                                          | `["anchore-enterprise-pullcreds"]` |

### Anchore Database Parameters

| Name                          | Description                                               | Value  |
| ----------------------------- | --------------------------------------------------------- | ------ |
| `postgresql.externalEndpoint` | External Postgresql hostname (eg. mypostgres.myserver.io) | `""`   |
| `postgresql.auth.username`    | Username used to connect to postgresql                    | `""`   |
| `postgresql.auth.password`    | Password used to connect to postgresql                    | `""`   |
| `postgresql.auth.database`    | Database name used when connecting to postgresql          | `""`   |
| `postgresql.port`             | Port used to connect to Postgresql                        | `5432` |

### Anchore Object Store and Analysis Archive Migration

| Name                                                         | Description                                                                                                      | Value                 |
| ------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------- | --------------------- |
| `osaaMigrationJob.enabled`                                   | Enable the Anchore Object Store and Analysis Archive migration job                                               | `false`               |
| `osaaMigrationJob.rbacCreate`                                | Create the ServiceAccount, Role and RoleBinding for the migration job's scale-down init container                | `true`                |
| `osaaMigrationJob.serviceAccountName`                        | Name of the service account for the migration job                                                                | `""`                  |
| `osaaMigrationJob.extraEnv`                                  | An array to add extra environment variables                                                                      | `[]`                  |
| `osaaMigrationJob.extraVolumes`                              | Define additional volumes for Anchore Object Store and Analysis Archive migration job                            | `[]`                  |
| `osaaMigrationJob.extraVolumeMounts`                         | Define additional volume mounts for Anchore Object Store and Analysis Archive migration job                      | `[]`                  |
| `osaaMigrationJob.initContainers`                            | Add custom initContainer containers to the Anchore Object Store and Analysis Archive migration job pods          | `[]`                  |
| `osaaMigrationJob.hostAliases`                               | Define custom /etc/hosts entries for Anchore Object Store and Analysis Archive migraction job pods               | `[]`                  |
| `osaaMigrationJob.resources`                                 | Resource requests and limits for Anchore Object Store and Analysis Archive migration job                         | `{}`                  |
| `osaaMigrationJob.labels`                                    | Labels for Anchore Object Store and Analysis Archive migration job                                               | `{}`                  |
| `osaaMigrationJob.annotations`                               | Annotation for Anchore Object Store and Analysis Archive migration job                                           | `{}`                  |
| `osaaMigrationJob.nodeSelector`                              | Node labels for Anchore Object Store and Analysis Archive migration job pod assignment                           | `{}`                  |
| `osaaMigrationJob.tolerations`                               | Tolerations for Anchore Object Store and Analysis Archive migration job pod assignment                           | `[]`                  |
| `osaaMigrationJob.affinity`                                  | Affinity for Anchore Object Store and Analysis Archive migration job pod assignment                              | `{}`                  |
| `osaaMigrationJob.topologySpreadConstraints`                 | Topology spread constraints for Anchore Object Store and Analysis Archive migration job pod assignment           | `[]`                  |
| `osaaMigrationJob.containerSecurityContext`                  | Security context for the Anchore Object Store and Analysis Archive migration job containers                      | `{}`                  |
| `osaaMigrationJob.analysisArchiveMigration.bucket`           | The name of the bucket to migrate                                                                                | `analysis_archive`    |
| `osaaMigrationJob.analysisArchiveMigration.run`              | Run the analysis_archive migration                                                                               | `false`               |
| `osaaMigrationJob.analysisArchiveMigration.mode`             | The mode for the analysis_archive migration. valid values are 'to_analysis_archive' and 'from_analysis_archive'. | `to_analysis_archive` |
| `osaaMigrationJob.analysisArchiveMigration.analysis_archive` | The configuration of the catalog.analysis_archive for the dest-config.yaml                                       | `{}`                  |
| `osaaMigrationJob.objectStoreMigration.run`                  | Run the object_store migration                                                                                   | `false`               |
| `osaaMigrationJob.objectStoreMigration.object_store`         | The configuration of the object_store for the dest-config.yaml                                                   | `{}`                  |
| `extraManifests`                                             | List of additional manifests to be included in the chart                                                         | `[]`                  |

### Optional Prometheus Monitoring for Anchore Enterprise

| Name                                                     | Description                                                                           | Value                                  |
| -------------------------------------------------------- | ------------------------------------------------------------------------------------- | -------------------------------------- |
| `prometheus.chartEnabled`                                | Enable Prometheus monitoring for Anchore Enterprise                                   | `false`                                |
| `prometheus.alertmanager.enabled`                        | Enable Alertmanager for alert management                                              | `false`                                |
| `prometheus.server.retention`                            | Data retention period for Prometheus                                                  | `14d`                                  |
| `prometheus.server.retentionSize`                        | Maximum storage size for Prometheus data                                              | `12GB`                                 |
| `prometheus.server.service.type`                         | Kubernetes service type for Prometheus                                                | `ClusterIP`                            |
| `prometheus.server.persistentVolume.enabled`             | Enable persistent storage for Prometheus                                              | `true`                                 |
| `prometheus.server.persistentVolume.size`                | Storage size for Prometheus persistent volume                                         | `40Gi`                                 |
| `prometheus.prometheus-node-exporter.enabled`            | Enable node-exporter for node metrics                                                 | `false`                                |
| `prometheus.kube-state-metrics.enabled`                  | Enable kube-state-metrics for cluster metrics                                         | `true`                                 |
| `prometheus.prometheus-pushgateway.enabled`              | Enable pushgateway for custom metrics                                                 | `false`                                |
| `prometheus.server.name`                                 | Name override for Prometheus server resources                                         | `internal-anchore-prometheus-server`   |
| `prometheus.server.configMapOverrideName`                | Name of an existing ConfigMap to override the default Prometheus server configuration | `anchore-enterprise-prometheus-config` |
| `prometheus.server.extraFlags`                           | Additional Prometheus server flags (list).                                            | `["web.enable-admin-api"]`             |
| `prometheus.prometheus-node-exporter.nameOverride`       | Base name for node-exporter resources (will be prefixed by release name)              | `enterprise-prometheus-node-exporter`  |
| `prometheus.prometheus-node-exporter.port`               | Container port where node-exporter exposes metrics                                    | `9120`                                 |
| `prometheus.prometheus-node-exporter.service.name`       | Service name for node-exporter                                                        | `enterprise-prometheus-node-exporter`  |
| `prometheus.prometheus-node-exporter.service.port`       | Service port for node-exporter                                                        | `9120`                                 |
| `prometheus.prometheus-node-exporter.service.targetPort` | Target port on the node-exporter pod the Service forwards to                          | `9120`                                 |

## Release Notes

For the latest updates and features in Anchore Enterprise, see the official [Release Notes](https://docs.anchore.com/current/docs/releasenotes/).

- **Major Chart Version Change (e.g., v0.1.2 -> v1.0.0)**: Signifies an incompatible breaking change that necessitates manual intervention, such as updates to your values file or data migrations.
- **Minor Chart Version Change (e.g., v0.1.2 -> v0.2.0)**: Indicates a significant change to the deployment that does not require manual intervention.
- **Patch Chart Version Change (e.g., v0.1.2 -> v0.1.3)**: Indicates a backwards-compatible bug fix or documentation update.

### v4.7.1

- The post-upgrade hook job now honors `upgradeJob.ttlSecondsAfterFinished`, matching the pre-upgrade hook job. The default is `-1` (do not delete the job automatically); set it to `0` to delete it immediately after completion. Also fixed the inline values comment that incorrectly described the default as `0`.

### v4.7.0

- Deploys Anchore Enterprise v6.4.0. See the [Release Notes](https://docs.anchore.com/current/docs/releasenotes/640/) for more information.
- Updates the values of the following to `"<ALLOW_API_CONFIGURATION>"`, so the chart no longer pins them and Anchore Enterprise supplies the default instead. Any changes to these values will still be respected (ie. if you changed it previously or going forward). Both were pinned at a value Anchore Enterprise has since changed, so an install that never set them will see a behaviour change on upgrade.
  - `anchoreConfig.analyzer.configFile.malware.clamav.max_scan_time`, from `1800000` (30 minutes) to platform managed -`7200000` (2 hours) as of 6.4.0
  - `anchoreConfig.catalog.cycle_timers.handle_deployment_metrics`, from `300` seconds to platform managed - `1800` seconds as of 6.4.0
- Fixed the object store / analysis archive migration job's `config.yaml` having drifted from `default_config.yaml`. `anchoreConfig.policy_engine.vulnerabilities.extended_support.rhel.versions` is also quoted now, matching `files/default_config.yaml`.

### v4.6.1

- Deploys Anchore Enterprise v6.3.3. See the [Release Notes](https://docs.anchore.com/current/docs/releasenotes/633/) for more information.

### v4.6.0

- Added `kubectlImage.shell`, so the upgrade and object storage migration jobs can use a kubectl image that has no shell. Set it to `""` for a distroless image such as `registry.k8s.io/kubectl`, or to `/bin/sh` for a slim image such as `alpine/kubectl`. The default is unchanged. See [The kubectl Image Used by Upgrades](#the-kubectl-image-used-by-upgrades) for what shell-free mode gives up.
- The scale-down script no longer uses `set -o pipefail`, so it runs under any `/bin/sh`. Behaviour is unchanged.

### v4.5.4

- Deploys Anchore Enterprise v6.3.2. See the [Release Notes](https://docs.anchore.com/current/docs/releasenotes/632/) for more information.

### v4.5.3

- Fixed the pre-upgrade upgrade job failing when `cloudsql.enabled` and `cloudsql.useSideCar` are both `true`. The Cloud SQL proxy now starts before the `wait-for-db` check, so the job can reach the database.

### v4.5.2

- Deploys Anchore Enterprise v6.3.1. See the [Release Notes](https://docs.anchore.com/current/docs/releasenotes/631/) for more information.

### v4.5.1

- Updates Anchore Enterprise UI to v6.3.1.

### v4.5.0

- Deploys Anchore Enterprise v6.3.0. See the [Release Notes](https://docs.anchore.com/current/docs/releasenotes/630/) for more information including upgrade duration expectations.
- Removed `anchoreConfig.catalog.cycle_timers.artifact_lifecycle_policy_tasks`, replaced by `anchoreConfig.domains.artifact_lifecycle.evaluation_cycle_seconds`.
- The chart now emits a pre-install / pre-upgrade sibling of the env-vars ConfigMap and mounts it into the hook pods. The main env-vars ConfigMap is a post-install resource, so hook pods previously started before it existed and resolved `${…}` placeholders in `config.yaml` to empty strings; the hook ConfigMap is rendered from the same shared helper, so hooks now resolve placeholders against the exact same values the long-running services use.

### v4.4.2

- Deploys Anchore Enterprise v6.2.2. See the [Release Notes](https://docs.anchore.com/current/docs/releasenotes/622/) for more information.

### v4.4.1

- Deploys Anchore Enterprise v6.2.1. See the [Release Notes](https://docs.anchore.com/current/docs/releasenotes/621/) for more information.

### v4.4.0

- Fixed the upgrade job and the object store / analysis archive migration job creating RBAC that did not apply to the service account the job pod actually ran as. When `upgradeJob.rbacCreate` or `osaaMigrationJob.rbacCreate` is `true` and a `serviceAccountName` is set, the chart now creates the ServiceAccount under that name and binds the Role to it. Previously the upgrade job bound its Role to a generated name the pod did not use, and the migration job skipped RBAC creation entirely — in both cases the job's scale-down step was denied, and because the step does not propagate `kubectl`'s exit code it still reported success while the upgrade or migration ran against services that were never scaled down.
- The scale-down step in the upgrade job and the migration job now fails the hook when it cannot scale the Anchore deployments down, instead of reporting success. Previously a denied `kubectl` call was counted as "no pods running", so the database upgrade or object store migration proceeded against services that were still running. A denied request now exits with `kubectl`'s exit code and the API error is shown in the job's log. When no deployments match the release, the step reports that and continues, so an upgrade that is recreating deleted deployments is not blocked. Waiting for pods to drain remains unbounded so that large deployments are not cut short.
- When the upgrade job and the migration job are both creating RBAC for the same `serviceAccountName`, the ServiceAccount is now emitted once instead of twice. Both Roles and RoleBindings are still created, so the shared account holds the union of the permissions.
- Clarified `upgradeJob.rbacCreate`, `upgradeJob.serviceAccountName`, `osaaMigrationJob.rbacCreate`, and `osaaMigrationJob.serviceAccountName`. With `rbacCreate: true` the chart creates and owns the ServiceAccount, Role, and RoleBinding, and `serviceAccountName` names the ServiceAccount it creates. With `rbacCreate: false` the chart creates nothing and the account the job runs as is assumed to already carry the required permissions.

> :exclamation: If you set `upgradeJob.serviceAccountName` or `osaaMigrationJob.serviceAccountName` while the matching `rbacCreate` is `true`, and that ServiceAccount is managed outside this chart (for example an IRSA account created by eksctl or Terraform), set `rbacCreate: false` before upgrading. These are Helm hook resources and are deleted and recreated on every upgrade, so the chart would replace your ServiceAccount with one that does not carry your annotations. With `rbacCreate: false` the chart leaves it alone and assumes it already has permission to get/list/watch/update/patch deployments, patch deployments/scale, and get/list/watch pods.

### v4.3.0

**Image values are now dicts, and the registry can be set once for the whole chart.**

- Adds `global.imageRegistryHost`. Every image value that states no registry of its own takes one from it, so mirroring the Anchore images is a single setting. See [Using a Private Registry](#using-a-private-registry).
- `image`, `ui.image`, `kubectlImage`, `cloudsql.image` and `scratchVolume.fixerInitContainerImage` are now `registry` / `repository` / `tag` or `digest` rather than reference strings. Setting `registry` on one image points just that image at a different registry without pinning its version, so chart upgrades keep moving tags and digests. A complete reference string is still accepted and is used as written, so existing values files continue to work.
- `cloudsql.image` ships `registry: gcr.io` because it is not a Docker Hub image, so it is exempt from the global until pointed at a mirror deliberately.
- **When an image sets both `tag` and `digest`, the tag is now used.** This matches what the chart has always documented. It is also what makes `image.tag` select a version: Helm merges a user-supplied tag into the shipped default rather than replacing it, so under the previous digest-first behaviour setting a tag silently deployed the pinned digest instead.
- `scratchVolume.fixerInitContainerImage` now defaults to `library/alpine` at tag `3.21` rather than the untagged `alpine`. The implicit `library` namespace is a Docker Hub client convenience that does not resolve through a mirror, and the image was previously floating on `latest`.
- Overriding a **nested** image value with a reference string (`ui.image`, `cloudsql.image`, `scratchVolume.fixerInitContainerImage`) makes Helm print `cannot overwrite table with non table` on every render. **The string is still used** — the message means Helm kept your scalar instead of the default's parts, not that your setting was discarded. Top-level values (`image`, `kubectlImage`) do not warn. Set `registry` / `tag` instead of a full reference to avoid it.
- Rendered image references now always include the registry host, so `anchore/enterprise:v6.2.0` renders as `docker.io/anchore/enterprise:v6.2.0`. This resolves to the same image and is a no-op for pulls, but it changes the pod spec, so an upgrade will show a diff and roll the pods.

No values changes are required to upgrade.

### v4.2.0

- Deploys Anchore Enterprise v6.2.0. See the [Release Notes](https://docs.anchore.com/current/docs/releasenotes/620/) for more information.
- Removed `anchoreConfig.catalog.sbom_vuln_scan` (`auto_scale`, `batch_size`, `pool_size`). SBOM vulnerability scan configuration was removed in Anchore Enterprise v6.2.0.
- Removed the `anchoreConfig.catalog.cycle_timers.sbom_vuln_scan_watcher` and `anchoreConfig.catalog.cycle_timers.sbom_vuln_scan_refresh_watcher` cycle timers.
- Added `anchoreConfig.analyzer.configFile.golang.capture_symbols` to configure Go binary symbol capture during analysis. Defaults to `null` (unset).

> :exclamation: If your values file sets any of the removed `sbom_vuln_scan` values above, `helm install`/`upgrade` will fail with a message naming each one. Remove them before upgrading.

### v4.1.4

- Update upgrade job db connection logic check to use exit code instead of checking stderr

### v4.1.3

- Added `anchoreConfig.ui.log_format` to configure the rendering of the UI application log output (`text` or `json`).

### v4.1.2

- Deploys Anchore Enterprise v6.2.0. See the [Release Notes](https://docs.anchore.com/current/docs/releasenotes/611/) for more information.

### v4.1.1

> :exclamation: **Major breaking upgrade from the 3.x chart series.** This is the first 4.x chart release that supports upgrading from the 3.x charts (Anchore Enterprise 5.x → 6.x). Review the breaking changes below and update your values file **before** upgrading. The chart validates your values on `helm install`/`upgrade` and template-fails with a single message listing **every** offending value and its replacement, so you can fix them all in one pass.

- Deploys Anchore Enterprise v6.1.0. See the [Release Notes](https://docs.anchore.com/current/docs/releasenotes/610/) for more information.

#### Breaking changes (3.x → 4.x)

| Area | What changed | Action required |
| --- | --- | --- |
| Database | The bundled Bitnami PostgreSQL subchart was removed. Anchore Enterprise 6.x requires **PostgreSQL 17+ with the `pg_cron` extension**. | Provide your own database via `postgresql.externalEndpoint` + `postgresql.auth.*` (or existing secrets). See [External Database Requirements](#external-database-requirements). |
| Database | `postgresql.chartEnabled` removed. | Remove it and configure an external endpoint (above). |
| Internal TLS | `anchoreConfig.internalServicesSSL` removed. | Configure via `anchoreConfig.server` (root) or per-service `anchoreConfig.<service>.server` using `ssl_enable`, `ssl_cert`, `ssl_chain`, `ssl_key`. |
| External endpoints | The nested `anchoreConfig.<service>.external` object (e.g. `apiext.external`) was removed. | Use the flat `external_hostname`, `external_port`, and `external_tls` fields on the service. |
| Authentication | `anchoreConfig.user_authentication.oauth.enabled` removed. | Remove it — OAuth/token authentication is always enabled. |
| Authentication | `anchoreConfig.user_authentication.hashed_passwords` removed. | Remove it. |
| Webhooks | `anchoreConfig.webhooks` removed. | Remove it. |
| Jobs | `upgradeJob.kubectlImage` and `osaaMigrationJob.kubectlImage` removed. | Use the top-level `kubectlImage`. |
| Engine migration | `startMigrationPod`, `migrationPodImage`, and `migrationAnchoreEngineSecretName` removed. | Remove them — the anchore-engine → Anchore Enterprise database migration pod no longer exists. |
| Analyzer | `anchoreConfig.analyzer.configFile.retrieve_files` renamed. | Use `anchoreConfig.analyzer.configFile.file_contents`. |
| Runtime inventory | `anchoreConfig.catalog.runtime_inventory.image_ttl_days: -1` is no longer valid. | Set `inventory_ttl_days` to a value > 1 and use `inventory_ingest_overwrite: true`. |
| Config via `extraEnv` | Many `ANCHORE_*` settings can no longer be supplied through `extraEnv` (global or per-service). | Set them directly in the values file. The failure message names each offending env var and the exact values path to use. |

> :bulb: The authoritative, always-current list of guarded breaking changes is the `enterprise.deprecationChecks` helper in [`templates/_helpers.tpl`](templates/_helpers.tpl). To surface everything you need to change, run a `helm template`/`helm install --dry-run` against a copy of your existing values file and read the aggregated error.

### v4.0.x

> :exclamation: **New installs only.** Chart v4.0.x (Anchore Enterprise v6.0.x) does not support upgrading from any previous version. Upgrading from the 3.x chart series is supported starting in chart **v4.1.0**.

  #### V4.0.0
  - Deploys Anchore Enterprise v6.0.0. See the [Release Notes](https://docs.anchore.com/current/docs/releasenotes/600/) for more information.
  #### V4.0.1
  - Deploys Anchore Enterprise v6.0.1. See the [Release Notes](https://docs.anchore.com/current/docs/releasenotes/601/) for more information.

### V3.25.x
#### V3.25.0
- Supports using secrets for access/secret keys in object store configs
#### V3.25.1
- Deploys Anchore Enterprise v5.27.1. See the [Release Notes](https://docs.anchore.com/current/docs/releasenotes/5271/) for more information.
#### V3.25.2
- Deploys Anchore Enterprise v5.27.2. See the [Release Notes](https://docs.anchore.com/current/docs/releasenotes/5272/) for more information.

### v3.24.x
  #### V3.24.0
    - Deploys Anchore Enterprise v5.27.0. See the [Release Notes](https://docs.anchore.com/current/docs/releasenotes/5270/) for more information.

### V3.24.x
#### V3.24.0
- Deploys Anchore Enterprise v5.27.0. See the [Release Notes](https://docs.anchore.com/current/docs/releasenotes/5270/) for more information.

### V3.23.x
#### V3.23.0
- Deploys Anchore Enterprise v5.26.0. See the [Release Notes](https://docs.anchore.com/current/docs/releasenotes/5260/) for more information.
- Defaults for cpe search now set by Anchore Enterprise service

### V3.22.x
#### V3.22.0
- Release note updates
- NOTES.txt notice to update anchorectl on upgrades
- update reference links in values.yaml
- update resource comments in values.yaml
- adding appProtocol to services
- adding optional serviceAccount creation
#### V3.22.1
- Deploys Anchore Enterprise v5.25.2. See the [Release Notes](https://docs.anchore.com/current/docs/releasenotes/5252/) for more information.

### V3.21.x
#### V3.21.0
- Deploys Anchore Enterprise v5.25.0. See the [Release Notes](https://docs.anchore.com/current/docs/releasenotes/5250/) for more information.
#### V3.21.1
- Added ability to add extended configs to services via `extendedConfig`. Bumped admission controller, k8s-inventory, and ecs-inventory versions. Added unit tests.
#### V3.21.3
- Deploys Anchore Enterprise v5.25.1. See the [Release Notes](https://docs.anchore.com/current/docs/releasenotes/5251/) for more information.
- Cleaned up GitHub Action workflows.

### V3.20.x
#### V3.20.0
- Deploys Anchore Enterprise v5.24.0. See the [Release Notes](https://docs.anchore.com/current/docs/releasenotes/5240/) for more information.
- Makes listen address configurable. Still defaults to 0.0.0.0 if not overriden.
- Added URI encoding by default ANCHORE_APPDB_URI and ANCHORE_REDIS_URI in ui_secrets.yaml
#### V3.20.1
- Updated appVersion to v5.24.0 and bumped integrations chart versions.
#### V3.20.2
- Adds support for specifying hostAliases
#### V3.20.3
- Deploys Anchore Enterprise v5.24.1. See the [Release Notes](https://docs.anchore.com/current/docs/releasenotes/5241/) for more information.
#### V3.20.4
- Deploys Anchore Enterprise v5.24.2. See the [Release Notes](https://docs.anchore.com/current/docs/releasenotes/5242/) for more information.
#### V3.20.5
- Added missing `scratchVolume` include to deployment templates that were missing it.

### V3.19.x
#### V3.19.0
- Adds an optional Prometheus monitoring setup to Anchore Enterprise for future internal monitoring and support
#### V3.19.1
- Adds component level containerSecurityContext. If set at both the toplevel and component level, the component level containerSecurityContext definition will be honored
#### V3.19.2
- Updated smoketest URL to use dynamic variables.

### V3.18.x
#### V3.18.0
- Adds support for specifying custom init containers in deployments and jobs

### V3.17.x
#### V3.17.0
- Deploys Anchore Enterprise v5.23.0. See the [Release Notes](https://docs.anchore.com/current/docs/releasenotes/5230/) for more information.
#### V3.17.1
- Added `initialDelaySeconds` for readiness probes.
#### V3.17.2
- Fixed `initialDelaySeconds` for readiness probe on UI deployment.

### V3.16.x
#### V3.16.0
- Deploys Anchore Enterprise v5.22.0. See the [Release Notes](https://docs.anchore.com/current/docs/releasenotes/5220/) for more information.
- Changes the defaults of the following for new installations only (If upgrading and the value was not overridden, the old defaults will be saved in the database during the upgrade migration. If overridden, the overridden value will still be respected)
  - anchoreConfig.reports_worker.enable_data_egress: false -> true
  - anchoreConfig.reports_worker.data_egress_window: 0 -> 30
- Changes the key of the following. This was a bug in the chart and any set value was not getting respected due to being under the wrong key so this doesnt break any existing deployments
  - anchoreConfig.policy_engine.nvd_fallback_to_secondary_cvss -> anchoreConfig.policy_engine.vulnerabilities.nvd_fallback_to_secondary_cvss
#### V3.16.1
- Adds anchoreConfig.database.dbConnectArgs to override db_connect_args
#### V3.16.2
- Adds analyzer service and exposes extraVolume/extraVolumeMounts to the analyzer and upgradeJob in the values.yaml
#### V3.16.3
- Bumped Kubernetes version compatibility to 1.34.x.

### V3.15.x
#### V3.15.0
- Deploys Anchore Enterprise v5.21.0. See the [Release Notes](https://docs.anchore.com/current/docs/releasenotes/5210/) for more information.
#### V3.15.1
- Updates the redis image from docker.io/bitnamilegacy/redis:7.0.12-debian-11-r0 to docker.io/redis:7.4.6 to address https://redis.io/blog/security-advisory-cve-2025-49844/

### V3.14.x

#### V3.14.0
- Changes the following images from using the bitnami repo to bitnamilegacy:
  - postgresql
  - redis
  - kubectl
#### V3.14.1
- Deploys Anchore Enterprise v5.20.2. See the [Release Notes](https://docs.anchore.com/current/docs/releasenotes/5202/) for more information.

#### V3.14.2
- Added templating for audit resource URIs to allow specifying additional URIs via `anchoreConfig.audit.additionalResourceURIs`.

### V3.13.x

- Deploys Anchore Enterprise v5.20.x.
#### V3.13.0
- Deploys Anchore Enterprise v5.20.1. See the [Release Notes](https://docs.anchore.com/current/docs/releasenotes/5201/) for more information.
- :warning: **WARNING:** Upcoming values file changes necessary:
- **Starting August 28th, 2025, the Bitnami public catalog will undergo changes that will remove the current images used in the upgrade job, object storage/analysis archive migration job, and the dependent helm chart for redis. The following values will need to be changed to use Bitnami's legacy image repo - which will not receive any further updates post August 28th, 2025. This is a temporary workaround while we review options on how to proceed with these dependencies:**
  - `ui-redis.image.repository`
  - `kubectlImage`
  - `upgradeJob.kubectlImage`
  - `osaaMigrationJob.kubectlImage`

  ```yaml
  ui-redis:
    image:
      registry: docker.io
      repository: bitnamilegacy/redis
      tag: 7.0.12-debian-11-r0
      pullSecrets:
        - anchore-enterprise-pullcreds
  kubectlImage: bitnamilegacy/kubectl:1.30
  upgradeJob:
    kubectlImage: bitnamilegacy/kubectl:1.30
  osaaMigrationJob:
    kubectlImage: bitnamilegacy/kubectl:1.30
  ```

### V3.12.x

- Deploys Anchore Enterprise v5.19.x.
#### V3.12.5
- Deploys Anchore Enterprise v5.19.4. See the [Release Notes](https://docs.anchore.com/current/docs/release_notes/enterprise/5194/) for more information.

#### V3.12.4
- Deploys Anchore Enterprise v5.19.3. See the [Release Notes](https://docs.anchore.com/current/docs/release_notes/enterprise/5193/) for more information.

#### V3.12.3
- Deploys Anchore Enterprise UI v5.19.1. See the [Release Notes](https://docs.anchore.com/current/docs/release_notes/enterprise/5191/) for more information.

#### V3.12.2
- Deploys Anchore Enterprise v5.19.2. See the [Release Notes](https://docs.anchore.com/current/docs/releasenotes/5192/) for more information.

#### V3.12.1
- Add cloudsql.useSideCar true/false (false by default) which allows running cloudsql proxy as a sidecar. When not run as a sidecar upgrade/migration jobs continue running indefinitely since the cloudsql proxy never exists. If using cloudsql (cloudsql.enabled true) and Kubernetes v1.29 or later it is suggested to set cloudsql.useSideCar true.

#### V3.12.0
- Allows for manual configuration of pod DNS numdots to reduce the frequency of DNS queries in cluster. Defaults to 2.
- Increased analysis & malware scanning timeout configuration.
- Deploys Anchore Enterprise v5.19.1. See the [Release Notes](https://docs.anchore.com/current/docs/releasenotes/5191/) for more information.

### V3.11.x

- Deploys Anchore Enterprise v5.19.0. See the [Release Notes](https://docs.anchore.com/current/docs/releasenotes/5190/) for more information.
- Adds a mechanism for adding arbitrary manifests to the helm chart so users can include all resources for the deployment within their helm values file

### V3.10.x

- Deploys Anchore Enterprise v5.18.x. See the [Release Notes](https://docs.anchore.com/current/docs/releasenotes/5180/) for more information.

### V3.9.x

- Updates image specification for Enterprise, Enterprise UI, and subsequent jobs (upgrade / osaa migration) and accepts a full pullstring (default), or the following dict (only one of tag or digest should be used, will default to digest if both are specified):
  - enterprise image:

    ```yaml
      image: docker.io/anchore/enterprise:v5.17.1
        # registry: docker.io
        # repository: anchore/enterprise
        # tag: "v5.17.1"
        # digest: sha256:abcdef123456
    ```

  - ui image:

    ```yaml
      ui:
        image: docker.io/anchore/enterprise-ui:v5.17.0
          # registry: docker.io
          # repository: anchore/enterprise-ui
          # tag: "v5.17.0"
          # digest: sha256:abcdef123456
    ```

- .Values.osaaMigrationJob.kubectlImage should now be specified under .Values.common.kubectlImage and accepts a full pullstring (default), or the following dict (only one of tag or digest should be used, will default to digest if both are specified):

  ```yaml
    kubectlImage:
      registry: docker.io
      repository: bitnami/kubectl
      tag: "1.30"
      digest:
  ```

### V3.8.x

- Changes ANCHORE_POLICY_ENGINE_ENABLE_PACKAGE_DB_LOAD configmap envvar from True to False for new installations of Anchore. If updating from an existing installation, the value will come from the existing configmap value. This value was changed because if set to True, Anchore will load file digest info for every installed package into a database table which can have an impact on the system performance. Most users will not need this by default.

### V3.7.x

- Deploys Anchore Enterprise v5.17.x. See the [Release Notes](https://docs.anchore.com/current/docs/releasenotes/5170/) for more information.

### V3.6.x

- Deploys Anchore Enterprise v5.16.x. See the [Release Notes](https://docs.anchore.com/current/docs/releasenotes/5160/) for more information.

### V3.5.x

- Deploys Anchore Enterprise v5.15.x. See the [Release Notes](https://docs.anchore.com/current/docs/releasenotes/5150/) for more information.

### V3.4.x

- Deploys Anchore Enterprise v5.14.x. See the [Release Notes](https://docs.anchore.com/current/docs/releasenotes/5140/) for more information.

### V3.3.x

- Deploys Anchore Enterprise v5.13.x. See the [Release Notes](https://docs.anchore.com/current/docs/releasenotes/5130/) for more information.
- Updates the malware scanning internal timeout from 2 minutes to 30 minutes for each 2 gig chunck

### V3.2.x

- Deploys Anchore Enterprise v5.12.x. See the [Release Notes](https://docs.anchore.com/current/docs/releasenotes/5120/) for more information.
- Updates the bitnami/kubectl image to 1.30 to address critical vulnerabilities present in bitnami/kubectl:1.27
- Updates the values of the following to "<ALLOW_API_CONFIGURATION>" to allow updating their respective configurations through the UI in the future. Any changes to these values will still be respected (ie. if you changed it previously or going forward). If a value was never set, it will still default to the previous default value, but the default value is now handled in the application itself.
  - `anchoreConfig.log_level`
  - `anchoreConfig.analyzer.configFile.malware.clamav.enabled`

### V3.1.x

- Deploys Anchore Enterprise v5.11.x. See the [Release Notes](https://docs.anchore.com/current/docs/releasenotes/5110/) for more information.

### V3.0.x

- Deploys Anchore Enterprise v5.10.x. See the [Release Notes](https://docs.anchore.com/current/docs/releasenotes/5100/) for more information.
- Feeds service has been removed as a dependency to the enterprise chart. Instead, Anchore will use Anchore's hosted Data Service.
  - If you had any ingress pointing to the feeds service api, that is no longer necessary as it doesn't exist anymore.
  - A new anchore component (deployment/service) called `datasyncer` has been added to sync with the Anchore hosted Data Service.
- :warning: **WARNING:** Values file changes necessary:
  - **The following values will have to be set manually in your values file**:
    - `anchoreConfig.policy_engine.vulnerabilities.matching.exclude.providers`
    - `anchoreConfig.policy_engine.vulnerabilities.matching.exclude.package_types`
  - If you don't want to exclude any providers or package types, you can set them to an empty list. eg:

    ```yaml
      anchoreConfig:
        policy_engine:
          vulnerabilities:
            matching:
              exclude:
                providers: []
                package_types: []
    ```

  - If you had any drivers disabled in your feeds deployment, you will have to exclude them. eg:

    ```yaml
      anchoreConfig:
        policy_engine:
          vulnerabilities:
            matching:
              exclude:
                providers: ['nvd', 'github']
                package_types: ['rpm']
    ```

    Refer to the [Anchore docs](https://docs.anchore.com/current/docs/configuration/feeds/feed_configuration/) for the available providers and package_types.
- The following values were added to the values file to handle the creation or reuse of pull creds and Anchore license secrets:
  - `useExistingLicenseSecret`: defaults to `true` to be backwards compatible with existing deployments. If you are doing a new deployment, you can either set the `license` field for the secret to be created for you or you can create the secret out of band from helm.
  - `useExistingPullCredSecret`: defaults to `true` to be backwards compatible with existing deployments. If you are doing a new deployment, you can either set the `imageCredentials` fields for a secret to be created for you or create the secret out of band from helm.

### V2.10.x

- Deploys Anchore Enterprise v5.9.x. See the [Release Notes](https://docs.anchore.com/current/docs/releasenotes/590/) for more information.

### V2.9.x

- Deploys Anchore Enterprise v5.8.x. See the [Release Notes](https://docs.anchore.com/current/docs/releasenotes/580/) for more information.
- **Helm upgrade SLO improvements:**
  - Deployments will only be scaled down when database upgrades are required, as determined by a major/minor version change of the appVersion in Chart.yaml.
  - Deployments will no longer be scaled down for Anchore Enterprise or Kubernetes resource  configuration changes.
- Adds a domainSuffix to the service name for all services' ANCHORE_ENDPOINT_HOSTNAME. *If using proxies, you will need to update it from the service name to the fqdn. eg. anchore-enterprise-api -> anchore-enterprise-api.mynamespace.svc.cluster.local*

### V2.8.x

- Deploys Anchore Enterprise v5.7.x. See the [Release Notes](https://docs.anchore.com/current/docs/releasenotes/570/) for more information.

### V2.7.x

- Deploys Anchore Enterprise v5.6.x. See the [Release Notes](https://docs.anchore.com/current/docs/releasenotes/560/) for more information.

### V2.6.x

- Deploys Anchore Enterprise v5.5.x. See the [Release Notes](https://docs.anchore.com/current/docs/releasenotes/550/) for more information.
- Adds support for service specific annotations.
- Adds a configurable job for object/analysis store backend migration.

### V2.5.x

- Deploys Anchore Enterprise v5.4.x. See the [Release Notes](https://docs.anchore.com/current/docs/releasenotes/540/) for more information.
- Anchore Enterprise v5.4.0 introduces changes to how RBAC is managed. The chart has been updated to reflect these changes, no action is required.
  - The rbac-manager and rbac-authorizer components are no longer necessary and have been removed from the chart.
  - The `rbacManager` and `rbacAuthorizer` sections of the values file have been removed.

### V2.4.x

- Deploys Anchore Enterprise v5.3.x. See the [Release Notes](https://docs.anchore.com/current/docs/releasenotes/530/) for more information.
- Bump kubeVersion requirement to allow deployment on Kubernetes v1.29.x clusters.

### V2.3.0

- Deploys Anchore Enterprise v5.2.0. See the [Release Notes](https://docs.anchore.com/current/docs/releasenotes/520/) for more information.
- The reports pod has been split out of the API deployment and is now a separate deployment. A new deployment called `reports_worker` has been added. This allows for more granular control over the resources allocated to the reports and reports_worker services.
  - :warning: **WARNING:** Values file changes necessary:
    - If you are using a custom port for the reports service, previously set with `api.service.reportsPort`, you will need to update your values file to use `reports.service.port` instead.
    - Component specific configurations such as resources (as well as annotations, labels, extraEnv, etc) were previously set for both reports pods found in the `reports_deployment` and `api_deployment` using the `reports.resources` section of the values file. These have been split into separate deployments and the resources are now set in the `reports.resources` and `reports_worker.resources` sections of the values file. If you are using custom resources, you will need to update your values file to reflect this change.
- The reports service is now an internal service and the GraphQLAPI/ReportsAPI is served to users by the API service and routed internally in the deployment as needed. This version of the chart removed deprecated ingress configurations to accommodate this change. Update your values file to remove all references to the `reports` service in the `ingress` section.

### V2.2.0

- The following keys were changed:
    1. anchoreConfig.user_authentication.oauth.allow_api_keys_for_saml_users -> anchoreConfig.user_authentication.allow_api_keys_for_saml_users
    2. anchoreConfig.user_authentication.oauth.max_api_key_age_days -> anchoreConfig.user_authentication.max_api_key_age_days
    3. anchoreConfig.user_authentication.oauth.max_api_keys_per_user -> anchoreConfig.user_authentication.max_api_keys_per_user

### V2.1.0

- Deploys Anchore Enterprise v5.1.0. See the [Release Notes](https://docs.anchore.com/current/docs/releasenotes/510/) for more information.
- The Redis client utilized by the UI has been updated and no longer requires a username to be specified in the URI. The chart configuration has been updated to reflect this change. If you are using secrets generated by the chart, no action is required.

  - :warning: **WARNING:** If you are using existing secrets, you will need to update your ANCHORE_REDIS_URI environment variable to remove the `nouser` username. The UI will not function without this change. For example:

    ```yaml
    ANCHORE_REDIS_URI: redis://:anchore-redis,123@anchore-ui-redis:6379
    ```

### V2.0.0

- Deploys Anchore Enterprise v5.0.0
- Anchore Enterprise v5.0.0 introduces a breaking change to the API endpoints, and requires updating any external integrations to use the new endpoints. See the [Migration Guide](https://docs.anchore.com/current/docs/deployment/upgrade/5.0/) for more information.
- The following values were removed as only the `v2` API is supported in Anchore Enterprise 5.0.0:
  - `api.service.apiVersion`
  - `notifications.service.apiVersion`
  - `reports.service.apiVersion`
  - `rbacManager.service.apiVersion`
  - `feeds.service.apiVersion`

### V1.0.0

- This is a stable release of the Anchore Enterprise Helm chart and is recommended for production deployments.
- Deploys Anchore Enterprise v4.9.3.
- This version of the chart is required for the migration from the anchore-engine chart, and is a pre-requisite for Anchore Enterprise 5.0.

### V0.x.x

- This is a pre-release version of the Anchore Enterprise Helm chart and is not recommended for production deployments.
