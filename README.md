# `nightship-tools/tide-push`

[Nightship](https://nightship.io) is build distribution for game studios: your CI
pushes a build once, and every tester's client keeps itself current from your own
object storage. **Tide** is its delta engine. See the
[Publish from CI guide](https://nightship.io/guide-publish-ci.html) for the whole
pipeline, and [Connect object storage](https://nightship.io/guide-object-storage.html)
for the bucket and keys this action needs.

A composite GitHub Action that delta-pushes a build to a **Nightship Tide**
channel. It downloads the `nightship-tide` publisher binary for the runner OS
(Linux or Windows) and runs `push --register` against your own S3-compatible
object storage — build bytes go straight to your bucket, never through
Nightship's servers.

macOS runners are not supported yet (macOS binaries are on a later track).

## Usage

```yaml
- uses: nightship-tools/tide-push@v1
  with:
    channel: nightly
    dir: ./out            # the finished build to publish
    force: "true"         # overwrite the channel's manifest
    # optional: auto-register the channel on your nightshipd
    register-url: https://builds.example.com
    register-token: ${{ secrets.NIGHTSHIP_TOKEN }}
    # sign the manifest (Ed25519) - strongly recommended
    sign-key: ${{ secrets.TIDE_SIGN_KEY }}
    # your object storage (use repo secrets)
    s3-endpoint: ${{ secrets.TIDE_S3_ENDPOINT }}
    s3-bucket:   ${{ secrets.TIDE_S3_BUCKET }}
    s3-key:      ${{ secrets.TIDE_S3_KEY }}
    s3-secret:   ${{ secrets.TIDE_S3_SECRET }}
    # s3-region defaults to "auto" (right for Cloudflare R2)
```

## Inputs

| Input | Required | Default | Description |
|-------|----------|---------|-------------|
| `channel` | yes | — | Tide channel to publish to. |
| `dir` | yes | — | Directory to push (the finished build). |
| `version` | no | `stable` | Which `nightship-tide` binary to download (`stable`, or a version like `0.6.0`). |
| `force` | no | `false` | Overwrite the channel manifest if it already exists. |
| `sign-key` | no | — | Ed25519 signing key (hex or a file path). Without it the manifest is published unsigned, and anyone who can write to the bucket can replace it. |
| `register-url` | no | — | nightshipd URL to auto-register the channel as `engine=tide`. |
| `register-token` | no | — | Bearer token for `--register`. |
| `s3-endpoint` | yes | — | Object storage endpoint. |
| `s3-region` | no | `auto` | Storage region. |
| `s3-bucket` | yes | — | Storage bucket. |
| `s3-key` | yes | — | Storage access key id (use a secret). |
| `s3-secret` | yes | — | Storage secret access key (use a secret). |

## How it works

1. Downloads `nightship-tide-<os>-x64[.exe]` from `https://nightship.io/downloads/ci`.
2. Runs `nightship-tide push <dir> <channel> [--force] [--sign …] [--register … --register-token …]`
   with your `TIDE_S3_*` credentials in the environment.

Only chunks the store doesn't already have are uploaded (content-defined
chunking + global dedup), so successive builds move in megabytes, not gigabytes.

> Pin a specific `version:` for reproducible pipelines rather than `stable`.

## Licence and source

MIT (see `LICENSE`). The `nightship-tide` binary this action downloads is part of
the Nightship product and carries its own terms.

This repository is a **mirror**: the action is developed in the (private) Nightship
source repository and published here on each release, so a change is smoke-tested
before it reaches anyone's pipeline. Issues and pull requests here are read - a fix
lands upstream and arrives with the next release.
