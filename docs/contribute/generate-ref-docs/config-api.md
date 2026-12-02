# Generating Reference Documentation for Configuration APIs

> Source: [https://kubernetes.io/docs/contribute/generate-ref-docs/config-api/](https://kubernetes.io/docs/contribute/generate-ref-docs/config-api/) · Kubernetes v1.37 official docs (kubernetes/website) · type: task

This page shows how you can generate updated reference documentation for Kubernetes Configuration APIs. It is aimed at people who are contributing to Kubernetes.

The Configuration API reference documents the configuration formats for Kubernetes tools and
components — for example, `kubelet`, `kube-apiserver`, `kube-scheduler`, `kubeconfig`, and 
`kubeadm` formats. The published reference is at [/docs/reference/config-api/](https://kubernetes.io/docs/reference/config-api/).

`genref`, in [kubernetes-sigs/reference-docs](https://github.com/kubernetes-sigs/reference-docs),
is the generator that builds this reference. It reads each component's Go configuration types and renders them as markdown.

If you find bugs in the generated content, you most likely need to
[fix them upstream](https://kubernetes.io/docs/contribute/generate-ref-docs/contribute-upstream/).

## Before you begin

### Requirements:

- You need a machine that is running Linux or macOS. On Windows, use
  [Windows Subsystem for Linux (WSL)](https://learn.microsoft.com/en-us/windows/wsl/install),
  since the build tooling relies on `make` and Bash scripts.

- You need to have these tools installed:

  - [Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)
  - [Go](https://go.dev/dl/), any recent release (Go downloads the exact toolchain a generator needs automatically)
  - [make](https://www.gnu.org/software/make/)
  - [gcc compiler/linker](https://gcc.gnu.org/)
  - [Docker](https://docs.docker.com/engine/installation/) (required only for the local website preview with `make container-serve`)

- You need to know how to create a pull request to a GitHub repository.
  This involves creating your own fork of the repository. For more
  information, see [Work from a local clone](https://kubernetes.io/docs/contribute/new-content/open-a-pr/#fork-the-repo).

## Set up the local repositories

You need local clones of `kubernetes/website` and `kubernetes-sigs/reference-docs`.

If you have not already forked and cloned `kubernetes/website`, see
[Work from a local clone](https://kubernetes.io/docs/contribute/new-content/open-a-pr/#fork-the-repo).
Clone `reference-docs`:

```shell
git clone https://github.com/kubernetes-sigs/reference-docs
```

The remaining steps refer to your `kubernetes/website` clone as `<web-base>` and
your `reference-docs` clone as `<rdocs-base>`.

## Set build variables

Set this in your shell. It applies to every `make` command in the steps that
follow, whichever directory you run it from.

```shell
export K8S_WEBROOT=/path/to/your/website   # your website clone (<web-base>)
```

## Build and publish the Configuration API reference

From `<rdocs-base>`:

```shell
cd <rdocs-base>
make copyconfigapi
```

This command runs in two stages:
1. **`configapi`** - builds and runs `genref`, which generates Markdown to `genref/output/md`
2. **`copyconfigapi`** - copies the generated files into your website clone at
`<web-base>/content/en/docs/reference/config-api/`.

The first run downloads the Go module dependencies and it may take several minutes.

Check what changed in your website clone:
```shell
cd <web-base>
git status
```

Look for updates made under `content/en/docs/reference/config-api` - for example:

```text
content/en/docs/reference/config-api/kubelet-config.v1beta1.md
content/en/docs/reference/config-api/kubeadm-config.v1beta4.md
content/en/docs/reference/config-api/apiserver-config.v1.md
content/en/docs/reference/config-api/client-authentication.v1.md
```

## Preview website and test locally

Preview your updates:
```shell
cd <web-base>
git submodule update --init --recursive --depth 1   # if not already done
make container-serve
```

Then open a local preview through your web browser and confirm that the 
pages you updated load properly. 
Hugo serves that local preview at http://localhost:1313/
So the page to check is http://localhost:1313/docs/reference/config-api/

## Commit the changes

If you regenerated the Configuration API reference for a release update,
commit the changed files under `content/en/docs/reference/config-api/` in
`<web-base>`, then open a [pull request](https://kubernetes.io/docs/contribute/new-content/open-a-pr/)
to [kubernetes/website](https://github.com/kubernetes/website).

## What's next

* [Generating Reference Documentation for the Kubernetes API](https://kubernetes.io/docs/contribute/generate-ref-docs/kubernetes-api/)
* [Generating Reference Documentation Quickstart](https://kubernetes.io/docs/contribute/generate-ref-docs/quickstart/)
* [Contributing to Upstream Reference Docs](https://kubernetes.io/docs/contribute/generate-ref-docs/contribute-upstream/)
