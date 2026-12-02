# Anchore Admission Controller

> **Note: this integration requires a valid license or subscription entitlement from Anchore**

This chart deploys an admission controller for kubernetes that makes admission decisions based on policy-based evaluation of image content.

The controller's code is at: https://github.com/anchore/kubernetes-admission-controller , with more details on the implementation and config there.

This chart is a simple wrapper to wire up credentials, configuration, and setup rbac, tls, and api service config for the controller.


## Running the chart

1. The chart does not deploy an anchore engine service, if you don't already have anchore running, you can use the anchore chart
to deploy one with:

```
helm install --name anchore stable/anchore-engine
```

Setup of policies and users is covered in the anchore documentation, for this readme we'll use admin user credentials, but it
is *strongly* suggested that you use a non-admin user for the controller credential.

1. Create a secret for the anchore credentials that the controller will use to make api calls to Anchore. This must be done out-of-band of the chart creation and should be in the
same namespace you will deploy the chart to. The file must be a json file with the format:

```
{
  "users": [
    { "username": "user1", "password": "password"},
    { "uesrname": "user2", "password": "password2"},
    ...
  ]
}
```

The file *must* be named `credentials.json` in the secret so that it mounts properly in the pod.

Not all users in the anchore engine need to be specified, only those that will be referenced in the controller configuration.

To create the secret:

```
kubectl create secret generic anchore-credentials --from-file=credentials.json
```

Next, create a _values.yaml_ for the chart with a minimum set of keys:
```
existingCredentialsSecret: anchore-credentials
anchoreEndpoint: <anchore service endpoint for external api>
policySelectors:
  - Selector:
      ResourceType: "image"
      SelectorKeyRegex: ".*"
      SelectorValueRegex: ".*"
    PolicyReference:
      Username: "admin"
      # This is the default bundle id in anchore engine
      PolicyBundleId: "2c53a13c-1765-11e8-82ef-23527761d060"
    # Mode is one of: "policy", "analysis", or "breakglass". policy=>require policy pass, analysis=>require image analyzed, breakglass=>do nothing
    Mode: breakglass
```

Finally install the chart with:
```
helm install --name <release name> --repo https://charts.anchore.io/stable anchore-admission-controller -f <path to values.yaml>
```

If you need to delete and re-install the chart, you will find the [cleanup script](files/cleanup.sh) useful.
It will remove kubernetes objects which are not removed by a helm delete. Pass the release name as an argument.
Without it, a re-install into the same namespace reuses the TLS certificate and APIService left behind, as long as they are still valid.

Only one release of this chart can run per cluster: the `v1beta1.admission.anchore.io` APIService it registers is cluster-scoped.
If another release is still installed (its Service still exists, even if it is currently unhealthy), the install fails with a message telling you to uninstall that release or run
`kubectl delete apiservice v1beta1.admission.anchore.io`.

If an install or upgrade fails in the `pre-install`/`pre-upgrade` hook, the reason is in the init-ca Job's log: `kubectl logs job/<release name>-init-ca -n <namespace>`.

## Image Registry

The chart's image is a set of parts rather than one string:

```yaml
image:
  registry: ""            # empty -> taken from global.imageRegistryHost
  repository: anchore/kubernetes-admission-controller
  tag: "vX.Y.Z"
```

The registry is chosen from three levels, most specific first:

| Level | Where | Wins over |
| --- | --- | --- |
| 1. Per-image `registry` | `image.registry`, `initCa.image.registry` | everything below |
| 2. `global.imageRegistryHost` | one value for the whole chart | the chart defaults |
| 3. Chart default | `docker.io` | — |

Stated as one rule:

> **An image value that states no registry of its own takes one from `global.imageRegistryHost`. An image value that does state one keeps it.**

To mirror the image, set the global once:

```yaml
global:
  imageRegistryHost: harbor.example.com
```

Only the registry comes from the global — the repository and tag stay with the chart, so chart upgrades keep moving the version. `global.imageRegistryHost` may include a path, eg. `harbor.example.com/anchore`.

To pull one image from a different registry than the rest — for example when the Anchore image and the third-party `cfssl` image live in different proxy-cache projects — set that image's `registry`:

```yaml
global:
  imageRegistryHost: harbor.example.com/anchore
initCa:
  image:
    registry: harbor.example.com/dockerhub
```

An image value may also be given as a complete reference string (`image: myregistry.example.com/anchore/kubernetes-admission-controller:vX.Y.Z`), which is used as written. A string that states no registry host takes one from the global like any other value.

Overriding a **nested** image value with a reference string — ``initCa.image`` — makes Helm print a warning:

```
coalesce.go:298: warning: cannot overwrite table with non table for ...
```

