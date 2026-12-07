---
name: scoop-manifests
description: Create, update, and review Scoop manifests in this repository. Use whenever working on JSON files under bucket/ or archive/, especially architecture, checkver, and autoupdate fields.
---

# Scoop manifests

Follow `app-name.template.json` and existing manifests in `bucket/`, while keeping each manifest as simple as the upstream release layout permits.

## Scoop documentation

The `wiki/` directory is a local checkout of Scoop's wiki and contains the authoritative documentation, manifest reference, autoupdate guidance, and best practices. Consult the relevant pages there when creating or reviewing manifests, especially:

- `wiki/App-Manifests.md`
- `wiki/App-Manifest-Autoupdate.md`
- `wiki/Creating-an-app-manifest.md`
- `wiki/Pre-Post-(un)install-scripts.md`
- `wiki/Persistent-data.md`

Prefer this repository-local documentation over assumptions about Scoop behavior. The wiki checkout may predate the installed Scoop release; confirm changed behavior against the matching local Scoop source and release notes, especially the Scoop 0.6.0 GitHub checkver and metadata changes documented below.

## Property placement and architecture

- Scoop's `architecture` blocks select instructions according to the host architecture; they do not merely document a binary's PE machine type.
- **Check host-architecture selection for every manifest, even when there is only one asset.** A top-level `url`/`hash` is not an x64 declaration: Scoop may select it on 32-bit and ARM64 hosts too. Put a Windows x64-only asset under `architecture.64bit` (`url` and `hash`), and put its update URL under `autoupdate.architecture.64bit`. Do this even if the manifest has no other architecture blocks. An x64 filename or PE machine type is a reason to investigate compatibility, not proof that Scoop will reject unsupported hosts automatically.
- Put properties at the highest shared level that is valid. Keep a URL and hash at the top level **only when that same asset actually works on every host architecture Scoop would select it for**. For example, an x86 application that runs on both 32-bit and 64-bit Windows through WOW64 can use a top-level URL; do not restrict it to `architecture.32bit` based on PE type alone. Use architecture blocks to prevent unsupported hosts from receiving an asset.
- Keep `architecture` entries limited to values that genuinely differ by architecture, typically `url` and `hash`.
- Keep `extract_dir`, `extract_to`, `bin`, `shortcuts`, and similar properties at the top level when their values are identical for every architecture; move them into architecture only when paths or layouts differ.
- Support every Windows architecture for which upstream publishes or explicitly supports a working asset, including ARM64 and 32-bit.
- Verify each distributed binary's architecture directly rather than inferring it from the asset name or release text. For Windows executables, inspect the PE machine type with a suitable tool such as `dumpbin /headers` or by reading the PE header; inspect executables inside archives as needed. Treat this as separate from deciding which host architectures can run the program.
- Do not expose GUI-only applications through `bin`. For CLI-first applications, do not add a redundant Start Menu shortcut unless it has real value.

## Version checks

Always use explicit GitHub mode when the version source is GitHub, so Scoop can manage API authentication. Use `checkver.github`, not `checkver.url`, for GitHub repository or API URLs. The shorthand `"checkver": "github"` remains valid when `homepage` is the repository URL.

```json
"checkver": {
    "github": "https://github.com/owner/repo"
}
```

In Scoop 0.6.0, a repository URL selects release-page HTML without a token and the GitHub API with a token. API mode defaults to `jsonpath: "$.tag_name"` and `regex: "(?:v|V)?([\\d.-]+)"`; HTML mode defaults to `/releases/tag/(?:v|V)?([\d.-]+)`. A custom regex containing HTML paths or attributes will fail against an extracted API tag. For custom tag checks, prefer an explicit API endpoint, JSONPath, and tag-only regex so the response format does not depend on authentication:

```json
"checkver": {
    "github": "https://api.github.com/repos/owner/repo/releases/latest",
    "jsonpath": "$.tag_name",
    "regex": "^product-v([\\d.]+)$"
}
```

For release lists, nightly tags, or asset-derived versions, preserve the intended endpoint and explicitly select its fields rather than accepting the single-release default `$.tag_name`. For example:

```json
"checkver": {
    "github": "https://api.github.com/repos/owner/repo/releases",
    "jsonpath": "$[*].tag_name",
    "regex": "(?<![\\w.-])product-v([\\d.]+)(?![\\w.-])"
}
```

