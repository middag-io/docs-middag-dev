---
title: 'Generate PHP Reference Docs'
---

# Generate PHP Reference Docs

How a PHP library of the MIDDAG ecosystem generates and publishes its reference documentation: class signatures, method parameters, return types and inheritance trees. What this hub publishes is in [Documentation publication](/libraries/reference/publication#generated-api-reference).

## Tooling

| Language | Standard tool                        | Notes                                                              |
| -------- | ------------------------------------ | ------------------------------------------------------------------ |
| PHP      | [phpDocumentor](https://phpdoc.org/) | Doctum and Sami are not supported.                                 |
| JS/TS    | TypeDoc                              | Parallel standard for JavaScript and TypeScript; not covered here. |

The library installs nothing for this. The reusable workflow runs phpDocumentor from a pinned container image, with no network access, so the library needs no `require-dev` dependency, no `phpdoc.dist.xml` and no `make` or `composer` target. The output is never committed.

## 1. Add the reference job to the release workflow

CI generates the reference on each release, from the released tag, and publishes it as a versioned `xref` payload. An OSS library calls the reusable workflow `cloudflare-r2-reference-publish.yml` of [`middag-io/actions`](https://github.com/middag-io/actions), pinned to the `cloudflare-r2-reference-publish-v1` tag, from a job that runs after release-please:

```yaml
jobs:
  release-please:
    # ... the release-please job, with the outputs release-created and tag-name

  reference:
    needs: release-please
    if: ${{ !cancelled() && (needs.release-please.outputs.release-created == 'true' || (github.event_name == 'workflow_dispatch' && inputs.reference-tag != '')) }}
    permissions:
      contents: read
    uses: middag-io/actions/.github/workflows/cloudflare-r2-reference-publish.yml@cloudflare-r2-reference-publish-v1
    with:
      generator: phpdocumentor
      ref: ${{ needs.release-please.outputs.tag-name || inputs.reference-tag }}
      source-paths: src
      write-manifest: false
    secrets:
      endpoint: ${{ secrets.CLOUDFLARE_R2_DOCS_PUBLISH_ENDPOINT }}
      access-key-id: ${{ secrets.CLOUDFLARE_R2_DOCS_PUBLISH_ACCESS_KEY_ID }}
      secret-access-key: ${{ secrets.CLOUDFLARE_R2_DOCS_PUBLISH_SECRET_ACCESS_KEY }}
```

| Input            | Value                     | Why                                                                                                                                                                              |
| ---------------- | ------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `generator`      | `phpdocumentor`           | The PHP generator.                                                                                                                                                               |
| `ref`            | the release tag           | The tag to check out and document. The version (`1.2.3` from `v1.2.3`) is read from it.                                                                                          |
| `source-paths`   | `src`                     | The directories phpDocumentor reads, relative to the project directory, separated by commas or new lines. No configuration file is needed; delete an old `phpdoc.dist.xml` or `phpdoc.xml`, because phpDocumentor still reads one that is present. |
| `write-manifest` | `false`                   | The package manifest belongs to the docs publication of the library; the reference job uploads the version objects only.                                                        |

The bucket comes from the variable `CLOUDFLARE_R2_DOCS_PUBLISH_BUCKET`. Set it on each calling repository, not on the organization: an organization variable would also reach private and internal repositories, and this workflow publishes to a public bucket. The three secrets are passed one line each, never with `secrets: inherit`. The workflow fails unless the calling repository is public. Read the [component README](https://github.com/middag-io/actions/tree/main/cloudflare-r2-reference-publish) for the other inputs (`working-directory`, `config`, `dry-run`, `runner`).

## 2. Republish a release

To publish the reference of an existing release again (a retry, or a backfill of an older tag), give the release workflow a `workflow_dispatch` input with the tag, and pass it as `ref`, as in the `if` and `ref` above:

```yaml
on:
  workflow_dispatch:
    inputs:
      reference-tag:
        description: Existing release tag whose API reference to publish again. Empty runs release-please only.
        type: string
        required: false
        default: ""
```

To check what a run would upload without credentials, call the workflow with `dry-run: true`: it generates the reference and lists the object keys, with no upload.

## 3. Where it lands

| Library  | Bucket                | Reaches this hub                                                                                                      |
| -------- | --------------------- | --------------------------------------------------------------------------------------------------------------------- |
| OSS      | `middag-docs-public`  | Yes: the `@api` surface.                                                                                              |
| Internal | `middag-docs-private` | Only the types the hub publishes for that library; see [Documentation publication](/libraries/reference/publication). |

There is no reference site per library: this hub aggregates the public payloads.

## 4. Read the published reference

The hub copies each declared `xref` channel to `/api/{repo}/{segment}/`, as the generator produced it. A library reaches it only when `hub.config.json` declares `"xref"` in its `kinds`.

| Library                | API reference                                          |
| ---------------------- | ------------------------------------------------------ |
| `middag-php-ui`        | <a href="/api/middag-php-ui/latest/">Latest</a>        |
| `middag-php-wordpress` | <a href="/api/middag-php-wordpress/latest/">Latest</a> |

## Out of scope

- TypeScript and JavaScript reference docs (TypeDoc).
- API specifications (OpenAPI, JSON Schema).
- End-user product documentation.
