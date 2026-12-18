# SharpGuard

.NET SAST/SCA vulnerability scanner powered by Roslyn.

SharpGuard analyzes C# code for security vulnerabilities (**SAST**, Static Application Security Testing) and scans NuGet dependencies for known CVEs (**SCA**, Software Composition Analysis). Findings are mapped to **CWE** and cover the OWASP Top 10. It ships in two flavors that share the same rule engine.

## Features

- **20 SAST rules** covering OWASP Top 10 (SQL injection, command injection, path traversal, insecure deserialization, hardcoded secrets, XXE, weak cryptography, XSS, SSRF and more), each mapped to a CWE
- **SCA via OSV.dev** — NuGet dependency scanning for known vulnerabilities
- **Two deployment modes:**
  - **Standalone CLI** (`dotnet tool`) — full analysis with Console, JSON and SARIF output
  - **Roslyn Analyzer** — warnings/errors at build time, in the IDE and in `dotnet build`
- **Deterministic reports**: same input and same OSV answer give byte-identical output (stable ordering, relative paths, stable finding fingerprints); timestamps live in a separate `run` block
- **Policy and baseline**: versioned policy file with justified, expiring exceptions; baseline to report only new findings
- **CycloneDX 1.5 SBOM** with transitive dependencies and licenses read from the local NuGet cache
- **SARIF 2.1.0** output for GitHub Code Scanning and Azure DevOps
- **Shared rules** — detection logic lives in `SharpGuard.Core` and is consumed by both the CLI and the Analyzer

## Quick Start

### CLI tool

```bash
# Install as a global dotnet tool
dotnet tool install --global SharpGuard

# Analyze a solution
SharpGuard analyze --path ./MySolution.sln --format sarif --output results.sarif

# Severity threshold and non-zero exit code for CI
SharpGuard analyze --path ./src --severity-threshold high --fail-on-findings
```

### Roslyn Analyzer

Add to your `.csproj`:

```xml
<PackageReference Include="SharpGuard.Analyzers" Version="1.0.0">
  <PrivateAssets>all</PrivateAssets>
  <IncludeAssets>runtime; build; native; contentfiles; analyzers</IncludeAssets>
</PackageReference>
```

Warnings show up automatically in `dotnet build`, Visual Studio and Rider.

## CLI options

| Option | Default | Description |
|--------|---------|-------------|
| `--path`, `-p` | *(required)* | Path to a `.sln`, `.csproj` or directory |
| `--format`, `-f` | `console` | Output format: `console`, `json`, `sarif`, `cyclonedx` |
| `--output`, `-o` | stdout | Output file |
| `--severity-threshold`, `-s` | *(all)* | Minimum severity: `critical`, `high`, `medium`, `low`, `info` |
| `--offline` | `false` | Skip SCA network calls (cache only) |
| `--fail-on-findings` | `false` | Exit with code 1 when findings are reported (after policy and baseline filtering) |
| `--policy` | *(auto)* | Policy file. Without it, `sharpguard.policy.json` in the scanned root is used if present |
| `--no-policy` | `false` | Load no policy at all, not even the auto-discovered one. Cannot be combined with `--policy` (exit 3) |
| `--baseline` | *(none)* | Baseline file: only findings not in the baseline are reported |
| `--source-root` | scan root | Root for report paths and SARIF uris (`%SRCROOT%`). In CI set it to the repository root. Fingerprints, baseline, policy matching and the SBOM root name always use the scan root; a scan root outside it prints a warning (paths become absolute) |

`baseline create` accepts `--path`, `--output`, `--policy` and `--no-policy`.

Exit codes: `0` success, `1` findings reported with `--fail-on-findings`, `2` analysis error or path not found, `3` invalid arguments, policy or baseline.

## SAST rules