JSONPath returns a bare value for a single result and serialized JSON for multiple results; do not require surrounding JSON quotes in a regex that must support both. For asset-derived versions, select `$[*].assets[*].browser_download_url` and preserve the named captures needed by autoupdate. GitHub Actions workflow endpoints can also use `github` with an explicit JSONPath such as `$.workflow_runs[0].id`.

For `checkver.script`, Scoop 0.6.0 skips the default GitHub JSONPath but still applies its default regex unless overridden. Supply an explicit regex for structured script output; any explicitly configured JSONPath applies to the script's output, not its input. Scripts now run even when the URL fetch fails, so scripts that consume `$page` must reject missing or invalid input rather than emit a plausible fallback version.

Test custom GitHub checks both with a token and without one. Token sources, in precedence order, are `SCOOP_GH_TOKEN`, Scoop's `gh_token` configuration, `GH_TOKEN`, and `GITHUB_TOKEN`; clearing one environment variable may not disable API authentication. Keep test overrides process-local and never print tokens or change the user's configuration.

When release order is not reliable or version selection requires semantic comparison, use a short `checkver.script` to filter, cast versions to `[version]`, sort, and return the result rather than trusting feed order.

Keep regexes constrained to the intended tags or assets, escape literal filename dots such as `\.zip`, and use named captures when an asset variant must be carried into autoupdate as `$matchName`.

When creating a manifest with `checkver` and `autoupdate`, or changing its `version`, `url`, `hash`, `checkver`, `autoupdate`, or URL/hash architecture mapping, **always run `checkver.ps1 -Update -Force`**; a version-only check or schema validation is not a substitute. Do not rerun checkver for changes limited to unrelated fields such as `persist`, `notes`, `bin`, or `description`; test those changes directly instead. Before a required checkver run, ensure each URL has a corresponding nonempty `hash` entry. If the hash is not yet known, use a temporary 64-character zero placeholder (`"hash": "0000000000000000000000000000000000000000000000000000000000000000"`), one per URL for URL arrays or one in each architecture block with a URL. An empty string (`"hash": ""`) does not work: Scoop treats it as missing and may try to update a nonexistent `architecture` block. Confirm that checkver replaces every placeholder; review the resulting version, URL, hash, and diff. Never leave placeholder hashes in a finished manifest.

For checkver-only compatibility maintenance that intentionally retains the recorded package versions, run the required forced autoupdate on temporary copies of the changed manifests. Review the generated versions, URLs, captures, and independently verified hashes without importing unrelated version bumps into the working manifests. Remove only test-created temporary files and cache entries afterward.

For manifests intentionally pinned to a particular version, omit both `checkver` and `autoupdate`. Add concise `notes` explaining a non-obvious pin. Sometimes this is because the upstream release is old and we no longer expect it to be updated; sometimes it is because we intentionally want to avoid newer releases. In this latter case, include the version number in the manifest name following the Scoop Versions bucket convention: `<manifest-name><major>` with no separator, e.g. `appname2` for a manifest pinned to version 2.x.

Scoop 0.6.0 resolves `app@version` using the optional SQLite cache (disabled by default), then bucket Git history (`use_git_history`, enabled by default), then autoupdate generation as a fallback. No manifest conversion is needed. Do not replace intentionally maintained versioned manifests with `app@version` installs: a forced update of an `@version` pin now upgrades to bucket HEAD.

## Autoupdate hashes

Before drafting or changing a manifest, inspect all release assets for upstream-published checksum or signature files. Match each checksum to its exact asset and architecture.

Do not extract autogenerated hashes from a GitHub Releases page. Only use a GitHub-hosted checksum when the package author has explicitly published it as an independent release artifact or included it in the PR description. GitHub API-generated asset `digest` values and hashes merely displayed by GitHub are not upstream-published checksums.

Use qualifying published checksums whenever available. Put shared hash configuration at the top of `autoupdate` when it applies to every configured architecture:

```json
"hash": {
    "url": "$url.sha256"
}
```

or:

```json
"hash": {
    "url": "$baseurl/SHA256SUMS"
}
```

