# docker-gcloud-sdk

## Overview

Run the Google Cloud CLI in a container based on Google's official Cloud CLI images.

## Image

The image is published to GitHub Container Registry for `linux/amd64` and `linux/arm64`.

```sh
docker pull ghcr.io/longkey1/gcloud-sdk:latest
```

## Usage

```sh
docker run --rm ghcr.io/longkey1/gcloud-sdk:latest gcloud version
```

To work with files in the current directory, mount it at `/work` and pass your host user and group IDs so files created by the container are accessible on the host.

```sh
docker run --rm -v "$PWD:/work" -w /work \
  -e LOCAL_UID="$(id -u)" -e LOCAL_GID="$(id -g)" \
  ghcr.io/longkey1/gcloud-sdk:latest gcloud config list
```

## Tags and updates

- `latest` and `slim` follow their respective upstream variants.
- `X.Y.Z` and `X.Y.Z-slim` identify the installed SDK version in each variant.

Scheduled builds run about once a week.

See the [published tags](https://github.com/users/longkey1/packages/container/package/gcloud-sdk) for current versions and the [build history](https://github.com/longkey1/docker-gcloud-sdk/actions/workflows/build_branches.yml) for update results.