| ID | Name | CWE | Severity |
|----|------|-----|----------|
| SG0001 | SQL Injection | CWE-89 | High |
| SG0002 | Command Injection | CWE-78 | High |
| SG0003 | Path Traversal | CWE-22 | Medium |
| SG0004 | Insecure Deserialization | CWE-502 | Critical |
| SG0005 | Hardcoded Secrets | CWE-798 | Critical |
| SG0006 | Weak Cryptography | CWE-327 | High |
| SG0007 | Insecure Random | CWE-338 | Medium |
| SG0008 | XXE | CWE-611 | High |
| SG0009 | TLS Validation Disabled | CWE-295 | High |
| SG0010 | Sensitive Data Logging | CWE-532 | Medium |
| SG0011 | LDAP Injection | CWE-90 | High |
| SG0012 | XPath Injection | CWE-643 | High |
| SG0013 | Cross-Site Scripting | CWE-79 | High |
| SG0014 | Open Redirect | CWE-601 | Medium |
| SG0015 | Server-Side Request Forgery | CWE-918 | High |
| SG0016 | Insecure Cookie | CWE-614 | Medium |
| SG0017 | Weak RSA Key | CWE-326 | High |
| SG0018 | Missing Authorization | CWE-306 | Medium |
| SG0019 | Information Exposure | CWE-209 | Medium |
| SG0020 | Time-of-check Time-of-use | CWE-367 | Low |

## Deterministic audits

Reports are reproducible: findings are sorted, paths are relative to the scanned root or to `--source-root` (`%SRCROOT%` in SARIF; files outside that root keep an absolute `file://` uri, and `originalUriBaseIds` is never emitted) and every finding carries a stable `fingerprint` that does not depend on its line number. Times, durations and the moment OSV was queried are confined to the JSON `run` block and the SARIF `invocations`. The SCA part queries OSV live, so the output is identical for the same OSV answer; the `run` block records when it was queried. Licenses in the CycloneDX SBOM come from the local NuGet cache (`~/.nuget/packages` or `NUGET_PACKAGES`); machines with different caches can produce different license fields, and non-normalized version folders (`1.0` vs `1.0.0`) may show as "not available locally".

JSON schema note: `analysis.projectPath`, `startTime` and `durationSeconds` moved to the `run` block and the document carries `"schemaVersion": 2`.

Known limitation: when a `packages.lock.json` is present its resolved version wins over the version written in the csproj, so a stale lockfile can hide a differing direct version; keep lockfiles current (restore in locked mode in CI).

Dependencies are read from `packages.lock.json` (direct and transitive, with the package that introduces them), `Directory.Packages.props` (central versions, `VersionOverride`) and `packages.config`. Versions that cannot be resolved (`$(Prop)`, ranges) are marked `unresolved` and never sent to OSV; in the SBOM they appear as one versionless component per package name (purl without `@version`, no `version` field). A `PackageReference` that the lockfile does not list is still scanned with its csproj or central version; a reference with no version anywhere is reported with version `unspecified` and marked `unresolved`. A failed OSV query is reported as `queryfailed`, never as a clean result: every package that was not verified (`queryfailed`, `unresolved`, `offline` without cache) is listed in the JSON `sca.packages` with its `status`, gets a `sharpguard:vulnerabilityStatus` property in the CycloneDX SBOM and is counted in the console summary.

### Policy

`sharpguard.policy.json`, looked up only in the scanned root (never in subdirectories), or passed with `--policy`:

```json
{
  "schemaVersion": 1,
  "severityThreshold": "high",
  "rules": { "SG0007": { "enabled": false }, "SG0010": { "severity": "low" } },
  "exceptions": [
    { "fingerprint": "0123456789abcdef0123456789abcdef", "reason": "Accepted risk, ticket SEC-12", "expires": "2027-03-01" }
  ]
}
```

Unknown or duplicate keys, invalid UTF-8, an exception without `reason` or a malformed file stop the run with exit code 3; unknown rule ids only print a warning. An exception is valid through its `expires` day, evaluated on the UTC date; afterwards the finding comes back (a warning is printed). Suppressed findings and disabled rules are always listed in the report: the JSON `analysis.policy` and SARIF `runs[0].properties.policy` blocks record the policy source (`explicit`, `auto`, `none`), its file name, the effective threshold, disabled rules and severity overrides; the console summary prints the same and lists suppressed findings with their reason. `-s` on the command line wins over `severityThreshold`.

> **Security note:** when the policy is auto-discovered in the scanned tree, a change under review can add one that disables rules or suppresses findings. SharpGuard prints a warning when an auto-discovered policy raises the threshold, disables rules, overrides severities or has exceptions. In CI, pass `--policy` pointing to a file taken from a trusted ref, or `--no-policy`.

### Baseline

```bash
SharpGuard baseline create --path ./src --output sharpguard.baseline.json
SharpGuard analyze --path ./src --baseline sharpguard.baseline.json --fail-on-findings
```

