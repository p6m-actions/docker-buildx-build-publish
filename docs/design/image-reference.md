# Image reference

This document specifies the image reference `docker-buildx-build-publish` builds and reports: how
it's composed from the inputs, which references it refuses, and how the action uses it. The logic
is `scripts/image-ref.sh`.

Each normative statement carries a `<!-- claim: id -->` anchor, proven by the proofs in
`proofs/image_ref.prova.lua`. The proofs run the script directly and read `action.yml` for the
wiring.

The build itself is delegated and not proven here: `docker/setup-buildx-action` and
`docker/build-push-action` build the image, push it, and produce the `image-digest` and
`image-metadata` outputs. What these proofs pin down is the reference those actions are handed,
and that the action reports the same one.

## Composition

<!-- claim: with-registry -->
With a `registry`, the reference is `REGISTRY/IMAGE-NAME:IMAGE-TAG`. A trailing `/` on the
registry is dropped, so `ghcr.io/acme/` and `ghcr.io/acme` give the same reference.

<!-- claim: without-registry -->
Without a `registry`, the reference is `IMAGE-NAME:IMAGE-TAG`.

<!-- claim: default-tag -->
A caller that omits `image-tag` gets the tag `latest`: `action.yml` declares `latest` as the
input's default, and the script reads an unset `INPUT_IMAGE_TAG` the same way.

<!-- claim: empty-tag-refused -->
An `image-tag` the caller passes but that is empty fails the step, naming `image-tag`, instead of
falling back to `latest`. An empty tag almost always comes from an expression that evaluated empty,
such as a step output that was never set, and pushing `latest` in its place would overwrite a
mutable tag behind a green job. The error says so and asks for a non-empty tag or a fallback in the
expression (`steps.x.outputs.version || 'latest'`), or for the input to be left out.

## Refusals

The action refuses a reference that Docker would refuse, before anything is built, and names the
input that's wrong.

<!-- claim: name-required -->
An empty `image-name` fails the step.

<!-- claim: accepts-docker-references -->
Every reference Docker accepts is accepted. Without a `registry`, an `image-name` may start with its
own registry, as Docker reads one: a first path part that holds a `.` or `:`, is `localhost`, starts
with `[`, or holds an uppercase letter, such as `localhost:5000/app`, `MyHost/app` or
`[::1]:5000/app`. A registry host may use uppercase letters or be a bracketed IPv6 address, as
Docker's grammar allows; only the repository path must be lowercase.

<!-- claim: refuses-invalid-names -->
A repository path in `image-name` or `registry` that isn't lowercase letters and digits, with `.`, `_` or `-`
between them and `/` between path components, fails the step. So does an `image-tag` that isn't up
to 128 letters, digits, `_`, `.` or `-`, or that starts with `.` or `-`. An input that carries a
space, a quote or `$(...)` is refused as a name, never run as shell code.

<!-- claim: path-length -->
A repository path longer than 255 characters fails the step, as Docker refuses it. The path is
everything after the registry host: the `registry` input's own path components and `image-name`,
or `image-name` after its registry. The host and the tag don't count. Without a registry, or with
Docker Hub's host (`docker.io` or `index.docker.io`, in `registry` or at the start of
`image-name`), Docker reads a one-part name as an official image under `library/`, so `app` counts
as `library/app`, and a one-part name may be at most 247 characters.

## One reference, used twice

<!-- claim: one-reference -->
`action.yml` composes the reference in a step with the `id` `ref`, before the build. The build's
`tags` and the `image-uri` output both read `steps.ref.outputs.image-uri`, so the image is pushed
under exactly the reference the action reports.

Before this rule, the `image-uri` output read `steps.build.outputs.image-uri`, which no step
writes, so it was always empty. The build composed its tag separately, in an expression, and a
separate shell step composed the reported one a third time.

<!-- claim: inputs-via-env -->
No `run:` script in `action.yml` contains a `${{ }}` expression. An input reaches a shell only as
an environment variable, set in the step's `env:`, so a value is data to the script and never part
of its source.

Before this rule, the step that composed `image-uri` interpolated `${{ inputs.registry }}`,
`${{ inputs.image-name }}` and `${{ inputs.image-tag }}` into its bash source, so an input holding
`"` or `$(...)` ran as shell code on the runner.

## Replacing dotnet-docker-publish

This action is the one image action for every language. It replaces
`p6m-actions/dotnet-docker-publish`, whose callers move to it by changing only the `uses:` line.

<!-- claim: replaces-dotnet-docker-publish -->
Every input of `dotnet-docker-publish@v1` is an input here with the same name and the same default:
`dockerfile-path` (`Dockerfile`), `context-path` (`.`), `image-name` (required), `image-tag`
(`latest`), `registry` (empty), `push` (`true`), `build-args` (empty) and `platforms`
(`linux/amd64`). The cache `dotnet-docker-publish` fixes is this action's default: `cache-from` is
`type=gha` and `cache-to` is `type=gha,mode=max`. Buildx is set up unless the caller sets
`skip-setup: true`, which defaults to `false`, as `dotnet-docker-publish` always sets it up. Its
outputs, `image-digest`, `image-metadata` and `image-uri`, are outputs here with the same meaning,
and `image-uri` comes from the same composition, so a caller gets the same reference from either
action. The one difference is deliberate: an explicitly empty `image-tag`, which
`dotnet-docker-publish` pushes as `latest`, is refused here (claim `empty-tag-refused`).