Otherwise, put `hash` in the matching architecture block, including for single-architecture manifests. Do not duplicate identical configuration across architectures. If upstream publishes no qualifying checksum, omit hash-source configuration and compute or verify the hash from the downloaded asset. Scoop's implicit GitHub hash mode may use API asset digests during autoupdate, even without an explicit hash configuration; independently download and hash the exact asset rather than treating that result as an upstream checksum or sufficient verification. Do not explicitly configure `hash.mode: "github"` to bypass this policy, even though Scoop 0.6.0 now permits it in the schema. Always inspect any qualifying checksum file, verify it against the download, and test autoupdate.

## Runtime dependencies

Do not rely only on running the executable to detect Microsoft Visual C++ runtime dependencies: an already-installed redistributable masks the requirement. Inspect the executable's dynamically linked libraries from a Git Bash/MSYS shell instead:

```shell
ldd ./program.exe | grep VCRUNTIME
```

Do not assume empty or obviously incomplete `ldd` output proves that no runtime is needed. Older Windows GUI executables may show only the WOW64 loader chain. In that case inspect the PE import table with another available tool, such as `dumpbin /dependents`, and look for `VCRUNTIME`, `MSVCP`, `MSVCR`, or UCRT imports.

For example, output such as the following confirms a dependency on the Visual C++ runtime:

```text
VCRUNTIME140.dll => /c/WINDOWS/SYSTEM32/VCRUNTIME140.dll (0x7ffd28800000)
```

When a `VCRUNTIME` dependency resolves from Windows/System32, recommend the current runtime through `suggest` rather than scripting its installation:

```json
"suggest": {
    "vcredist": "extras/vcredist2022"
}
```

Do not add the suggestion when the package ships and resolves its own runtime DLLs. Only add suggestions for dependencies that are actually required or materially useful. Check for other material runtime requirements too, such as WebView2, Java, or an Android SDK, and use the appropriate bucket manifest.

For an app that requires an external Java runtime, use one `JRE` suggestion pointing to the Temurin JRE for the documented minimum Java version, rather than listing several alternative runtimes. For a Java 8 minimum:

```json
"suggest": {
    "JRE": "java/temurin8-jre"
}
```

Use the corresponding versioned manifest for a higher minimum (for example, `java/temurin17-jre` for Java 17). If upstream documents a hard minimum newer than Java 8, briefly state it in `notes` (for example, `"Requires Java 17 or later."`). No version note is needed for the Java 8 baseline.

## Extraction and filenames

- Always prefer an upstream standalone binary or portable archive over an installer. If a new package is available only through executable installers, stop and ask the user for confirmation before continuing to create the manifest.
- Prefer Scoop's native `extract_dir`, `extract_to`, and MSI extraction behavior over custom extraction scripts.
- Scoop 0.6.0 writes its metadata as `scoop-manifest.json` and `scoop-install.json`, and reads legacy unprefixed filenames as a fallback for existing installs. App-shipped `manifest.json` and `install.json` no longer require `extract_to` solely to avoid a metadata collision. Keep `extract_to` when the layout actually requires it. When scripts need Scoop metadata, prefer `installed_manifest` and `install_info` over hard-coded filenames so legacy installs remain readable.
- For archives served through a query-string URL such as `https://example.org/download/?f=app-1.0.zip`, Scoop derives the local filename from the URL path (`download`), not the `f` parameter. Without a `.zip` filename, it may download and verify the archive but skip extraction, leaving the installation incomplete. Append a filename fragment (`#/app-1.0.zip`) to both the manifest URL and its autoupdate URL template; verify with a real install, not just a successful hash check or `checkver` run.
- Rename a downloaded executable with a URL fragment such as `#/program.exe` instead of adding a rename script or an unnecessarily complex aliased `bin` entry. Do not add a URL fragment when the upstream URL already downloads the file under the desired name.
- Put an architecture-dependent `extract_dir` in each architecture entry, but do not duplicate an invariant `extract_dir` in `autoupdate`.

## Scripts and persistence

