# Lokex CLI: Content exchange tool for Lokalise

![GitHub Release](https://img.shields.io/github/v/release/bodrovis/lokex-cli)
![CI](https://github.com/bodrovis/lokex-cli/actions/workflows/ci.yml/badge.svg)
[![Code Coverage](https://qlty.sh/gh/bodrovis/projects/lokex-cli/coverage.svg)](https://qlty.sh/gh/bodrovis/projects/lokex-cli)
[![Maintainability](https://qlty.sh/gh/bodrovis/projects/lokex-cli/maintainability.svg)](https://qlty.sh/gh/bodrovis/projects/lokex-cli)
[![GitHub Downloads](https://img.shields.io/github/downloads/bodrovis/lokex-cli/total)](https://github.com/bodrovis/lokex-cli/releases)

`lokex-cli` is a focused CLI built specifically for **file exchange with Lokalise** on top of [`lokex`](https://github.com/bodrovis/lokex).

It is intentionally narrow in scope and focuses on file-oriented workflows: uploading files, downloading files, and generating upload manifests from local project structures.

The CLI is optimized for import/export workflows and direct access to file-related API parameters, without trying to cover the full Lokalise feature set.

> If you need a broader Lokalise command set, use the [official CLI instead](https://github.com/lokalise/lokalise-cli-2-go).

## Installation

There are several ways to install `lokex-cli`, depending on your
environment.

### Download prebuilt binaries

Download the latest release for your OS and architecture from the [Releases page](https://github.com/bodrovis/lokex-cli/releases).

### Linux / macOS (install script)

```bash
curl -fsSL https://raw.githubusercontent.com/bodrovis/lokex-cli/master/install.sh | sh
```

Install a specific version:

```bash
VERSION=0.2.0 curl -fsSL https://raw.githubusercontent.com/bodrovis/lokex-cli/master/install.sh | sh
```

Install to a custom directory:

```bash
INSTALL_DIR="$HOME/.local/bin" curl -fsSL https://raw.githubusercontent.com/bodrovis/lokex-cli/master/install.sh | sh
```

### Windows (PowerShell)

```powershell
$script = "$env:TEMP\install-lokex.ps1"
Invoke-WebRequest "https://raw.githubusercontent.com/bodrovis/lokex-cli/master/install.ps1" -OutFile $script
powershell -ExecutionPolicy Bypass -File $script
```

Install a specific version:

```powershell
powershell -ExecutionPolicy Bypass -File $script -Version 0.2.0
```

Install to a custom directory:

```powershell
powershell -ExecutionPolicy Bypass -File $script -InstallDir "$env:LOCALAPPDATA\Programs\lokex-cli\bin"
```

### GitHub Actions

Install `lokex-cli` in workflows using the [install-lokex-cli action](https://github.com/bodrovis/install-lokex-cli).

Example:

``` yaml
steps:
  - uses: bodrovis/install-lokex-cli@v1
  - run: lokex-cli version
```

## Documentation

Detailed command docs are generated in:

- [`docs/lokex-cli_upload.md`](https://github.com/bodrovis/lokex-cli/blob/master/docs/lokex-cli_upload.md)
- [`docs/lokex-cli_download.md`](https://github.com/bodrovis/lokex-cli/blob/master/docs/lokex-cli_download.md)
- [`docs/lokex-cli_manifest_generate.md`](https://github.com/bodrovis/lokex-cli/blob/master/docs/lokex-cli_manifest_generate.md)

Those files list all supported flags for each command.

## Global flags

Global flags configure access to Lokalise and shared CLI behavior.

> [Find the full list of global flags in the docs](https://github.com/bodrovis/lokex-cli/blob/master/docs/lokex-cli.md).

### Required for upload and download

The `upload` and `download` commands require:

* `--token`
* `--project-id`

Example:

```bash
lokex-cli download \
  --token YOUR_TOKEN \
  --project-id YOUR_PROJECT_ID \
  --format json
```

These values can also be provided through environment variables or the YAML config file.

The `manifest generate` command works entirely with local files and does not access the Lokalise API. It does not require `--token` or `--project-id`.

For example:

```bash
lokex-cli manifest generate \
  --path ./locales \
  --name-pattern "{lang}/{name}.{ext}"
```

## Download examples

### Basic download

```
lokex-cli download \
  --token YOUR_TOKEN \
  --project-id YOUR_PROJECT_ID \
  --format json
```

This downloads files from Lokalise and extracts them into `./locales` by default.

### Download into a custom directory

```
lokex-cli download \
  --token YOUR_TOKEN \
  --project-id YOUR_PROJECT_ID \
  --format json \
  --out ./tmp/locales
```

### Async download flow

```
lokex-cli download \
  --token YOUR_TOKEN \
  --project-id YOUR_PROJECT_ID \
  --format json \
  --async
```

### Download with extra API parameters

```
lokex-cli download \
  --token YOUR_TOKEN \
  --project-id YOUR_PROJECT_ID \
  --format json \
  --original-filenames \
  --filter-langs en,fr,de \
  --include-tags mobile,release
```

## Upload examples

### Basic upload

```
lokex-cli upload \
  --token YOUR_TOKEN \
  --project-id YOUR_PROJECT_ID \
  --filename locales/en.json \
  --lang-iso en
```

### Upload and wait until processing finishes

```
lokex-cli upload \
  --token YOUR_TOKEN \
  --project-id YOUR_PROJECT_ID \
  --filename en.json \
  --lang-iso en \
  --poll
```

### Upload with extra import options

```
lokex-cli upload \
  --token YOUR_TOKEN \
  --project-id YOUR_PROJECT_ID \
  --filename en.json \
  --lang-iso en \
  --replace-modified \
  --convert-placeholders \
  --tags backend,release
```

## Batch upload via manifest

The `upload` command supports batch uploads using a JSON manifest file:

```
lokex upload --manifest path/to/manifest.json
```

When `--manifest` is provided:

* Upload parameters are taken from the manifest file
* CLI upload flags (e.g. `--filename`, `--lang-iso`, etc.) are ignored
* Global options `--token` and `--project-id` are still used (and can be read from ENV or YAML file)

### Manifest format

The manifest is a JSON file with the following structure:

```json
{
  "items": [
    {
      "params": {
        "filename": "locales/en.json",
        "lang_iso": "en"
      }
    },
    {
      "params": {
        "filename": "locales/%LANG_ISO%.json",
        "lang_iso": "de"
      },
      "src_path": "./de.json"
    }
  ]
}
```

Fields:

* `items` — list of upload entries

Each item contains:

* `params` *(required)* — key-value map of upload parameters (same as single upload API)
  * Must include at least:
    * `filename`
    * `lang_iso`
* `src_path` *(optional)* — local file path to read file contents from

### File resolution

* If `src_path` is provided:
  * File contents are read from this path
* If `src_path` is not provided:
  * The uploader attempts to read file contents from `params.filename`

Note on relative raths:

* `src_path` is resolved relative to the directory of the manifest file
* Absolute paths are used as-is

Example:

```
/configs/batch/manifest.json
/configs/batch/de.json
```

```json
{
  "src_path": "de.json"
}
```

Will resolve to:

```
/configs/batch/de.json
```

### Behavior

* All uploads are started in parallel (up to parallel 6 requests)
* If `--poll` is enabled:
  * The command waits for all uploads to complete
* If `--poll` is disabled:
  * The command returns immediately after starting uploads

### Output

Each item produces its own result:

* Success:
  * `Upload started` or `Upload completed`
* Failure:
  * `Upload failed` with error details

At the end, a summary is printed:

```
Batch summary: total=N success=X failed=Y
```

### Error handling

* Errors are reported per item
* The command does not fail on partial errors
* Only fatal batch-level errors (e.g. invalid manifest, request failure) cause the command to exit with error

## Uploads: `filename` and `src-path`

For most uploads, you only need `--filename`.

Example:

```bash
lokex-cli upload \
  --token YOUR_TOKEN \
  --project-id YOUR_PROJECT_ID \
  --filename ./locales/en.json \
  --lang-iso en
```

That is totally fine.

If needed, you can also set `--src-path` explicitly to tell the CLI where to read the local file from, while keeping a different filename for Lokalise:

```
lokex-cli upload \
  --token YOUR_TOKEN \
  --project-id YOUR_PROJECT_ID \
  --filename en.json \
  --src-path ./locales/en.json \
  --lang-iso en
```

### About data

The upload API supports a `data` field.

You can pass it with:

```
--data BASE64_ENCODED_CONTENT
```

But in normal usage you usually do not need this.

If `data` is not provided, lokex-cli reads the file from disk and prepares the payload for you automatically.

So the normal upload flow is:

- provide `--filename`
- optionally provide `--src-path`
- provide `--lang-iso`
- let the tool read and encode the file itself

## Generate upload manifests

Use `manifest generate` to scan local translation files and create a manifest for batch uploads.

The generated manifest can then be passed to `upload`:

```bash
lokex-cli upload --manifest ./lokex-manifest.json
```

For example, given:

```text
locales/
├── de/
│   └── common.json
├── en/
│   └── common.json
└── fr/
    └── common.json
```

generate a manifest with:

```bash
lokex-cli manifest generate --path ./locales --name-pattern "{lang}/{name}.{ext}"
```

The resulting manifest contains the detected source path, filename, and language for every matching file:

```json
{
  "items": [
    {
      "params": {
        "filename": "common.json",
        "lang_iso": "de"
      },
      "src_path": "locales/de/common.json"
    }
  ]
}
```

Source paths in the manifest are stored relative to the manifest file location when possible. If the source and manifest are on different filesystem volumes, an absolute source path is used instead.

### Path patterns

Use `--name-pattern` to describe how translation files are organized.

Patterns can contain named placeholders. The built-in placeholders are `{lang}`, `{name}`, and `{ext}`, but custom placeholders are also supported.

For example:

```text
{lang}/{name}.{ext}
```

matches:

```text
en/common.json
```

and captures:

```text
lang = en
name = common
ext = json
```

Neither `{name}` nor `{ext}` is required. A layout where filenames contain only the language can be described as:

```text
{lang}.{ext}
```

which matches files such as:

```text
en.json
de.json
fr.json
```

Patterns also support glob wildcards:

| Pattern  | Meaning                                        |
| -------- | ---------------------------------------------- |
| `*`      | Matches within a single path segment           |
| `**`     | Matches across any number of directories       |
| `{name}` | Captures a path value that can be reused later |

For example:

```text
**/locales/{lang}.{ext}
```

can match:

```text
apps/mobile/locales/en.json
packages/shared/locales/de.json
locales/fr.json
```

A globstar can also be used between path components:

```text
**/locales/**/{lang}.{ext}
```

which can match both:

```text
apps/mobile/locales/de.json
locales/web/en.json
```

### Custom placeholders

Custom placeholders are useful for monorepos.

Given:

```text
apps/
├── mobile/
│   └── locales/
│       └── de.json
└── web/
    └── locales/
        └── en.json
```

you can capture the application name:

```bash
lokex-cli manifest generate --path ./apps --name-pattern "{app}/locales/{lang}.{ext}" --filename-pattern "{app}/{lang}.{ext}"
```

Here, `{app}` is a custom placeholder. It is captured from the source path and reused when generating the filename.

The resulting filenames are:

```text
mobile/de.json
web/en.json
```

Custom placeholders can be combined with globstars:

```bash
lokex-cli manifest generate --path . --name-pattern "**/apps/{app}/locales/{lang}.{ext}" --filename-pattern "{app}/{lang}.{ext}"
```

### Filename patterns

Use `--filename-pattern` to control the filename stored in each manifest item.

Its default value is:

```text
{name}.{ext}
```

Any placeholder captured by `--name-pattern` can be used in `--filename-pattern`.

For example:

```bash
lokex-cli manifest generate --path ./apps --name-pattern "{app}/locales/{lang}/{name}.{ext}" --filename-pattern "{app}/{name}.{ext}"
```

A filename pattern cannot use a placeholder that is not provided by the name pattern, except `{lang}` when `--base-lang` is used.

### Base language

If the source paths do not contain a language, use `--base-lang`.

For example:

```text
locales/
├── common.json
└── errors.json
```

can be processed with:

```bash
lokex-cli manifest generate --path ./locales --name-pattern "{name}.{ext}" --base-lang en
```

All matching files receive:

```json
"lang_iso": "en"
```

### Language mapping

Use `--language-mapping` to map detected language codes to different Lokalise language codes.

For example:

```bash
lokex-cli manifest generate --path ./locales --name-pattern "{lang}/{name}.{ext}" --language-mapping "[{\"original_language_iso\":\"en\",\"custom_language_iso\":\"en-US\"}]"
```

Language mapping changes the generated `lang_iso` value. It does not change the original value captured by `{lang}` when that placeholder is used in `--filename-pattern`.

For example, with:

```text
en/common.json
```

and:

```text
--filename-pattern "{lang}/{name}.{ext}"
```

the generated values can be:

```json
{
  "filename": "en/common.json",
  "lang_iso": "en-US"
}
```

### Excluding files

Use `--exclude-pattern` to skip files. The option can be specified multiple times.

For example:

```bash
lokex-cli manifest generate --path ./locales --name-pattern "{lang}/{name}.{ext}" --exclude-pattern "**/*.test.json"
```

### Output

By default, the manifest is written to:

```text
./lokex-manifest.json
```

Choose another location with `--out`:

```bash
lokex-cli manifest generate --path ./locales --name-pattern "{lang}/{name}.{ext}" --out ./tmp/upload-manifest.json
```

Use `--out -` to write only the generated JSON to standard output:

```bash
lokex-cli manifest generate --path ./locales --name-pattern "{lang}/{name}.{ext}" --out -
```

This makes it possible to pipe the manifest to another command without additional status output.

## Passing arrays and JSON via CLI

Some flags accept arrays (lists of values) or structured JSON. Here is how to pass them in a shell.

### String arrays

Flags like `--filter-langs`, `--include-tags`, etc. accept multiple values.

You can pass them in two ways:

#### Comma-separated

```
lokex-cli download \
  --format=json \
  --filter-langs=en,fr,de \
  --include-tags=mobile,web
```

#### Repeated flags

```
lokex-cli download \
  --format=json \
  --filter-langs=en \
  --filter-langs=fr \
  --filter-langs=de
```

### JSON arrays

Some flags like `--language-mapping` expect structured JSON (array of objects).

Example:

```
lokex-cli download \
  --format=json \
  --language-mapping='[
    {"lang_iso":"en","custom_iso":"en_US"},
    {"lang_iso":"pt","custom_iso":"pt_BR"}
  ]'
```

**Important notes**:

- Always wrap JSON in quotes ('...') to prevent the shell from interpreting it.
- On Windows (PowerShell), you may need to use double quotes:

```
--language-mapping "[{\"lang_iso\":\"en\",\"custom_iso\":\"en_US\"}]"
```

## Configuration via environment variables and YAML

In addition to CLI flags, `lokex-cli` can also read command defaults from:

- environment variables
- an optional YAML config file

### YAML file

Config file can be provided explicitly:

```
lokex-cli --config path/to/config.yaml <command>
```

If `--config` is not set, `lokex-cli` will try to automatically find a config file named `lokex.yaml` in the following locations:

- current working directory (`./lokex.yaml`)
- user config directory: `~/.config/lokex-cli/lokex.yaml`

If no config file is found, execution continues without error.

Command-specific options must be placed under the matching namespace:

- `download.*` for `lokex-cli download`
- `upload.*` for `lokex-cli upload`

Example:

```yaml
token: token
project-id: project-id

download:
  format: json
  out: ./tmp/locales
  async: true
  filter-langs:
    - en
    - fr
  include-tags:
    - mobile
    - release

upload:
  filename: en.json
  src-path: ./locales/en.json
  lang-iso: en
  poll: true
  replace-modified: true
  tags:
    - backend
    - release
```

### Environment variables

Environment variables follow the same logical keys as the YAML config, using the `LOKEX` env prefix.

```
LOKEX_TOKEN=token
LOKEX_PROJECT_ID=project-id
LOKEX_DOWNLOAD_FORMAT=json
LOKEX_DOWNLOAD_OUT=./locales
LOKEX_UPLOAD_FILENAME=en.json
LOKEX_UPLOAD_LANG_ISO=en
LOKEX_UPLOAD_POLL=true
```

### Precedence

If you pass a value explicitly as a CLI flag, it overrides the value from YAML or environment variables.

So the effective order is:

- explicit CLI flag
- environment variable / YAML config
- built-in default

## Testing

Run:

```
go test -count=1 ./... -shuffle=on -race
```

## Release verification

Each release includes additional verification artifacts:

* `*_checksums.txt` — SHA-256 checksums for all release files
* `*_checksums.txt.sigstore.json` — keyless Cosign signature bundle for the checksum file
* `*.sbom.json` — SPDX SBOM files generated for the release archives

GitHub Artifact Attestations are also published for release files and can be viewed on the [repository attestations page](https://github.com/bodrovis/lokex-cli/attestations).

To verify a release, install [Cosign](https://github.com/sigstore/cosign) and the [GitHub CLI](https://cli.github.com/), then download the release files.

Set the release tag you want to verify:

```bash
TAG="v0.3.0"
VERSION="${TAG#v}"
```

Download all assets for that release:

```bash
mkdir -p "lokex-cli-${TAG}"
cd "lokex-cli-${TAG}"

gh release download "$TAG" \
  --repo bodrovis/lokex-cli
```

Locate the checksum manifest:

```bash
CHECKSUMS_FILE="lokex-cli_${VERSION}_checksums.txt"
SIGNATURE_FILE="${CHECKSUMS_FILE}.sigstore.json"
```

First, verify that the checksum manifest was signed by the expected GitHub Actions workflow:

```bash
cosign verify-blob \
  --bundle "$SIGNATURE_FILE" \
  --certificate-identity "https://github.com/bodrovis/lokex-cli/.github/workflows/goreleaser.yml@refs/tags/${TAG}" \
  --certificate-oidc-issuer "https://token.actions.githubusercontent.com" \
  "$CHECKSUMS_FILE"
```

Then verify that the downloaded release files match the signed checksums:

```bash
sha256sum --check "$CHECKSUMS_FILE"
```

Finally, verify the GitHub Artifact Attestation for a release archive. For example, for the Linux x86-64 archive:

```bash
gh attestation verify \
  "lokex-cli_${VERSION}_Linux_x86_64.tar.gz" \
  --repo bodrovis/lokex-cli
```

All commands must complete successfully:

1. `cosign verify-blob` confirms that the checksum manifest was signed by the expected tagged GitHub Actions workflow.
2. `sha256sum` confirms that the downloaded release files have not been modified.
3. `gh attestation verify` confirms the provenance and integrity of the selected release artifact.

## License

(c) [Elijah S. Krukowski](https://bodrovis.tech). Licensed under BSD 3-Clause
