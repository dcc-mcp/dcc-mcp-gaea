# DCC Buddy for Gaea

<picture>
  <source media="(max-width: 540px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/dcc-mcp/artwork/93d5f7b55ddb6877c1e3857d3e64252e6b17d667/studio/adapters/gaea/icon-dark.svg" width="32" height="32">
  <source media="(max-width: 540px)" srcset="https://raw.githubusercontent.com/dcc-mcp/artwork/93d5f7b55ddb6877c1e3857d3e64252e6b17d667/studio/adapters/gaea/icon-light.svg" width="32" height="32">
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/dcc-mcp/artwork/93d5f7b55ddb6877c1e3857d3e64252e6b17d667/studio/adapters/gaea/lockup-dark.svg">
  <img src="https://raw.githubusercontent.com/dcc-mcp/artwork/93d5f7b55ddb6877c1e3857d3e64252e6b17d667/studio/adapters/gaea/lockup-light.svg" alt="DCC Buddy for Gaea" width="600">
</picture>

Typed Gaea Build Swarm integration for DCC-MCP. Initial implementation; **real Gaea builds and Unreal imports have not yet been validated**.

<!-- dcc-mcp-coverage-pointer:start -->
<!-- Generated from dcc-mcp-catalog.yml by scripts/generate_adapter_pointer.py in dcc-mcp/dcc-mcp-core. Do not edit by hand. -->
## Part of the DCC Buddy host matrix

**dcc-mcp-gaea** — Gaea Build Swarm adapter for DCC Buddy — plan terrain builds and
verify height and weight-map outputs; real Gaea builds remain unvalidated.

It is one of **49 host adapters** in the DCC Buddy catalog. Every adapter speaks the
same MCP protocol and builds on the same core runtime contract; each one exposes the
tools its own host needs on top of that.

