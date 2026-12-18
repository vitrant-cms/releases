# Vitrant releases

Vitrant is a self-hosted CMS. This repository is the public side of its releases. The source code is not public.

- `LICENSE.txt`: the license of the Vitrant image.
- `cosign.pub`: the public key that verifies the signature of every image.
- `SECURITY.md`: how to report a security problem, and which versions get fixes.
- Releases: the install files of every version, with their checksums.
- Issues: bug reports and license questions.
- `llms/` and `llms.txt`: the [documentation for AI coding agents](#documentation-for-ai-coding-agents).

## Images

| Image | Content |
| --- | --- |
| `ghcr.io/vitrant-cms/vitrant` | The CMS: the API and the admin. |
| `ghcr.io/vitrant-cms/vitrant-site` | The website from the theme library. |
| `ghcr.io/vitrant-cms/vitrant-install` | The Docker Compose file that installs both. |

Every version has three tags: `0.37.0`, `0.37`, and `0`. There is no `latest` tag. The images run on `linux/amd64` and `linux/arm64`.

## Install on a server

Open the inbound TCP ports 80, 443, and 8443. Then run this line on the server, with the IP address of the server in place of `203.0.113.5`:

```
ADDRESS=203.0.113.5 docker compose -f oci://ghcr.io/vitrant-cms/vitrant-install:0.37 up -d
```

Read the setup token with `docker compose -p vitrant logs vitrant`. Copy the line `Setup token` from the block "Set up your Vitrant". Then open `https://<the IP address>/admin/`, enter the setup token, and make your account.

If your Compose version cannot read an `oci://` address, download `install-v<version>.tgz` from the [Releases](https://github.com/vitrant-cms/releases/releases) of this repository, and unpack it. Check the download with `sha256sum -c SHA256SUMS`. Then run this line in the folder that holds `install/`:

```
ADDRESS=203.0.113.5 docker compose -f install/compose.yaml up -d
```

To upgrade, run the same line with the new version number and the same `ADDRESS`. Compose creates the `tmp` volume that 0.36 needs and recreates the containers, and your data stays.

## Run Vitrant on your computer

Use this when you build a frontend. You need Docker.

Start the CMS with `docker run`. Use the image tag that matches the major and minor version of your packages. The block sets the variables that your frontend reads, so run the frontend in the same shell.

```sh
export VITRANT_MANIFEST_TOKEN="$(openssl rand -hex 32)"
docker run -d --name vitrant-dev -p 127.0.0.1:4400:4400 -v vitrant-data:/data -e VITRANT_MANIFEST_TOKEN="$VITRANT_MANIFEST_TOKEN" -e VITRANT_SECURE_COOKIES=false ghcr.io/vitrant-cms/vitrant:0.37
docker logs vitrant-dev
export VITRANT_API_URL=http://localhost:4400
export VITRANT_ADMIN_ORIGINS=http://localhost:4400
```

Open `http://localhost:4400/admin/` and enter the setup token from `docker logs vitrant-dev`.

The other way is the install file with `ADDRESS=localhost`:

```
ADDRESS=localhost docker compose -f oci://ghcr.io/vitrant-cms/vitrant-install:0.37 up -d
```

Read the setup token with `docker compose -p vitrant logs vitrant`. Then the admin is at `http://localhost/admin/`, and the website of the theme library is at `http://localhost:8443/`.

The address and the port depend on your settings. When you map another port with `-p`, the admin is on that port. For the install file, `HTTP_PORT`, `HTTPS_PORT`, and `SITE_PORT` change the ports. Use the port that you set.

## Verify an image

Download `cosign.pub` from this repository and run:

```
cosign verify --key cosign.pub ghcr.io/vitrant-cms/vitrant:0.37
```

The same key signs `vitrant-site` and `vitrant-install`.

## Frontend packages

The five frontend packages are on npm under the MIT license:

- [`@vitrant/vue`](https://www.npmjs.com/package/@vitrant/vue) for Nuxt and Vue.
- [`@vitrant/react`](https://www.npmjs.com/package/@vitrant/react) for Next and React.
- [`@vitrant/angular`](https://www.npmjs.com/package/@vitrant/angular) for Angular.
- [`@vitrant/core`](https://www.npmjs.com/package/@vitrant/core) and [`@vitrant/devkit`](https://www.npmjs.com/package/@vitrant/devkit) are the shared code and the tools. The framework packages install them.

## Documentation for AI coding agents

This repository holds a public copy of the documentation that an AI coding agent reads to build a frontend for Vitrant. Read it before you install a package. The folder `llms/` and the file `llms.txt` are generated, so nobody edits them here.

The index for agents is [`llms.txt`](llms.txt) at the root of this repository. Its address is `https://raw.githubusercontent.com/vitrant-cms/releases/main/llms.txt`. It names the version of the packages that these files match.

| Stack | Package | Read first | AGENTS.md template |
| --- | --- | --- | --- |
| Nuxt | `@vitrant/vue` | [llms/nuxt/setup.md](llms/nuxt/setup.md) | [llms/agents/nuxt.md](llms/agents/nuxt.md) |
| Vue without Nuxt | `@vitrant/vue` | [llms/vue.md](llms/vue.md) | [llms/agents/vue.md](llms/agents/vue.md) |
| Next | `@vitrant/react` | [llms/next/setup.md](llms/next/setup.md) | [llms/agents/next.md](llms/agents/next.md) |
| React without Next | `@vitrant/react` | [llms/react.md](llms/react.md) | [llms/agents/react.md](llms/agents/react.md) |
| Angular | `@vitrant/angular` | [llms/angular/setup.md](llms/angular/setup.md) | [llms/agents/angular.md](llms/agents/angular.md) |
| Custom adapter | `@vitrant/devkit` | [llms/custom-adapter.md](llms/custom-adapter.md) | [llms/agents/custom-adapter.md](llms/agents/custom-adapter.md) |

In a project with the package installed, copy the template of your stack and `CLAUDE.md` to the root of the project. This example is for Nuxt. Use the package and the template of your stack from the table.

```
cp node_modules/@vitrant/vue/llms/agents/nuxt.md AGENTS.md
cp node_modules/@vitrant/vue/llms/agents/CLAUDE.md CLAUDE.md
```

The installed files in `node_modules/@vitrant/<package>/llms/` match the installed version. They win over this copy.

## Security

Report a security problem to security@vitrant.com. Read [`SECURITY.md`](SECURITY.md) first.
