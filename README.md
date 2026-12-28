# Sample App

A small Go HTTP application that serves solid-color PNG images. It is built as a container and includes Cloud Build configurations for development and production deployments to Google Kubernetes Engine.

## Application behavior

| Setting | Value |
| --- | --- |
| Listen address | `:8080` (all interfaces, fixed in `main.go`) |
| `GET /red` | Returns a 100 × 100 solid red PNG (`image/png`) |
| `GET /blue` | Returns a 100 × 100 solid blue PNG (`image/png`) |
| Other paths | No application handler is registered |

Run locally with Go:

```sh
go run main.go
```

Then visit `http://localhost:8080/red` or `http://localhost:8080/blue`.

## Container

The `Dockerfile` builds with `golang:1.19.2`, then copies the executable into `gcr.io/distroless/base-debian11`. The final image runs as `nonroot:nonroot` and declares `PORT=8080`.

```sh
docker build -t sample-app .
docker run --rm -p 8080:8080 sample-app
```

The application currently listens on the hard-coded address `:8080`; it does not read the `PORT` environment variable. The image's `PORT` value therefore documents the intended port but does not configure the server.

## Deployment and build parameters

| Parameter | Development (`cloudbuild-dev.yaml`) | Production (`cloudbuild.yaml`) |
| --- | --- | --- |
| Cloud Build app build | `go build -o main main.go` | `go build -o main main.go` |
| Artifact Registry location | `us-west1` | `us-west1` |
| Artifact Registry repository | `my-repository` | `my-repository` |
| Image name | `hello-cloudbuild-dev` | `hello-cloudbuild` |
| Image tag | `<version>` placeholder | `v2.0` |
| Project ID | Cloud Build `$PROJECT_ID` substitution | Cloud Build `$PROJECT_ID` substitution for build/push |
| GKE cluster | `hello-cluster` | `hello-cluster` |
| Cluster location variable | `CLOUDSDK_COMPUTE_REGION=us-west1-a` | `CLOUDSDK_COMPUTE_REGION=us-west1-a` |
| Kubernetes namespace | `dev` | `prod` |
| Manifest | `dev/deployment.yaml` | `prod/deployment.yaml` |
| Replica count | `3` | `3` |
| Container port | `8080` | `8080` |
| Logging | `CLOUD_LOGGING_ONLY` | `CLOUD_LOGGING_ONLY` |

The production manifest currently specifies the image `us-west1-docker.pkg.dev/qwiklabs-gcp-00-702b7345c643/my-repository/hello-cloudbuild:v2.0` directly. This project ID is separate from the `$PROJECT_ID` used by the build pipeline and must match the intended project and pushed image.

## Values to configure before deployment

- Replace `<version>` in `cloudbuild-dev.yaml` with a valid image tag in both the build and push steps.
- Replace `<todo>` in `dev/deployment.yaml` with the full development image name and tag.
- Ensure the production manifest's hard-coded project ID and image tag match the image built and pushed by Cloud Build.
- `us-west1-a` is a zone-shaped value, while the pipeline assigns it to `CLOUDSDK_COMPUTE_REGION`. Confirm the intended cluster location and use the matching Cloud SDK region or zone setting.
- Ensure the Cloud Build service account has permission to push to the Artifact Registry repository and deploy to `hello-cluster` in the selected project/location.

The manifests define Deployments only; no Kubernetes Service, ingress, health probes, or application configuration is defined in this repository.