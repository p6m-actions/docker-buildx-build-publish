# Docker Buildx Build Publish

![Latest Release](https://img.shields.io/github/v/release/p6m-actions/docker-buildx-build-publish?style=flat-square&label=Latest%20Release&color=blue)

## Description

A GitHub Action that builds a Docker image with Docker Buildx and publishes it to a container
registry. It's the one image action for every language: the Dockerfile decides what's inside the
image, so the action has nothing language-specific to know. It replaces
`p6m-actions/dotnet-docker-publish`; see [Migrate from dotnet-docker-publish](#migrate-from-dotnet-docker-publish).

The action supports multi-platform builds, build secrets, the GitHub Actions cache, labels,
annotations, and custom outputs.

## Usage

```yaml
- name: Build and publish Docker image
  uses: p6m-actions/docker-buildx-build-publish@v1
  with:
    image-name: my-app
    image-tag: ${{ github.sha }}
    registry: ghcr.io/${{ github.repository_owner }}
```

## Inputs

| Input | Description | Required | Default |
|-------|-------------|----------|---------|
| `dockerfile-path` | Path to the Dockerfile | No | `Dockerfile` |
| `context-path` | Build context path | No | `.` |
| `image-name` | Docker image name | Yes | - |
| `image-tag` | Docker image tag | No | `latest` |
| `registry` | Container registry URL, optionally with path components | No | - |
| `push` | Whether to push the image to the registry | No | `true` |
| `load` | Load the built image into the local Docker daemon | No | `false` |
| `build-args` | Build arguments (multiline string) | No | - |
| `platforms` | Target platforms for a multi-platform build | No | `linux/amd64` |
| `secrets` | Build secrets (multiline string, format: `id=value`) | No | - |
| `outputs` | Output configuration, such as `type=docker,dest=./image.tar` | No | - |
| `labels` | Metadata labels for the image (multiline string) | No | - |
| `annotations` | Manifest annotations (multiline string) | No | - |
| `cache-from` | Cache import configuration | No | `type=gha` |
| `cache-to` | Cache export configuration | No | `type=gha,mode=max` |
| `skip-setup` | Skip the Docker Buildx setup, when it's already configured | No | `false` |
| `builder-name` | Name of the Buildx builder to use | No | - |

The action composes the image reference once, as `REGISTRY/IMAGE-NAME:IMAGE-TAG`, or
`IMAGE-NAME:IMAGE-TAG` without a registry. It tags the image with that reference and reports the
same reference as `image-uri`. A trailing `/` on `registry` is dropped.

The action checks the reference before it builds anything, and accepts what Docker accepts:

- A repository path, in `image-name` or after the host in `registry`, is lowercase letters and
  digits, with `.`, `_` or `-` between them and `/` between path components.
- The whole repository path, everything after the registry host, is at most 255 characters. A
  one-part name without a registry, or under `docker.io` or `index.docker.io`, counts as
  `library/NAME`, as Docker Hub reads it.
- A registry host is letters (either case), digits, `-` and `.`, or a bracketed IPv6 address, with
  an optional `:port`.
- Without a `registry`, `image-name` may start with its own host, as Docker reads one: a first part
  that holds a `.` or `:`, is `localhost`, starts with `[`, or holds an uppercase letter, such as
  `localhost:5000/app` or `MyHost/app`.
- An `image-tag` is up to 128 letters, digits, `_`, `.` or `-`, not starting with `.` or `-`.
- If you leave `image-tag` out, the tag is `latest`. An `image-tag` that you pass but that is
  empty, such as a step output that was never set, fails the step instead of pushing `latest`.
  Give the expression a fallback (`${{ steps.x.outputs.version || 'latest' }}`) if `latest` is
  what you want.

Anything else fails the step with an error that names the input.

## Outputs

| Output | Description |
|--------|-------------|
| `image-digest` | The digest of the built image |
| `image-metadata` | Build result metadata |
| `image-uri` | The reference the image was built and tagged as: `REGISTRY/IMAGE-NAME:IMAGE-TAG`, or `IMAGE-NAME:IMAGE-TAG` without a registry |

## Migrate from dotnet-docker-publish

`p6m-actions/dotnet-docker-publish` is retired in favor of this action, and is archived once
nothing calls it. To move a workflow, change only its `uses:` line:

```yaml
# Before
- uses: p6m-actions/dotnet-docker-publish@v1
# After
- uses: p6m-actions/docker-buildx-build-publish@v1
```

Keep the `with:` block as it is. The two actions behave the same for every input
`dotnet-docker-publish` takes:

- Every input of `dotnet-docker-publish` has the same name and the same default here:
  `dockerfile-path`, `context-path`, `image-name`, `image-tag`, `registry`, `push`, `build-args`
  and `platforms` (`linux/amd64`).
- The cache that `dotnet-docker-publish` fixes, `type=gha` in and `type=gha,mode=max` out, is this
  action's default for `cache-from` and `cache-to`.
- Buildx is set up unless you set `skip-setup: true`.
- The outputs `image-digest`, `image-metadata` and `image-uri` are the same, and `image-uri` is
  composed and checked by the same rules.

No default differs, so a migrating caller doesn't need to pass any new input. The proofs hold this
interface to `dotnet-docker-publish@v1`'s, input by input.

One behavior differs, on purpose. If the value you pass as `image-tag` is empty, this action fails
the step, where `dotnet-docker-publish` pushed the image as `latest`. This usually happens with a
tag taken from a step output, such as `${{ steps.cut-tag.outputs.version }}`, when that step set
nothing. If you want `latest` in that case, say so in the expression:
`${{ steps.cut-tag.outputs.version || 'latest' }}`.

## Examples

### Basic usage

```yaml
- name: Build Docker image
  uses: p6m-actions/docker-buildx-build-publish@v1
  with:
    image-name: my-app
    image-tag: latest
```

### Companion setup action

For workflows that need a custom Buildx configuration, use this action with
[docker-buildx-setup](https://github.com/p6m-actions/docker-buildx-setup):

```yaml
- name: Set up Docker Buildx
  id: buildx
  uses: p6m-actions/docker-buildx-setup@v1

- name: Build and push Docker image
  uses: p6m-actions/docker-buildx-build-publish@v1
  with:
    image-name: my-app
    image-tag: ${{ github.sha }}
    registry: ghcr.io/${{ github.repository_owner }}
    platforms: linux/amd64,linux/arm64
    skip-setup: true
    builder-name: ${{ steps.buildx.outputs.name }}
```

When you use the setup action, set `skip-setup: true` to avoid setting up Buildx twice.

### Multi-platform build

```yaml
- name: Build and push multi-platform image
  uses: p6m-actions/docker-buildx-build-publish@v1
  with:
    image-name: my-app
    image-tag: ${{ github.sha }}
    registry: ghcr.io/${{ github.repository_owner }}
    platforms: linux/amd64,linux/arm64
```

### Build secrets

```yaml
- name: Build with secrets
  uses: p6m-actions/docker-buildx-build-publish@v1
  with:
    image-name: my-app
    registry: ghcr.io/${{ github.repository_owner }}
    secrets: |
      username=${{ secrets.P6M_ARTIFACTORY_USERNAME }}
      password=${{ secrets.P6M_ARTIFACTORY_TOKEN }}
```

### Build arguments and labels

`build-args` and `labels` are passed as written; they aren't run through a shell, so compute a
value such as a date in an earlier step.

```yaml
- name: Build with args and labels
  uses: p6m-actions/docker-buildx-build-publish@v1
  with:
    image-name: my-app
    build-args: |
      VERSION=${{ github.sha }}
    labels: |
      org.opencontainers.image.version=${{ github.sha }}
      org.opencontainers.image.source=${{ github.server_url }}/${{ github.repository }}
```

### Load the image locally

```yaml
- name: Build and load image
  uses: p6m-actions/docker-buildx-build-publish@v1
  with:
    image-name: my-app
    push: false
    load: true
```

## Design

The image reference the action builds and reports, and its interface compatibility with
`dotnet-docker-publish`, are specified in [Image reference](docs/design/image-reference.md).
Where this README and the design document disagree, the design document is the specification.

## Development

The action composes its image reference in `scripts/image-ref.sh`, and hands it to
`docker/build-push-action`, which builds and pushes. The proofs in `proofs/` run the script and
parse `action.yml` with [Prova](https://github.com/prova-rs/prova), so nothing is built or pushed.

Each normative statement in the design document carries a `<!-- claim: id -->` anchor, and each
proof names the claims it proves with `covers`. The design documents are declared as Prova's spec
source in `.prova/prova.toml`, which links the documents, the claims, and the proofs into one chain.

From the repository root, use the following commands:

- Run the proofs: `prova`
- List claims that no proof covers: `prova owed`
- List proofs that no claim backs: `prova specs backfill`

When you change the action's behavior, update the design document first, then the proof that
covers the claim, then the script. The `Proofs` workflow runs the proofs on every pull request.
