# docker-google-cloud-sdk

## Image updates

The images are rebuilt every Sunday at 00:00 JST. Both variants use Google's official multi-architecture Cloud CLI images. The workflow publishes `latest` and `slim`, plus a version tag for each variant based on the installed Google Cloud SDK version. For example, SDK version `X.Y.Z` produces `X.Y.Z` for the default image and `X.Y.Z-slim` for the slim image.

---

auto updated: 2026-11-30T09:50:47+09:00