The string is still used; Helm is noting that it replaced the default's parts wholesale. Top-level values (`image`) do not warn. Writing the dict form instead avoids it:

```yaml
initCa:
  image:
    registry: myregistry.example.com
    repository: cfssl/cfssl
    tag: "v1.6.5"
```

Note that the chart attaches a single image pull secret, so images split across registries need credentials that can read all of them.


## Chart Configuration

| Key | Expected Type | Default Value | Description |
|---|---|---|---|
|replicaCount | int | 1 | replicas, should generally only need one
|---|---|---|---|
|logVerbosity | int | 6 | log verbosity of controller, 1 = error, 2 warn, 3 debug....
|---|---|---|---|
|global.imageRegistryHost | str | docker.io | Registry host used by every image value in this chart that does not set its own. Only the registry is taken from here, so the repository and tag stay with the chart
|---|---|---|---|
|image.registry | str | "" | Registry for the controller image. Empty means take it from global.imageRegistryHost; set it to pull this image from a different registry
|---|---|---|---|
|image.repository | str | anchore/kubernetes-admission-controller | Repository for the controller image
|---|---|---|---|
|image.tag | str | release tag | Tag for the controller image
|---|---|---|---|
|initCa.image.registry | str | "" | Registry for the init-ca image. Empty means take it from global.imageRegistryHost
|---|---|---|---|
|initCa.image.repository | str | cfssl/cfssl | Repository for the init-ca image
|---|---|---|---|
|initCa.image.tag | str | v1.6.5 | Tag for the init-ca image
|---|---|---|---|
|imagePullPolicy | str | IfNotPresent | Standard k8s pull policy setting
|---|---|---|---|
|imagePullSecrets | array | [] | Image pull secrets
|---|---|---|---|
|service.name | str | anchoreadmissioncontroller | Name for the svc instance
|---|---|---|---|
|service.type | str | ClusterIp | Type to use for k8s service definition
|---|---|---|---|
|service.internalPort | int | 443 | Port the pod listens on
|---|---|---|---|
|service.externalPort | int | 443 | Port to expose to service clients
|---|---|---|---|
|apiService.group | str | admission.anchore.io | Service group implemented by the service image (must match that presented by controller)
|---|---|---|---|
|apiService.version | str | v1beta1 | api service version, should not need to be updated
|---|---|---|---|
|apiService.webhook.annotations | object | {} | Annotations for the ValidatingWebhookConfiguration. To have cert-manager inject the caBundle, set `cert-manager.io/inject-apiserver-ca: "true"` and leave `apiService.webhook.caBundle` unset (the webhook is served through the kube-apiserver, so it needs the apiserver's CA)
|---|---|---|---|
|credentialSecret | str | null | Name of the secret to use for credentials
|---|---|---|---|
|anchoreEndpoint | str | "" | Anchore URL to use for api access
|---|---|---|---|
|policySelectors | array | default catch-all | Selector rules, see the project github page for detail on format and options.
|---|---|---|---|
|requestAnalysis | boolean | true | Ask anchore to analyze an image that isn't already analyzed
|---|---|---|---|
|initCa.image | str | cfssl/cfssl:latest | Tag including registry and repository for the initCa image
|---|---|---|---|
|initCa.extraEnv | array | [] | Define custom environment variables to pass to init-ca pod |
|---|---|---|---|
|initCa.rotateOnUpgrade | bool | false | Opt-in: when true, the init-ca Job also runs on `helm upgrade` and automatically regenerates the self-signed CA + leaf before they expire. Default false keeps upgrade behavior as before 0.10.0: the init-ca Job does not run on upgrade. See the v0.10.0 release notes for details.
|---|---|---|---|
|initCa.caDays | int | 3650 | Validity (days) of the self-signed CA that signs the webhook serving cert. The CA cert is written into the APIService caBundle; once it expires, API discovery for `admission.anchore.io` fails. Default 10 years. Applied on install, and on upgrade only when `rotateOnUpgrade` is true and the hook decides to regenerate.
|---|---|---|---|
|initCa.certDays | int | 3650 | Validity (days) of the serving leaf cert signed by the CA above. Should not exceed `caDays` — the leaf is useless once its CA expires.
|---|---|---|---|
|initCa.renewBeforeDays | int | 30 | Renewal window for the init-ca Job's reuse check. On install (and on upgrade when `rotateOnUpgrade` is true) the Job reuses the existing APIService caBundle and TLS Secret only if the APIService targets this release's Service, the serving cert chains to that CA, and both still have at least this many days of validity; otherwise it regenerates.
|---|---|---|---|

## Updating configuration

Updates to configuration are handled dynamically by the service, so updates to the chart can be applied without restarting
the pods.

Modify the values.yaml you're using and simply run: `helm upgrade <release> -f values.yaml`

Using the '--recreate-pods' is not required to get updates of config to the running controller.

## Release Notes

- **Major Chart Version Change (e.g., v0.1.2 -> v1.0.0)**: Signifies an incompatible breaking change that necessitates manual intervention, such as updates to your values file or data migrations.
- **Minor Chart Version Change (e.g., v0.1.2 -> v0.2.0)**: Indicates a significant change to the deployment that does not require manual intervention.
- **Patch Chart Version Change (e.g., v0.1.2 -> v0.1.3)**: Indicates a backwards-compatible bug fix or documentation update.

### v0.11.0

- **New value** `apiService.webhook.annotations` (default `{}`) adds annotations to the ValidatingWebhookConfiguration, for example `cert-manager.io/inject-apiserver-ca: "true"` so cert-manager injects the caBundle instead of it being set in values. Leave `apiService.webhook.caBundle` unset when using injection, otherwise Helm and cert-manager overwrite each other's value on every upgrade. No change when the value is left empty.

### v0.10.0

**Optional automatic rotation of the self-signed CA on `helm upgrade`, plus longer default cert validity.**

> **CA already expired, or about to?** Just upgrading to 0.10.0 does not fix it, because rotation is opt-in. Upgrade with `--set initCa.rotateOnUpgrade=true` (or set it in your values) - the init-ca Job then detects the expired or expiring CA and regenerates it. The symptom of an expired CA is `kubectl delete namespace` hanging and `admission.anchore.io` discovery returning `ServiceUnavailable`.

Previous chart versions generated the admission controller's self-signed CA only on `helm install` and the CA cert was valid for 365 days. On the one-year anniversary the CA cert embedded in the `APIService` caBundle expired, API discovery for `admission.anchore.io` started returning `ServiceUnavailable`, and anything that iterates the full discovery API (notably `kubectl delete namespace`) would stall. Nothing in the chart would rotate the cert on `helm upgrade`.

- **Upgrade behavior is unchanged unless you opt in.** By default the init-ca Job still runs only on `helm install`; existing installs that upgrade to 0.10.0 without opting in see no cert changes, no regeneration, and no new reconciliation on their TLS Secret or APIService. Installs do change: they now reuse healthy leftover certs and refuse to take over an APIService that another release still owns (both described below).
- **New opt-in flag `initCa.rotateOnUpgrade` (default `false`).** Setting it to `true` adds `pre-upgrade` to the init-ca hook, so the Job also runs on every `helm upgrade`. The script is idempotent: it reads the current `APIService.spec.caBundle` and the serving cert in the TLS Secret, and regenerates the CA + leaf when either is missing, the serving cert does not chain to the CA, or either cert expires within `initCa.renewBeforeDays`.
- **New values** `initCa.caDays` (default 3650) and `initCa.certDays` (default 3650) parameterize the CA and leaf validity. Fresh installs now get a 10-year CA by default instead of 1 year, so new installs do not hit the recurring 1-year outage even without opting into rotation.
- **New value** `initCa.renewBeforeDays` (default 30) controls the renewal window used by the reuse check on install and, with `rotateOnUpgrade`, on upgrade.
- **Reinstalls reuse healthy certs.** The TLS Secret and APIService are created with `kubectl apply`, so `helm uninstall` leaves them behind. On install the Job now reuses them when they still belong to this release and verify end to end, instead of always minting new ones; anything missing, expired, or mismatched is regenerated.
- **One release per cluster is enforced.** The `v1beta1.admission.anchore.io` APIService name is cluster-wide. If it still routes to another release's Service, the init-ca Job fails with a message instead of taking it over - even if that release is currently unhealthy, since an unavailable APIService does not mean the release is gone. It also refuses if it cannot check whether that Service exists. Uninstall the other release, or remove the APIService explicitly with `kubectl delete apiservice v1beta1.admission.anchore.io`, then retry. An APIService left pointing at a Service that no longer exists is replaced automatically.
- **Faster, clearer init-ca failures.** A failure that retrying cannot fix - the one-release-per-cluster refusal - now fails the install right away instead of after Helm's timeout (via a Job `podFailurePolicy`, Kubernetes 1.26+; on older clusters it is retried a few times first). Other failures are still retried up to 3 times (`backoffLimit: 3`), and tool downloads retry on transient errors. Failed pods are kept: run `kubectl logs job/<release>-init-ca -n <namespace>` to see why.
- **The serving key is no longer written to the init-ca Job's log.** The script runs with shell tracing, and earlier versions built the TLS Secret with the base64 key on the command line, so it appeared in the Job's output (and any log aggregation). The Secret is now created from files with `kubectl create secret tls`, and the generated CA and serving keys are deleted from the Job's filesystem when the script exits.
- **The init-ca Job no longer downloads `jq`.** Nothing in the script used it.
- **The init-ca Job can run without internet access.** If `initCa.image` already contains `kubectl`, the Job uses it instead of downloading one, so air-gapped clusters can supply their own image (see "Network access" below).
- **`files/cleanup.sh` now removes the TLS Secret.** It looked for `<release>-anchore-admission-controller-certs`, but the Secret is named after the chart (`anchore-admission-controller-certs`), so it was always left behind.
- **init-ca hook resources are cleaned up.** The init-ca ServiceAccount, Role, ClusterRole, bindings and ConfigMap are now deleted once the hook succeeds, instead of being left in the cluster with their permissions.
- **RBAC.** The init-ca ClusterRole gains read-only `get` on `services`, used only to check whether the Service behind an existing APIService still exists (it may be in another namespace). The existing `get`/`patch` on `secrets`, `apiservices`, and `validatingwebhookconfigurations` already covered the rotation flow. The unused `deployments` entry in the init-ca Role was removed; it named the core API group, where Deployments do not exist, so it never granted anything.

**Upgrading from 0.9.x (default behavior):**

No values changes required. By default the init-ca Job does not run on `helm upgrade` (same as 0.9.x), so upgrading to 0.10.0 leaves your existing TLS Secret, APIService caBundle, and ValidatingWebhookConfiguration untouched. If your current install already has an expired CA, the default upgrade does not fix it - opt into rotation as described next.

**Opting into automatic rotation on upgrade:**

Set `initCa.rotateOnUpgrade: true` in your values. The next `helm upgrade` will:

- Detect that the existing CA or serving cert is near or past expiry (or missing, or mismatched) and regenerate a fresh CA + leaf.
- Overwrite the `anchore-admission-controller-certs` Secret and the `APIService` caBundle in place (the Job uses `kubectl apply`, not Helm-managed resources).
- Let the running admission controller pick up the new leaf on its own - it watches its serving cert files and reloads them, so no pod restart is needed. Until the kubelet syncs the updated Secret into the pod (typically up to a minute or two), the API server already trusts only the new CA, so discovery of `admission.anchore.io` can briefly fail. With the default `apiService.webhook.failurePolicy: Ignore`, admissions proceed without validation during that window; if you set it to `Fail`, pod creations matched by the webhook are rejected until the pod has picked up the new cert.
- On every subsequent upgrade, the hook re-runs but exits early when the CA and serving cert both still have `>initCa.renewBeforeDays` of validity — no churn.

**Network access:** with the default `initCa.image` (`cfssl/cfssl`), the init-ca Job downloads `kubectl` from the internet each time it runs. Installs always needed this; with `rotateOnUpgrade: true` the Job also runs on every `helm upgrade`, so upgrades need outbound internet access from the Job's pod too. For clusters without internet access, point `initCa.image` at an image from your own registry that already contains `kubectl` - the Job then uses it and downloads nothing. That image needs `bash`, `cfssl`, `cfssljson`, `openssl`, `base64` and `kubectl` on its `PATH`.

If you manually rotated the CA on a stuck install (hand-patched Secret + APIService caBundle), the hook sees a serving cert that chains to the patched CA with `>renewBeforeDays` of validity and leaves your manual rotation in place.

### v0.9.2

- Documentation maintenance: README image-example cleanup. No deployment changes.

### v0.9.0

**The image value is now a dict, and the registry can be set once for the whole chart.**

- Adds `global.imageRegistryHost`. An image value that states no registry of its own takes one from it, so mirroring the Anchore images is a single setting. See [Image Registry](#image-registry).
- `image` and `initCa.image` are now `registry` / `repository` / `tag` rather than reference strings. Setting `registry` points that image at a different registry without pinning its version, so chart upgrades keep moving the tag. Complete reference strings are still accepted and are used as written, so existing values files continue to work.
- Overriding a **nested** image value with a reference string (`initCa.image`) makes Helm print `cannot overwrite table with non table` on every render. **The string is still used** — the message means Helm kept your scalar instead of the default's parts, not that your setting was discarded. Top-level values (`image`) do not warn. Set `registry` / `tag` instead of a full reference to avoid it.
- Rendered image references now always include the registry host, so `anchore/kubernetes-admission-controller:v0.8.5` renders as `docker.io/anchore/kubernetes-admission-controller:v0.8.5`. This resolves to the same image and is a no-op for pulls, but it changes the pod spec, so an upgrade will show a diff and roll the pods.

No values changes are required to upgrade.
