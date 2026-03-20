# oci-image-volume

Example [Helm](https://helm.sh/) chart that mounts an **OCI artifact** as a read-only volume using Kubernetes [`volumes[].image`](https://kubernetes.io/docs/concepts/containers/volumes/#image) (the **ImageVolume** feature). The workload container lists the mounted artifact so you can verify the volume is populated.

This pattern is useful when you want to ship static files or bundles as OCI images/artifacts and consume them without baking them into the application image.

## Requirements

- A cluster where **ImageVolume** is enabled on the **kube-apiserver** and **kubelet** (feature gate name: `ImageVolume`).
- A container runtime that supports image volumes (implementation details depend on your Kubernetes distribution).

### Replicated Embedded Cluster

If you deploy with [Replicated Embedded Cluster](https://docs.replicated.com/vendor/embedded-overview), use the sample config in `manifests/embedded-cluster.yaml` to turn on the `ImageVolume` feature gate for k0s.

## Helm chart

| Path | Role |
|------|------|
| `chart/` | Helm chart `oci-image-volume-app` (Deployment + `volumes[].image`) |
| `chart/values.yaml` | Default image, OCI reference, mount path, pull secrets |

### Install with Helm

From the repository root:

```bash
helm install oci-image-volume-app ./chart
```

Override the OCI artifact and mount path:

```bash
helm install oci-image-volume-app ./chart \
  --set ociVolume.reference=your-registry.example.com/my-artifact:1.0.0 \
  --set ociVolume.mountPath=/data
```

### Values (summary)

| Key | Description |
|-----|-------------|
| `image.*` | Main workload container (`repository`, `tag`, `pullPolicy`, `pullSecrets`) |
| `ociVolume.enabled` | When `true`, adds the image volume and mount |
| `ociVolume.reference` | OCI image/artifact reference for `volumes[].image.reference` |
| `ociVolume.pullPolicy` | Pull policy for the volume image |
| `ociVolume.mountPath` | Where the artifact is mounted in the container |
| `ociVolume.pullSecrets` | Extra pull secrets for the volume image (merged with `image.pullSecrets` on the Pod) |
| `replicaCount` | Deployment replicas |

Defaults use a small `busybox` container and `nginx:1.27` as the volume reference (see `chart/values.yaml`); adjust for your registry and artifact.

## Replicated / KOTS application manifest

`manifests/app.yaml` is a **KOTS `HelmChart`** resource that wires the same chart into a Replicated application: it sets `builder.ociVolume` for the artifact reference and uses Replicated template functions for image pull secrets. Adjust `builder.image` / `builder.ociVolume.reference` to match your vendor proxy and artifact.

## What the workload does

The Deployment runs a short shell script that prints a directory listing of the mount path and then sleeps (see `chart/templates/deployment.yaml`). Use it as a smoke test that the OCI volume mounted correctly.

## References

- [Kubernetes: Image volume](https://kubernetes.io/docs/concepts/containers/volumes/#image)
- [Feature gates](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/) — `ImageVolume`
