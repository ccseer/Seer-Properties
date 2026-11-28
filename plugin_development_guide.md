# Seer Property Plugin Development Specification & Reference Guide

This guide instructs AI Agents on how to develop and package custom **Property Plugins** for Seer, the Windows Quick Look tool.

> Shared Canonical v1 sections (Placeholders, File Matcher Tokens, `PACKAGE_README.md`, Flat ZIP packaging, and Optional Package Extras) are kept aligned with [`Seer-Controls/plugin_development_guide.md`](https://github.com/ccseer/Seer-Controls/blob/main/plugin_development_guide.md).

---

## 🔗 Reference Links

- **Official Documentation & AI Agent Prompt**: [https://1218.io/docs/seer/create-plugin.html#properties](https://1218.io/docs/seer/create-plugin.html#properties)
- **Property Plugins Repository**: [https://github.com/ccseer/Seer-Properties](https://github.com/ccseer/Seer-Properties)
- **Official Plugin Downloads**: [https://1218.io/docs/seer/download.html#properties](https://1218.io/docs/seer/download.html#properties)

---

## 🛠️ Property Plugin Architecture Overview

Property plugins extend Seer's file inspection capabilities. When a user opens the Properties inspector (via `Ctrl + I` or the inspector trigger on a previewed file or folder), matching property plugins extract and display structured metadata, attributes, and graphical scopes/charts.

### Execution Workflow

1. **Trigger**: The user opens the Properties inspector (`Ctrl + I`) on a previewed file or folder. Seer matches installed property plugins by extension or matcher token (`${type_file}`, `${type_folder}`, etc.).
2. **Launch**: Seer launches the helper inside a per-request directory with configured arguments, typically:
   `--input "${input_file}" --output "${output_file}" --output-dir "${output_dir}"` (omit `--output-dir "${output_dir}"` if the helper produces only the JSON file and no attachments).
3. **Execution & Deadlines**:
   - The helper inspects `${input_file}`.
   - If generating visual charts (e.g. PNG histograms or waveforms), save them only inside `${output_dir}`.
   - If using an internal query deadline, keep it strictly below the manifest `timeout_ms`: when `timeout_ms` expires or the user cancels/switches files, Seer terminates the helper's entire process tree.
4. **Atomic Output Publication**:
   - Seer expands `${output_file}` to `<requestDir>/<md5>` **without an extension**.
   - Validate that every output and attachment path is canonically contained inside `${output_dir}` and rejects any reparse-point/junction escape.
   - Write to a temporary staging file in the **same directory** (same volume) and atomically rename into place: publish **attachments first**, and publish **`<output-base>.json` (`${output_file}.json`) last**.
   - For helper-initiated scratch files unrelated to host output, prefer the helper executable's own directory (`GetModuleFileNameW`), fall back to `%TEMP%` (`GetTempPathW`) only if unwritable, and clean up all scratch files before exit. **Never** write output or temporary files next to `${input_file}`.
5. **Exit Code Policy**:
   - **Exit `0`** with valid Schema 1 JSON for all expected domain outcomes (e.g. unsigned binary, not a Git repository, inaccessible file, or bounded timeout returning an informative partial result).
   - Exit non-zero **only** for malformed invocations, output publication failure, or fatal errors with no meaningful result. (A non-zero exit causes Seer to wipe the request directory and discard all output.)

> [!CAUTION]
> - `${no_cache}` is **strictly forbidden** for property plugins (rejected at load time).
> - Never write host outputs outside `${output_dir}` or `<output-base>.json`, and never write temporary files next to `${input_file}`.
> - Seer skips Property dispatch for cloud placeholder files (such as dehydrated OneDrive files); always test against materialized local files.

> [!IMPORTANT]
> **Script Execution and Runtimes:**
> - Canonical v1 manifests require `command` to resolve to a Windows executable (`.exe`, `.com`, `.bat`, or `.cmd`); the host does **not** automatically wrap `.ps1` files. To run PowerShell, set `"command": "powershell.exe"` with `"arguments": ["-NoProfile", "-ExecutionPolicy", "Bypass", "-File", "my_property.ps1", ...]` and **do not** set `interpreter` (because `interpreter.entry` is prepended at `argv[1]` before `arguments`).
> - Use `interpreter: { "kind": "<name>", "entry": "<relative-script>" }` only for runtimes that accept the script path as `argv[1]` (such as `python.exe` or `node.exe`).
> - When `command` is a `.cmd` or `.bat` script, the host rejects launch if `command`, `interpreter.entry`, or any argument contains shell metacharacters (`&`, `|`, `<`, `>`, `"`, `\r`, `\n`).
> - Prefer delivering a standalone `.exe` so end users do not need external runtimes.

---

## 📄 Command-Line Placeholders & Matchers

### Command-Line Placeholders

| Placeholder | Description | Example |
| :--- | :--- | :--- |
| `${input_file}` | Absolute path of the inspected file or folder. | `C:\Repo\my_project` |
| `${output_file}` | Host-assigned base file path without extension (publish `<output-base>.json`). | `C:\Users\Name\...\md5_hash` |
| `${output_dir}` | Host-assigned temporary directory for attachments (charts, images). Required when emitting attachments. | `C:\Users\Name\...\request_dir` |
| `${use_backslash}` | Optional standalone directive to format path separators using Windows native backslashes (`\`). Stripped before launch. | `${use_backslash}` |
| `${seer_dir}` | Directory containing `Seer.exe`, expanded with native separators and **no** trailing separator (`C:\Program Files\Seer`). Insert the separator yourself before a relative path. | `C:\Program Files\Seer` |
| `${seer_exe}` | Absolute path to `Seer.exe`. | `C:\Program Files\Seer\Seer.exe` |
| `${7z}` | Absolute path to `7z.exe` bundled with Seer. | `C:\Program Files\Seer\plugins\7z.exe` |
| `${seerviewer_exe}` | Absolute path to `SeerViewer.exe`, for plugins that hand a file to the standalone viewer. | `C:\Program Files\Seer\SeerViewer.exe` |
| `${theme}` | Current Seer theme (`dark` or `light`). | `dark` |
| `${lang}` | Current UI language as a BCP-47 tag. | `zh-CN` |

`${no_cache}` is rejected for property plugins. `${screenshot}` is Control-only and must not be used here.

### File Matcher Tokens in `extensions`

In addition to specific file extensions (e.g. `"png"`, `"exe"`, `"dll"`), property plugins can match categories using special tokens:

| Token | Description |
| :--- | :--- |
| `${type_file}` | Matches all regular files (including extensionless files). |
| `${type_folder}` | Matches all directories and folders. |
| `${type_all}` | Matches both files and folders. |
| `${type_image}` | Matches images recognized by Seer's native image viewer. |
| `${type_media}` | Matches audio and video formats. |
| `${type_web}` | Matches HTML and Markdown web files. |
| `${type_text}` | Matches text, code, and config files. |
| `${type_pdf}` | Matches PDF documents. |
| `${type_none}` | Matches files outside the categories above (e.g. archives, executables). |

---

## 📊 Result JSON (Schema 1) Specification

`${output_file}.json` must be strictly valid UTF-8 JSON produced with a real JSON serializer (`nlohmann/json` or `QJsonDocument` — never concatenate strings).

### 1. Root Structure
```json
{
  "result_schema": 1,
  "data": {
    "SHA-256": "2cf24dba5fb0a30e26e83b2ac5b9e29e1b161e5c1fa7425e73043362938b9824"
  }
}
```

### 2. Output Formats & Value Rules

A result is either **one flat row** or **exactly one subgroup** titled after the plugin. Anything producing more than one row must use a single subgroup so rows do not collide across plugins in the Inspector.

- **Subgroup row value constraints**: Subgroup row values must be **flat strings** (scalars/primitive arrays are stringified by the host; arbitrary nested objects are dropped with a warning). Only `{"type": "image", "value": "<relative.png>"}` is a realised typed value.
- **Host version requirement for Form B / Form D**: Array-valued subgroups (`"value": [...]`) and typed `{"type": "image", ...}` charts inside subgroups require Seer **`4.5.10` or later** (earlier hosts collapse array-valued subgroups into an empty text row or drop nested charts). Always set `appMinVersion` to at least `"4.5.10"` when using Form B or Form D.

#### Form A: Single Flat Key-Value Row
Use **only** when the entire output is a single row (e.g. `SHA-256`):
```json
{
  "result_schema": 1,
  "data": {
    "SHA-256": "2cf24dba5fb0a30e26e83b2ac5b9e29e1b161e5c1fa7425e73043362938b9824"
  }
}
```

#### Form B: Subgroup with an Ordered Array of Single-Key Objects (Default)
Publish `value` as an array of single-key objects. The array order controls the render order:
```json
{
  "result_schema": 1,
  "data": {
    "Git": {
      "value": [
        { "Repository": "ccseer/Seer-Properties" },
        { "Branch": "main" },
        { "Ahead / Behind": "0 / 0" },
        { "Status": "Working tree clean" }
      ]
    }
  }
}
```

#### Form C: Subgroup with a Value Object
`value` may also be a flat key-value object (every value must be a flat string/scalar; nested objects are dropped). Rows render in the parsed object's key order, which the plugin cannot guarantee:
```json
{
  "result_schema": 1,
  "data": {
    "Git": {
      "value": {
        "Branch": "main",
        "Upstream": "origin/main",
        "Status": "Clean"
      }
    }
  }
}
```

#### Form D: Graphical Charts and Scopes inside a Subgroup
Render chart PNGs inside `${output_dir}` and reference them with `{"type": "image", "value": "relative_filename.png"}` (requires `appMinVersion` >= `"4.5.10"`):
```json
{
  "result_schema": 1,
  "data": {
    "Image Scopes": {
      "value": [
        { "RGB Histogram": { "type": "image", "value": "histogram.png" } },
        { "Luma Waveform": { "type": "image", "value": "waveform.png" } },
        { "Exposure": "Normal (EV 0.0)" }
      ]
    }
  }
}
```

---

## 📋 `plugin.json` Schema Specification

Every Seer property plugin must contain a strictly valid `plugin.json` in its package root. **No comments or trailing commas.**

### Field Definitions

| Field Name | Type | Presence | Description |
| :--- | :--- | :--- | :--- |
| `schema_version` | Integer | **Required** | Must be `1`. |
| `id` | String | **Required** | Unique reverse domain ID (e.g. `"io.1218.seer.git-info"`). |
| `name` | String | **Required** | Display name of the plugin. |
| `description` | String | Optional | Short description. |
| `version` | String | **Required** | Semver string (e.g. `"1.0.0"`). |
| `appMinVersion` | String | **Required** | Three-segment minimum Seer version (at least `"4.5.10"` for Form B/D array subgroups and subgroup charts). |
| `backend` | String | **Required** | Must be `"process"`. |
| `capabilities` | Array | **Required** | Must contain `["property"]`. |
| `extensions` | Array | **Required** | Lowercase extensions (no leading dots) or matcher tokens (e.g. `["${type_file}"]`). |
| `invocations` | Object | **Required (official convention)** | Declares `"property"` capability execution details. (Note: the host also accepts top-level `command`/`arguments` for single-capability manifests, as used in `Seer-Controls`, but `Seer-Properties` packages standardize on `invocations.property`.) |

### `invocations.property` Properties

| Field Name | Type | Presence | Description |
| :--- | :--- | :--- | :--- |
| `command` | String | **Required** | Executable filename relative to package root. |
| `arguments` | Array | **Required** | CLI arguments array. Must include `${input_file}` and `${output_file}`; include `${output_dir}` whenever publishing chart/image attachments. |
| `interpreter` | Object | Optional | `{ "kind": "<runtime>", "entry": "<relative-path>" }`. `entry` must exist inside package root and is prepended before `arguments`. |
| `result_schema` | Integer | **Required** | Must be the integer `1`. |
| `timeout_ms` | Integer | Optional | Timeout budget in milliseconds (e.g. `30000`). |
| `success_exit_codes` | Array | Optional | Exit codes indicating success (default: `[0]`). |

---

## 📋 `plugin.json` Examples

### Example 1: Git Repository Inspector (`git-info-property`)
```json
{
  "schema_version": 1,
  "id": "io.1218.seer.git-info",
  "name": "Git Info",
  "description": "Reports repository information for the current folder using Git itself.",
  "version": "1.0.0",
  "appMinVersion": "4.5.10",
  "backend": "process",
  "capabilities": [
    "property"
  ],
  "extensions": [
    "${type_folder}"
  ],
  "invocations": {
    "property": {
      "command": "git_info.exe",
      "arguments": [
        "--input",
        "${input_file}",
        "--output",
        "${output_file}",
        "--output-dir",
        "${output_dir}"
      ],
      "result_schema": 1,
      "timeout_ms": 30000,
      "success_exit_codes": [
        0
      ]
    }
  }
}
```

### Example 2: Flat File Hash (`sha256-property`, no attachments)
```json
{
  "schema_version": 1,
  "id": "io.1218.seer.sha256-property",
  "name": "File Hashes",
  "description": "Computes file hashes for the current file (SHA-256 by default, more algorithms selectable via arguments).",
  "version": "1.1.0",
  "appMinVersion": "4.5.10",
  "backend": "process",
  "capabilities": [
    "property"
  ],
  "extensions": [
    "${type_file}"
  ],
  "invocations": {
    "property": {
      "command": "sha256_property.exe",
      "arguments": [
        "--input",
        "${input_file}",
        "--output",
        "${output_file}"
      ],
      "result_schema": 1,
      "timeout_ms": 120000,
      "success_exit_codes": [
        0
      ]
    }
  }
}
```

---

## 💻 Minimal Runnable C++17 Helper Skeleton

This self-contained skeleton uses only the C++17 standard library and Win32 API (writes `<output-base>.json` atomically via a same-directory `.tmp` + `MoveFileExW`, keeping `--output-dir` optional when no attachments are emitted). For packages developed inside the `Seer-Properties` repository, use the shared [`plugins/common/propertycommon.h`](https://github.com/ccseer/Seer-Properties/blob/main/plugins/common/propertycommon.h) containment/publication helpers and vendored `nlohmann/json`:

```cpp
#include <windows.h>
#include <shellapi.h>
#include <string>

static bool writeAtomicUtf8(const std::wstring &dest, const std::string &utf8)
{
    const std::wstring tmp = dest + L".tmp";
    HANDLE h = CreateFileW(tmp.c_str(), GENERIC_WRITE, 0, nullptr, CREATE_ALWAYS, FILE_ATTRIBUTE_NORMAL, nullptr);
    if (h == INVALID_HANDLE_VALUE) return false;
    DWORD written = 0;
    const BOOL ok = WriteFile(h, utf8.data(), static_cast<DWORD>(utf8.size()), &written, nullptr);
    CloseHandle(h);
    if (!ok || written != utf8.size()) { DeleteFileW(tmp.c_str()); return false; }
    if (!MoveFileExW(tmp.c_str(), dest.c_str(), MOVEFILE_REPLACE_EXISTING | MOVEFILE_WRITE_THROUGH)) {
        DeleteFileW(tmp.c_str());
        return false;
    }
    return true;
}

int wmain()
{
    int argc = 0;
    LPWSTR *argv = CommandLineToArgvW(GetCommandLineW(), &argc);
    if (!argv) return 2;

    std::wstring inputPath, outputBase;
    for (int i = 1; i + 1 < argc; ++i) {
        std::wstring flag = argv[i];
        if (flag == L"--input") inputPath = argv[++i];
        else if (flag == L"--output") outputBase = argv[++i];
        else if (flag == L"--output-dir") ++i; // Optional unless emitting attachments
    }
    LocalFree(argv);

    if (inputPath.empty() || outputBase.empty()) return 2;
    // Static demo payload only; serialize dynamic values with a real JSON library (e.g. nlohmann/json).
    const std::string json = "{\"result_schema\":1,\"data\":{\"My Property\":{\"value\":[{\"Status\":\"OK\"}]}}}";
    return writeAtomicUtf8(outputBase + L".json", json) ? 0 : 1;
}
```

---

## 🤖 AI Agent Delivery Requirements

When building a Property Plugin from a user requirement:

1. **Confirm the Target Metadata**:
   - Determine what files/directories to inspect, which fields/charts to extract, and the subgroup title (e.g. `Git`, `Digital Signature`, `PDB`, `Image Scopes`).
2. **Implement the Helper**:
   - C++17 (MSVC static CRT `/MT`, Win32 API, `nlohmann/json`), or standalone CLI executable/script.
   - Enforce canonical containment and reparse-point checks inside `${output_dir}`; publish attachments first and `<output-base>.json` last, both atomically via same-directory staging + rename.
   - Keep internal query deadlines below `timeout_ms`. Exit `0` with valid Schema 1 JSON for expected domain outcomes; exit non-zero only on invalid invocations or fatal errors.
3. **Provide `PACKAGE_README.md`**:
   - Every package must include `PACKAGE_README.md`: one short paragraph describing what the property reports, followed by an `## Options & Arguments` Markdown table (`Option`, `Values`, `Default`, `Purpose / Description`).
   - `seer_property_package_staging` stages and installs `PACKAGE_README.md` as `README.md` into the package ZIP, and manifest tests assert it exists and is non-empty.
   - State any external runtime in `PACKAGE_README.md` and ship it with the package (prefer a single self-contained `.exe`).
4. **Verify Locally**:
   - Validate `plugin.json` with strict JSON (`json.loads`); confirm no comments or trailing commas.
   - Confirm `command` matches the packaged binary/script filename **exactly** and `extensions` entries are lowercase without leading dots.
   - Run in PowerShell against test files (using a clean temp request directory):
     ```powershell
     .\my_property.exe --input "C:\Test\sample.ext" --output "C:\Temp\req\test_out" --output-dir "C:\Temp\req"
     $LASTEXITCODE  # Must be 0
     Get-Content "C:\Temp\req\test_out.json" | ConvertFrom-Json
     ```
5. **Package into Flat ZIP**:
   - Refresh a clean staging directory (`dist/`) containing **only** `plugin.json`, the helper binary/script, `README.md` (staged from `PACKAGE_README.md`), and required runtime assets (never pack directly from a source or build directory).
   - Run `7z` from **inside** `dist/` with an absolute destination path and verify entries and hashes:
     ```powershell
     Push-Location dist
     7z a -tzip -mx=9 "C:\Output\my-property-plugin-1.0.0.zip" *
     # If 7z is unavailable, use PowerShell's highest Deflate level:
     # Compress-Archive -Path * -DestinationPath "C:\Output\my-property-plugin-1.0.0.zip" -CompressionLevel Optimal -Force
     Pop-Location
     7z l "C:\Output\my-property-plugin-1.0.0.zip"
     ```
   - Canonical v1 packages require a **flat** root (unlike Legacy Convert online-catalog archives). Never mix flat and nested entries — the host rejects archives with an ambiguous package root.
   - Verify by importing via **Seer Settings > Properties > +**.

---

## 📦 Optional Package Extras

- **Custom syntax highlighting (`syntax/*.xml`)**: Any Canonical v1 package may optionally include `syntax/*.xml` KSyntaxHighlighting definitions (`kateversion <= 6.30`, positive integer `priority`, non-empty `name`, whitespace-free `*.ext` patterns, max 512 KB per file). See [Highlighting Rules](https://1218.io/docs/seer/create-plugin.html#syntax-packages).
