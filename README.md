# sbx-dev-sandbox

Prebuilt [Docker Sandbox](https://docs.docker.com/ai/sandboxes/) templates with common
toolchains, so every project works without per-project setup.

**Included:** JDK 17 / 21 / 25 (Temurin), Maven, Rust, Python 3, build essentials, glab,
Ansible (full package incl. community collections).
See [`context/sandbox-environment.md`](context/sandbox-environment.md). It is copied into
the image so the agent knows what's available.

## Usage

```console
sbx run claude --template ghcr.io/<owner>/sbx-dev-sandbox:claude-code
```

Pin a dated tag (e.g. `claude-code-20261109`) for reproducibility.

## Images

| Tag                       | Base                                  |
|---------------------------|---------------------------------------|
| `claude-code`             | `docker/sandbox-templates:claude-code` |
| `claude-code-YYYYMMDD`    | same, frozen weekly build             |

Built for `linux/amd64` and `linux/arm64` on every push to `main` and weekly.

## Variants

Specialized toolchains live in `variants/<name>/` and build on top of the base image.
To add one, create the folder with a `Dockerfile` and add its name to `matrix.variant`
in `.github/workflows/build.yml`.

| Tag                   | Adds                          | Platform      |
|-----------------------|-------------------------------|---------------|
| `claude-code-flutter` | Flutter, Android SDK, adb     | `linux/amd64` |

```console
sbx run claude --template ghcr.io/kai2803/sbx-dev-sandbox:claude-code-flutter
```

### Android emulator (on the host, needs `/dev/kvm`)

```console
docker network create android-emu

docker run -d --name android-emu --restart unless-stopped --device /dev/kvm \
  --network android-emu \
  -p 127.0.0.1:5555:5555 -p 127.0.0.1:6080:6080 \
  -e EMULATOR_DEVICE="Samsung Galaxy S10" -e WEB_VNC=true \
  -e USER_BEHAVIOR_ANALYTICS=false \
  budtmo/docker-android:emulator_14.0

sbx policy allow network --sandbox <name> localhost:5555
```

Access the emulator in the browser:
```console
ssh -L 6080:localhost:6080 server
```

## Building locally

Build the image, export it, load it into `sbx`, and run it:

```console
docker build -t my-template:v1 .
docker image save my-template:v1 -o my-template.tar
sbx template load my-template.tar
sbx run -t my-template:v1 claude
```

## Adding an agent

Add it to the `matrix.agent` list in `.github/workflows/build.yml`. The value must match a
tag of `docker/sandbox-templates`.

## Credentials

The image contains no secrets. Store tokens on the host with `sbx secret`; the
sandbox proxy injects them into outgoing requests.

### GitLab token (glab)

Set the token globally on the host. The sandbox only sees a placeholder; the proxy
substitutes the real value for requests to `gitlab.com`:

```console
sbx secret set-custom -g \
  --host gitlab.com \
  --env GITLAB_TOKEN \
  --value <your-token>
```

Never run `glab auth login` inside the sandbox.

## Claude Code settings

`config/claude-managed-settings.json` is installed as
`/etc/claude-code/managed-settings.json`. It takes precedence over any settings inside
the sandbox. It currently turns off the Co-Authored-By trailer, the PR footer and
the session link in commits and PRs.

## Updating tool versions

Bump `MAVEN_VERSION` / `GLAB_VERSION` / `ANSIBLE_VERSION`
in the `Dockerfile`. When you add or remove a tool,
update `context/sandbox-environment.md` in the same commit.