Only findings whose fingerprint is not in the baseline are reported; the report shows how many were new, existing and resolved, and every SARIF result carries `baselineState`: reported findings are `"new"`, suppressed findings are `"unchanged"` when their fingerprint is in the baseline and `"new"` otherwise (SARIF requires the property on all results or none). A missing, malformed, duplicate-key or older-version baseline is an error (exit 3). Baselines are written with suppressed findings excluded.

Use the same `--path` for `baseline create` and `analyze`: fingerprints depend on the scan root (`--source-root` does not affect them). For SARIF uploads to GitHub Code Scanning, do not combine `--baseline` unless you accept that findings already in the baseline disappear from the upload (and are then shown as fixed); Code Scanning tracks state on its own.

### SBOM

```bash
SharpGuard analyze --path ./MySolution.sln --format cyclonedx --output sbom.cdx.json
```

## Severity configuration (.editorconfig)

Rule severity is configurable through `.editorconfig`:

```ini
[*.cs]
# Treat SQL injection as an error
dotnet_diagnostic.SG0001.severity = error

# Disable the rule for tests
dotnet_diagnostic.SG0010.severity = none
```

## CI integration

### GitHub Code Scanning (SARIF)

```yaml
- name: Run SharpGuard
  run: |
    dotnet tool install --global SharpGuard
    SharpGuard analyze --path ./src --source-root . --no-policy --format sarif --output sharpguard.sarif --fail-on-findings

- name: Upload SARIF
  if: always()
  uses: github/codeql-action/upload-sarif@v3
  with:
    sarif_file: sharpguard.sarif
```

### Azure DevOps

```yaml
- task: DotNetCoreCLI@2
  inputs:
    command: custom
    custom: tool
    arguments: 'install --global SharpGuard'

- script: SharpGuard analyze --path $(Build.SourcesDirectory)/src --source-root $(Build.SourcesDirectory) --no-policy --format sarif --output $(Build.ArtifactStagingDirectory)/sharpguard.sarif
```

## Build from source

```bash
# Prerequisites: .NET 8 SDK
git clone https://github.com/LuPaLa-Coder/SharpGuard.git
cd SharpGuard

dotnet build SharpGuard.sln
dotnet test SharpGuard.sln

# Pack the CLI tool
dotnet pack src/SharpGuard.Cli/SharpGuard.Cli.csproj -c Release
```

Documentation and release notes live at <https://sharpguard.lupala.com>.

## Architecture

```
src/
  SharpGuard.Core         — Abstractions (ISecurityRule) and the 20 SAST rules. No I/O.
  SharpGuard.Analyzers    — DiagnosticAnalyzer + CodeFixProvider. NuGet packaging.
  SharpGuard.Sca          — OSV.dev client + cache. CLI only.
  SharpGuard.Reporting    — Console/JSON/SARIF/CycloneDX reporters (Strategy pattern).
  SharpGuard.Audit        — Ordering, fingerprints, policy, baseline and the audit pipeline.
  SharpGuard.Cli          — CLI front-end built on System.CommandLine.
```

`SharpGuard.Core` (netstandard2.0) holds `ISecurityRule`, `SecurityRuleBase` and every rule. It does no network or filesystem I/O, only Roslyn analysis. Both the CLI and the Analyzer reference it and call `RuleFactory.CreateAll()`.

SCA stays out of the Analyzer: it needs HTTP calls to `api.osv.dev`, `.csproj` parsing and a filesystem cache, while a Roslyn analyzer must be fast, deterministic and concurrent-safe.

### Avoiding false positives

- **No text matching**: every rule resolves types and methods through `SemanticModel.GetSymbolInfo()`
- **Context-aware**: a string alone is not enough; it must reach a sensitive sink (e.g. `SqlCommand`, `Process.Start`)
- **Best effort**: projects that do not compile are analyzed as far as possible, skipping problematic nodes

## Related tools

- [OSV.dev](https://osv.dev) — vulnerability database used for SCA
- [SARIF](https://sarifweb.azurewebsites.net/) — static analysis results format
- [GitHub Code Scanning](https://docs.github.com/en/code-security/code-scanning) — consumes the SARIF output

## Links

- Source: <https://github.com/LuPaLa-Coder/SharpGuard>
- Website and documentation: <https://sharpguard.lupala.com> (Italian and English)
- NuGet: <https://www.nuget.org/packages/SharpGuard>

## License

MIT — see [LICENSE](LICENSE).

## Author

Paolino Salamone — [https://lupala.com](https://lupala.com)