- Use the simplest suitable script property. Prefer a concise `pre_install` command over an `installer.script` wrapper for one-step preparation.
- Write idiomatic PowerShell: pipeline objects, use `-ErrorAction Ignore` for expected missing paths, and use `-Force` where replacement is intended. Avoid redundant existence checks and loops.
- Account for global installs when scripts use registry hives or user-specific paths; select HKLM instead of HKCU where appropriate.
- This repository intentionally differs from upstream Scoop guidance for data naturally written outside the install directory, such as under `%LOCALAPPDATA%`, `%APPDATA%`, or the user profile. Prefer the simplest mechanism that preserves data: leave such files where the program naturally creates them, and do not relocate or junction them into Scoop-managed persistence directories.
- When a program naturally creates persistent files outside the install directory, document the paths and behavior in the final report or PR notes so they are known if the manifest is later contributed upstream.
- Test persistence inside the install directory against the application's actual write behavior. Distinguish replacing a file, such as writing a temporary file and renaming it over the original, from opening the same file with truncation and rewriting it. A hardlink survives an in-place truncate/rewrite such as `fopen(..., "wb")`, but it does not preserve a file that the application replaces with a new filesystem entry. Copy replacement-written files during install/uninstall and overwrite deliberately.
- Keep JSON script structure valid: `installer`, `uninstaller`, and hook properties must have the exact scalar/array/object shape Scoop expects.

## Metadata and user experience

- Write concise, neutral descriptions rather than marketing copy or exhaustive feature lists, and end them with a period.
- When compatible with the above, prefer the app's own description of itself over a third-party summary. Avoid repeating the app name in the description.
- Treat catalog- or hosting-level license metadata as a lead rather than definitive evidence. It may aggregate licenses from bundled libraries or be stale. Inspect the application's primary license file and account for materially bundled components before selecting the manifest license.
- For GitHub-hosted packages, prefer a non-GitHub product homepage whenever one exists and is authoritative. Otherwise use the source repository. Avoid unnecessary trailing slashes.
- Add `notes` when packaging one of several non-obvious upstream variants or when users need essential post-install context.

## Source availability

- Clone the authoritative source repository locally, or reuse an existing local checkout; do not explore a Git repository through web pages or raw-file HTTP requests.
- Use `gh release view`, `gh api`, or `gh pr view` for GitHub release, asset, and PR metadata. Never fetch GitHub pages with general purpose web page tooling. Inspect repository files, commits, and diffs locally.

## Running checkver

Run Scoop's `checkver.ps1` from the repository root to verify version detection and update a manifest:

```powershell
$app = "manifest-name"
& "$env:USERPROFILE\scoop\apps\scoop\current\bin\checkver.ps1" -App $app -Dir .\bucket\ -Update -Force
```

Set `$app` to the manifest name without the `.json` extension. Run this command for new manifests and release/update-field changes listed above, even when the recorded version is current; skip it for unrelated changes such as persistence alone. Before running, make sure each URL has a corresponding nonempty `hash` entry (use the temporary zero placeholder above if necessary). Confirm that every placeholder was replaced, review the resulting diff, and verify each hash is for the exact release asset. A separate version-only check may supplement, but never replace, a required update run.

## Workflow

1. Inspect `app-name.template.json` and a few comparable manifests.
2. Inspect the latest upstream release, all asset names (including checksum/signature files), archive layout, and license.
3. Use the standard GitHub checkver unless upstream naming makes it unsuitable.
4. Determine which Windows host architectures can run each asset, then verify that Scoop's top-level versus `architecture` URL selection matches that support. For x64-only assets, require `architecture.64bit` and matching `autoupdate.architecture.64bit`, even in single-architecture manifests; keep invariant properties at the top level.
5. Validate JSON, the downloaded asset hash, archive paths, and checkver extraction. Schema validation alone does not detect an x64-only URL accidentally exposed at the top level.
6. Preserve repository-required file formatting, including CRLF line endings in this repository.
7. Run the repository test suite from the repository root after making changes:

   ```powershell
   .\bin\test.ps1
   ```

   Investigate and report any failures. Do not suppress or fix unrelated failures without the user's approval.
8. Do not modify unrelated uncommitted files.
9. As the last step in verification, when practical, perform a real local Scoop install and uninstall. Confirm with the user before proceeding to this step. Schema validation does not detect host-architecture selection errors, extraction mistakes, broken shortcuts, or persistence setup failures. Check whether the app was already installed before testing and never uninstall or overwrite a pre-existing user installation.
10. Clean only artifacts created by the test. A normal uninstall retains persisted data and download cache entries, so remove those test-created items as well as confirming that the app directory and shortcut are gone.

## Hosting-specific guidance

When upstream uses SourceForge, read [sourceforge.md](sourceforge.md) in full before researching or drafting the manifest.
