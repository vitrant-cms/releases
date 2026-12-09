# Security

## Reporting a vulnerability

Write to security@vitrant.com. Send these three items:

- The affected version.
- The steps to reproduce the problem.
- The impact that you see.

We answer within two working days with a first assessment. We keep you informed until the fix ships.

Give us ninety days before you publish details. We credit reporters when the fix ships, unless they ask otherwise.

Do not open a public issue for a security report.

## Supported versions

Fixes go to the current minor version and the previous one. A version that is older than that gets no fixes.

For example, when the current minor version is 0.33, the fixes go to 0.33 and to the minor version before it.

| Version | Gets fixes |
| --- | --- |
| Current minor | Yes |
| Previous minor | Yes |
| Older | No |

## Verify a release

Check a release before you deploy it.

To verify an image, download `cosign.pub` from this repository and run:

```
cosign verify --key cosign.pub ghcr.io/vitrant-cms/vitrant:0.33
```

The same key signs `vitrant-site` and `vitrant-install`.

To verify the install download, get `install-v<version>.tgz` and `SHA256SUMS` from the [Releases](https://github.com/vitrant-cms/releases/releases) of this repository. Then run this line in the folder that holds both files:

```
sha256sum -c SHA256SUMS
```
