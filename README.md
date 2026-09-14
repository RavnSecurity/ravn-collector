# Your Ravn collector

This repository is a **collector**. It runs in your GitHub account, reads the
platforms you point it at using credentials you control, and produces a **signed,
independently verifiable** summary of your track record.

Ravn approves which versions of the collector are acceptable. Ravn does not run
it, and never sees what goes into it.

## Ravn never gets your tokens

Your credentials live in **this repository's** encrypted secret store. They are
read by the runner, inside your own account, and nothing but aggregates ever
leaves it. No token, no repository name, no report body.

The only thing Ravn receives is the bundle — and only when you upload it.

## Use it

1. **Fork this repository.** Easiest from the Ravn portal, which does it for you
   and prepares it; you can also press *Fork* here and do the rest by hand.
2. **Enable Actions.** GitHub disables them on every new fork and shows a button
   on the Actions tab. Press it.
3. **Add your secrets** — Settings → Secrets and variables → Actions, or `gh`:

   | | |
   | --- | --- |
   | `RAVN_READONLY_TOKEN` | A fine-grained, **read-only** GitHub PAT. [Create one](https://github.com/settings/personal-access-tokens/new) |
   | `H1_API_IDENTIFIER` | Your HackerOne **username** — the handle you log in with |
   | `H1_API_TOKEN` | The token's value. [Create one](https://hackerone.com/settings/api_token/edit) |

   ❗`H1_API_IDENTIFIER` is your **username**, not the name you gave the token.
   The variable name is misleading and is kept only because changing it would
   invalidate every approved collector version. HackerOne has two APIs: the
   program-side one wants a token name, and the one this collector calls wants
   your handle.

4. **Choose what you share — in the Ravn portal, not here.** There is no config
   file in this repository. You build it when you register this repo, and the run
   fetches it over an authenticated channel.
5. **Run it.** Actions → *Generate Ravn Attestation* → *Run workflow*.
6. **Download `ravn-profile-bundle.json`** from the run's artifacts, read it, and
   upload it when you are satisfied.

## Why the result is trustworthy

Three links, each checkable by anyone — you do not have to take our word for any.

1. **The collector's identity cannot be forged.** The workflow calls Ravn's
   collector as a *reusable workflow*, so GitHub mints an OIDC token carrying a
   `job_workflow_ref` claim naming the collector file at an exact commit, and
   `attest-build-provenance` bakes that claim into the signing certificate.
2. **The code cannot drift from the claim.** The collector checks itself out at
   `github.job_workflow_sha` — the very commit the signed claim names.
3. **Approved versions are published.**
   [`approved-workflow-shas.txt`](https://github.com/RavnSecurity/ravn-actions/blob/main/approved-workflow-shas.txt)
   lists every collector commit Ravn trusts.

## Keep this repository public

A fork of a public repository is public, and that is deliberate. Attestations
produced in a **private** repository are not publicly readable — so the programs
you report to could not verify what this produces, and the signature would prove
nothing to them.

Nothing private lives here: this repository holds one workflow file, and your
secrets are in GitHub's encrypted secret store, which is not part of it.

## What you agreed to stays checkable

The run **prints the resolved config to the log before collecting anything**, and
embeds it inside the signed digest. What you chose to withhold travels inside the
signature too — so a reviewer can see the shape of your disclosure, and that
choice stays yours.
