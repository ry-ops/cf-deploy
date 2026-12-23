# Security policy

cf-deploy holds shared GitHub Actions workflows that my other repositories call to deploy to Cloudflare. Only the current `main` branch is supported; fixes ship there and reach every repository that calls it.

## Reporting a vulnerability

Please report privately through GitHub: open the repository's **Security** tab and choose **Report a vulnerability** ([direct link](https://github.com/ry-ops/cf-deploy/security/advisories/new)). Don't open a public issue for anything that could be abused.

Helpful to include: which workflow, how a calling repository would trigger it, and what an attacker could do with it.

You can expect an acknowledgement from me within a few days. Once a fix is live you'll be credited in the advisory, unless you'd rather not be.

## In scope

- Anything that lets a pull request, a fork or Dependabot reach `CLOUDFLARE_API_TOKEN` or other secrets, or deploy.
- Inputs that let a calling workflow run commands it didn't intend.
- Actions these workflows use that aren't pinned, or could be swapped.

## Out of scope

- Problems in Cloudflare, Wrangler or the actions these workflows call: please report those to their maintainers.
- A calling repository's own build steps and secrets.
