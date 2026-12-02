# container-oc

[![dockeri.co](http://dockeri.co/image/appuio/oc)](https://hub.docker.com/r/appuio/oc/)

[![Build Status](https://img.shields.io/docker/cloud/build/appuio/oc.svg)](https://hub.docker.com/r/appuio/oc/builds
) [![GitHub issues](https://img.shields.io/github/issues-raw/appuio/container-oc.svg)](https://github.com/appuio/container-oc/issues
) [![GitHub PRs](https://img.shields.io/github/issues-pr-raw/appuio/container-oc.svg)](https://github.com/appuio/container-oc/pulls
) [![License](https://img.shields.io/github/license/appuio/container-oc.svg)](https://github.com/appuio/container-oc/blob/master/LICENSE)

[OpenShift][] client `oc` in a container image.

A container image that can be used in CI/CD pipelines to deploy apps to OpenShift.

Also ships the binaries for `helm`, `kustomize`, `kubeval`, `sops`, `yq` and Python3, for your convenience.

## Container Images

The built images are available from [Docker Hub][hub], [Red Hat Quay.io][quay], and [Github Container Registry][ghcr].

- `docker.io/appuio/oc:v4.22`
- `ghcr.io/appuio/oc:v4.22`
- `quay.io/appuio/oc:v4.22`
- `docker.io/appuio/oc:v4.21`
- `ghcr.io/appuio/oc:v4.21`
- `quay.io/appuio/oc:v4.21`
- `docker.io/appuio/oc:v4.20`
- `ghcr.io/appuio/oc:v4.20`
- `quay.io/appuio/oc:v4.20`
- `docker.io/appuio/oc:v4.19`
- `ghcr.io/appuio/oc:v4.19`
- `quay.io/appuio/oc:v4.19`
- `docker.io/appuio/oc:v4.18`
- `ghcr.io/appuio/oc:v4.18`
- `quay.io/appuio/oc:v4.18`
- `docker.io/appuio/oc:v4.17`
- `ghcr.io/appuio/oc:v4.17`
- `quay.io/appuio/oc:v4.17`
- `docker.io/appuio/oc:v4.16`
- `ghcr.io/appuio/oc:v4.16`
- `quay.io/appuio/oc:v4.16`
- `docker.io/appuio/oc:v4.15`
- `ghcr.io/appuio/oc:v4.15`
- `quay.io/appuio/oc:v4.15`
- `docker.io/appuio/oc:v4.14`
- `ghcr.io/appuio/oc:v4.14`
- `quay.io/appuio/oc:v4.14`
- `docker.io/appuio/oc:v4.13`
- `ghcr.io/appuio/oc:v4.13`
- `quay.io/appuio/oc:v4.13`
- `docker.io/appuio/oc:v4.12`
- `ghcr.io/appuio/oc:v4.12`
- `quay.io/appuio/oc:v4.12`

## Development

- only hack files in `src/`
- run `export GITHUB_API_USER=<your-github-user-name>:<your-revocable-personal-access-token>`
  (see [GitHub API rate limiting][api-limit]; create a token at https://github.com/settings/tokens)
- run `make` to regenerate Dockerfiles
- run `make images` to verify that images are building successfully

If you see errors like `jq: error (at <stdin>:4): Cannot index string with string "prerelease"` check your credentials or see if the GitHub API calls return a valid response.

## Update OpenShift CLI Versions

To add or remove a version of `oc`, update the list of versions in the following places:

- `Makefile`
- `README.md`
- `.github/workflows/build.yml`

And then run `make`.

> [APPUiO](https://appuio.ch) -
> GitHub [@appuio](https://github.com/appuio) -
> Twitter [@appuio](https://twitter.com/appuio)

[hub]: https://hub.docker.com/r/appuio/oc/tags
[quay]: https://quay.io/repository/appuio/oc?tab=tags
[ghcr]: https://github.com/orgs/appuio/packages/container/oc/versions?filters%5Bversion_type%5D=tagged
[OpenShift]: https://github.com/openshift/origin
[api-limit]: https://developer.github.com/v3/#rate-limiting
[seiso]: https://github.com/appuio/seiso
