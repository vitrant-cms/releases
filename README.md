# Vitrant releases

Vitrant is a self-hosted CMS. This repository is the public side of its releases. The source code is not public.

- `LICENSE.txt`: the license of the Vitrant image.
- `cosign.pub`: the public key that verifies the signature of every image.
- Releases: the release notes of every version.
- Issues: bug reports and license questions.

## Images

| Image | Content |
| --- | --- |
| `ghcr.io/vitrant-cms/vitrant` | The CMS: the API and the admin. |
| `ghcr.io/vitrant-cms/vitrant-site` | The website from the theme library. |
| `ghcr.io/vitrant-cms/vitrant-install` | The Docker Compose file that installs both. |

Every version has three tags: `0.33.2`, `0.33`, and `0`. There is no `latest` tag. The images run on `linux/amd64` and `linux/arm64`.

## Install on a server

Open the inbound TCP ports 80, 443, and 8443. Then run this line on the server, with the IP address of the server in place of `203.0.113.5`:

```
ADDRESS=203.0.113.5 docker compose -f oci://ghcr.io/vitrant-cms/vitrant-install:0.33 up -d
```

Read the setup token with `docker compose -p vitrant logs vitrant`.

## Verify an image

Download `cosign.pub` from this repository and run:

```
cosign verify --key cosign.pub ghcr.io/vitrant-cms/vitrant:0.33
```

The same key signs `vitrant-site` and `vitrant-install`.

## Frontend packages

The five frontend packages are on npm under the MIT license: `@vitrant/core`, `@vitrant/devkit`, `@vitrant/vue`, `@vitrant/react`, and `@vitrant/angular`.

## Security

Report a security problem to security@vitrant.com. Do not open a public issue for it.
