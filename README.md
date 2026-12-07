# AWX EE

An Execution Environment for AWX.

Main features:
- CentOS Stream 10
- Python 3.14
- Ansible 2.22

### Collections
- `amazon.aws`
- `ansible.posix`
- `ansible.utils`
- `ansible.windows`
- `awx.awx`
- `community.aws`
- `community.crypto`
- `community.docker`
- `community.general`
- `community.windows`
- `containers.podman`
- `netbox.netbox`

### Python packages
- ara
- boto3
- mitogen
- netaddr
- paramiko
- pykerberos
- pywinrm
- receptorctl
- redis
- toml

View the full configuration in the [execution-environment.yml](execution-environment.yml) file.

### Python interpreters

`python` and `python3` resolve to Python 3.14 (via `/usr/local/bin`), which is where
Ansible and the packages above are installed. `/usr/bin/python3` remains the CentOS
platform interpreter (3.12) because `dnf` depends on it.

## Build the image locally

First, [install ansible-builder](https://ansible-builder.readthedocs.io/en/stable/installation/).

Then run the following command from the root of this repo:

```bash
$ ansible-builder build -v3 -t <your_repo>:<your_tag> --container-runtime=docker # Uses podman by default
```

## Build the image via CI

The GitHub Actions workflow builds and publishes images automatically.

### Releasing

Releases are cut from labeled PRs to `main`:

1. **Label the PR** with `release/patch`, `release/minor`, or `release/major` to set the
   version bump. A PR without one of these labels does not create a release.
2. **Merge the PR.** Two things happen:
   - the `:latest` image is rebuilt and pushed automatically;
   - a matching **git tag** is created (e.g. `v0.4.0`).
3. **Publish the immutable versioned image** (e.g. `:v0.4.0`): create a GitHub
   **Release** from that tag — this builds and pushes the version-tagged image.

While the PR is open, the "Create Tag on Pull Request merge" job summary shows a preview
of the version that will be created.

### Automatic builds
- **Push to `main`/`devel`**: builds and pushes the branch's moving tag (`latest` / `devel`)
- **Releases**: creating a GitHub Release pushes an image tagged with the release name (e.g. `v0.4.0`)
- **Nightly**: weekly scheduled builds push a `nightly` tag

### Manual builds
To build and push an image for any branch on demand:
1. Go to Actions > "Build & Release" workflow
2. Click "Run workflow"
3. Select the target branch
4. Check "Push image to registry after build"
5. Click "Run workflow"

Image tags:
| Branch | Tag |
|--------|-----|
| `main` | `latest` |
| `devel` | `devel` |
| Branch with open PR | `DEV-PR-<number>` |
| Other branches | `DEV-<commit-sha>` |

### CI validation
Pull requests to `main`/`devel` trigger a CI build (Podman) to validate the image
builds successfully, but do not push to the registry.

### Configuration
To use this workflow in your own fork, configure these repository variables/secrets:
- `IMAGE_REGISTRY_URL`: Container registry URL (default: `ghcr.io`)
- `IMAGE_REPOSITORY`: Image repository path (default: `github.repository`)
- `IMAGE_REGISTRY_USER`: Registry username (default: `github.actor`)
- `IMAGE_REGISTRY_TOKEN` (secret): Registry auth token (default: `GITHUB_TOKEN`)
- `ALWAYS_PUSH_GHCR`: Set to `true` to also push to `ghcr.io` when using an alternate primary registry
