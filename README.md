# @bitsentry/connector-sentry

BitSentry code connector for Sentry organizations, projects, and issues.

This package is source for a first-party BitSentry Desktop connector. In v1, CI builds the
TypeScript connector into a single `connector.js` artifact, uploads that artifact to the
BitSentry Cloudflare R2 bucket, and updates the first-party YAML index.

```sh
pnpm run build
```

Users install the published artifact through the index, not from an npm package or
archive:

```sh
bitsentry connector install sentry
```