- [All host adapters and install metadata](https://dcc-mcp.github.io/ecosystem)
- [Host matrix on the core README](https://github.com/dcc-mcp/dcc-mcp-core#readme)
- [Showcase](https://dcc-mcp.github.io/showcase)

This block is generated from the catalog entry in
[`dcc-mcp-catalog.yml`](https://github.com/dcc-mcp/dcc-mcp-core/blob/main/dcc-mcp-catalog.yml).
Re-run the generator after changing the catalog.
<!-- dcc-mcp-coverage-pointer:end -->

## Scope

Six tools inspect operator-registered templates, plan supported CLI arguments, execute a bounded build, and verify exported height/weight images with dimensions and SHA-256 receipts. Builds use Core deferred jobs rather than a second job database. The service is standalone; it does not attach to an unrelated Gaea GUI process.

Supported overrides: exposed **numeric** variables with declared bounds, mutation seed, configured profile, configured region, and cache bypass. No arbitrary shell commands, activation, arbitrary graph edits, downloads or purchases are exposed.

## Configure and run

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/dcc-mcp/artwork/93d5f7b55ddb6877c1e3857d3e64252e6b17d667/studio/adapters/gaea/icon-dark.svg">
    <img src="https://raw.githubusercontent.com/dcc-mcp/artwork/93d5f7b55ddb6877c1e3857d3e64252e6b17d667/studio/adapters/gaea/icon-light.svg" width="32" height="32" alt="" align="middle">
  </picture>
  Run <code>dcc-mcp-gaea</code> as a standalone coordinator. Plan terrain jobs locally. Live builds and Unreal imports remain unverified.
</p>

`dccmcp` is the primary control path for shell-capable agents; `dcc-mcp-cli` remains a compatibility entry point. If `dccmcp` is missing, install an official release. Download the installer, review it, and only then run it:

```bash
# Linux/macOS
curl -fL https://raw.githubusercontent.com/dcc-mcp/dcc-mcp-cli/main/scripts/install-cli.sh -o install-cli.sh
cat install-cli.sh
# After reviewing the file:
sh ./install-cli.sh
```

```powershell
# Windows PowerShell
Invoke-WebRequest https://raw.githubusercontent.com/dcc-mcp/dcc-mcp-cli/main/scripts/install-cli.ps1 -OutFile .\install-cli.ps1
Get-Content -Raw .\install-cli.ps1
# After reviewing the file and subject to the current execution policy:
& .\install-cli.ps1
```

The official installer validates the release manifest and CLI SHA-256. That is an integrity check, not a digital signature. Never pipe a remote installer directly into a shell or bypass the machine's script execution policy. Keep an installed CLI current with `dccmcp update check` and `dccmcp update apply`; agents must ask the user before downloading or staging an update.

Install this package and the skill in a project environment:

```bash
python -m pip install "dcc-mcp-gaea>=0.1.2"
dccmcp marketplace inspect dcc-mcp-gaea
dccmcp marketplace install dcc-mcp-gaea
dccmcp load-skill gaea-terrain --dcc-type gaea
```

This adapter requires `dcc-mcp-core>=0.22.2` and supports Python 3.7 or newer. Use `dccmcp list` to select a live instance before calling a skill tool. For a custom build, install this repository in editable mode instead of using the marketplace package.

Set `DCC_MCP_GAEA_CONFIG` to an operator-owned JSON file matching `examples/config.example.json`. Supply an installed `Gaea.Swarm.exe` and a terrain graph previously built and audited in Gaea. Hashes bind the exact executable and template. Review the graph's output paths and post-build script before registering it; hashing does not establish trust in third-party graphs.

Run `dcc-mcp-gaea`, then discover `gaea-terrain` through `dccmcp search --query "terrain" --dcc-type gaea`. Follow the returned `next_step` before calling a tool. Inspect templates, plan the command, and invoke `build_terrain`. Use the shared Core job status/cancellation interface. No port or GUI PID is hardcoded.

The current server configuration declares `server_version` and `adapter_version`
as `0.1.0`, independently of the installed distribution version. Check the
package metadata separately when identifying the installed release.

Outputs must be absent before execution. This avoids overwriting or accepting stale files. Interrupted builds can leave partial outputs; reconcile those manually. A stale lock after process loss also requires operator reconciliation.

Installed Swarm 2.2.9.0 and 2.3.0.1 advertise `--buildpath`, `--resolution` and `--silent` in their own help. After verifying the exact executable, the operator can enable the corresponding booleans in configuration `native_cli`. The adapter then supplies the configured output directory and optional per-template integer `resolution`; the build planner never rewrites the graph. Older configurations retain their previous argument list. Output resolution is verified after the build, not assumed supported merely because the CLI accepted a number.

## Unreal handoff

Use the verified heightmap, weightmap receipts and configured physical extents with an isolated Unreal project. The physical extent is an operator declaration, not a measurement of exported metadata. This initial adapter supports image verification, not automatic parsing of Gaea2Unreal metadata. Verify axis orientation, Landscape resolution, vertical scale, material layers, tile seams and save/reopen before declaring terrain accepted. There is no licensed coast template bundled in this repository.

## Validation and known gaps

Run `python -m pytest` and `ruff check src tests`. Tests use synthetic image fixtures and mocked child processes. Core schema validation and server construction use the actual public Core package. They do not prove license availability, host CLI compatibility, terrain quality, actual gateway cancellation propagation, or UE integration.

Cancellation/timeout terminates and waits for the directly owned Swarm process. Whether Swarm worker descendants survive cancellation needs real-host validation; do not claim full process-tree cancellation. Large-world tiled builds, arbitrary graph authoring, automatic metadata extraction and direct UE import are follow-up work. Core remains unchanged.

Native probes found that bundled example graphs may have no nodes marked for export. Swarm 2.2.9.0 reports this clearly in a real console, but its no-console error path can instead fail with an invalid-handle exception. `--silent` did not suppress that console-dependent error prompt. Configure export nodes in Gaea before automation; neither a zero exit code nor an empty output directory counts as a successful build. Licensed production builds remain an outstanding acceptance gate.

## Official contracts

- [Automation](https://docs.gaea.app/developers/automation/index.html)
- [CLI reference](https://docs.gaea.app/developers/automation/cli/index.html)
- [Variable overrides](https://docs.gaea.app/developers/automation/cli/command-line-automation.html)
- [Gaea2Unreal](https://docs.gaea.app/guides/use-in/bridges/gaea2unreal/index.html)

Gaea is a QuadSpinner product. This independent adapter does not bundle Gaea, its license or vendor artwork.

## Native graph file bridge

`inspect_graph(template_id)` reads native Open Terrain Format terrain/node records, scalar parameters and ports. `prepare_graph(template_id, terrain_id, node_id, parameters, output_name)` writes a new graph copy and verifies JSON readback and SHA-256. Existing unknown fields and CLR type labels are preserved as data; no CLR types are loaded. Only existing numeric fields explicitly authorized in operator configuration can change. The output filename cannot contain directories and existing files are never overwritten.

Each template may configure `prepared_directory` (an existing directory) and `graph_parameters`, indexed by terrain ID, node ID, then parameter name with `minimum`/`maximum` bounds. Inspect the graph first to obtain actual IDs; do not invent node schemas. Prepared files require engine validation and explicit registration before builds. `engine_validated: false` is intentional: JSON readback does not prove Gaea accepts or evaluates the graph.

A local Gaea 2.2.9.0 bundled snow graph was read (six nodes), its existing Mountain Seed changed in a separate copy, and every other JSON field preserved. This proves native file-contract operation, not engine output. The installed application targets .NET 8/WPF; internal Engine/Nodes/Server DLL names are not a documented public plugin API. No in-process SDK or hook is claimed.

Community Edition supports free non-commercial work and exports up to 1024 squared according to the [official download page](https://www.quadspinner.com/Download). The [vendor forum clarification](https://talk.gaea.app/t/gaea-3-cli-headless-automation-what-should-third-party-tooling-plan-for/1883) allows Open Terrain Format preparation across license levels, while headless Swarm automation requires Professional or Enterprise. Use graph preparation and output verification with a locally performed build when automation is not licensed. The adapter does not activate, unlock, or infer entitlement from an editor label. Current host evidence is not proof of Community build acceptance.
