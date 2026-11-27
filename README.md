<p align="center">
  <a href="https://lorebo.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/lexrag/lorebo-sdk/main/assets/lorebo-logo-on-dark.svg">
      <img src="https://raw.githubusercontent.com/lexrag/lorebo-sdk/main/assets/lorebo-logo-primary.svg" width="264" alt="Lorebo">
    </picture>
  </a>
</p>

<h1 align="center">Lorebo Info</h1>

<p align="center"><strong>Knowledge System for People and AI</strong></p>

<p align="center">Local-first | Native MCP | Graph Governance</p>

<p align="center">
  <a href="#choose-how-to-run-lorebo">Choose your setup</a> ·
  <a href="#native-headless-on-macos-or-linux">macOS and Linux</a> ·
  <a href="#native-headless-on-windows">Windows</a> ·
  <a href="#docker-headless">Docker</a> ·
  <a href="#connect-an-mcp-client">Connect MCP</a> ·
  <a href="#connect-an-application-with-the-sdk">SDK</a> ·
  <a href="#registry-metadata">Registry</a>
</p>

Public setup documentation and MCP Registry metadata for **Lorebo** — a local-first knowledge system backed by a graph database.

People and AI agents work with the same connected notes and sources. People inspect and edit knowledge in Lorebo Desktop, while connected agents retrieve and maintain it through MCP.

[Get started with Desktop](https://lorebo.com/get-started#desktop-setup) · [Headless Quick Start](https://lorebo.com/product/headless#quick-start) · [Coding Rules example](https://lorebo.com/use-cases/coding-rules) · [Python and TypeScript SDK](https://github.com/lexrag/lorebo-sdk)

## Choose how to run Lorebo

| Option | Use it for | Local MCP endpoint |
| --- | --- | --- |
| Lorebo Desktop | A visual workspace for reading, editing and exploring knowledge | `http://127.0.0.1:8757/mcp` |
| Native Headless | A command-line knowledge service on your computer or server | `http://127.0.0.1:8758/mcp` |
| Docker Headless | A persistent container on infrastructure you manage | `http://127.0.0.1:8758/mcp` in the examples below |

Desktop is the main visual experience. Install it from [Get Started](https://lorebo.com/get-started#desktop-setup), complete sign-in and activation, and follow the MCP connection instructions for your AI client.

Headless is the optional service/container operating mode. Free Headless starts without account activation. Paid capabilities, including multi-base operation, base sharing and managed remote access, require the applicable account permissions.

## Native Headless on macOS or Linux

The official native builds cover Apple silicon macOS and Linux x86-64. The installation commands below follow the [public Headless Quick Start](https://lorebo.com/product/headless#quick-start).

Install the runtime and initialise a profile:

```bash
curl -fsSL https://downloads.lorebo.com/headless/install.py | python3 -
~/.local/bin/lorebo-headless init
```

Start the HTTP/MCP service:

```bash
~/.local/bin/lorebo-headless serve-http
```

Keep the service running. Its default HTTP and Streamable HTTP MCP listener is `127.0.0.1:8758`; the MCP URL is `http://127.0.0.1:8758/mcp`.

The installer follows the current native release. The download cards on the [Headless page](https://lorebo.com/product/headless#quick-start) also provide individual native builds.

## Native Headless on Windows

Run the official installer in PowerShell, then initialise the profile:

```powershell
Invoke-RestMethod https://downloads.lorebo.com/headless/install.ps1 | Invoke-Expression
& "$HOME\.lorebo\bin\lorebo-headless.cmd" init
```

Start the service:

```powershell
& "$HOME\.lorebo\bin\lorebo-headless.cmd" serve-http
```

The default local MCP URL is again `http://127.0.0.1:8758/mcp`. Follow the native download requirements for your platform; the published Windows build is x86-64.

## Docker Headless

The official container is Linux amd64. ARM hosts require amd64 emulation. Docker must be installed and running.

Run the published stable Headless image:

```bash
docker run --detach --name lorebo-mcp \
  --publish 127.0.0.1:8758:8758 \
  --volume lorebo-headless-mcp-data:/data \
  ghcr.io/lexrag/lorebo-headless:stable
```

The named volume preserves your profile, knowledge bases and attachments across container replacement. The example binds the port only to localhost.

The `stable` tag selects the Headless release promoted to that channel. Moving this tag does not replace a running container: to upgrade, pull the image and recreate the container while preserving its data volume. Use a fixed version tag or image digest when you need repeatable deployment.

## Check and manage the service

With the installed executable available as `lorebo-headless`, use a second terminal:

```bash
lorebo-headless status
lorebo-headless doctor --network
lorebo-headless page list
lorebo-headless --help
```

If the executable is not on PATH, use its installed path shown above. `status` can run without the HTTP service; `doctor --network` and `page list` need the running service.

Use your operating system's service manager or a Docker restart policy when you want Headless to start after reboot. Confirm service health before reconnecting clients.

## Connect an MCP client

Add a server in your compatible MCP client with these settings:

```text
Transport: Streamable HTTP
URL: http://127.0.0.1:8758/mcp
```

This is an HTTP connection, not a stdio command. Follow [Get Started](https://lorebo.com/get-started#connect-agent) for client-specific configuration.

The built-in tools let a connected agent search and read knowledge, save and update pages, and work with relationships and accessible bases. Actions remain subject to runtime permissions. Select the intended writable base and read saved changes back to verify them.

For remote deployment, use your operator's HTTPS endpoint and authentication configuration. Compatible clients can also use Lorebo-managed remote access with Pro. A remote client's `127.0.0.1` refers to that client's own machine; the local examples do not create a shared public endpoint.

## Try a knowledge workflow

1. Connect the MCP client and identify the accessible bases.
2. Select the intended writable base.
3. Ask the agent to save a useful project decision, then read it back.
4. Start a later session and ask the agent to retrieve that saved context.

For a guided example, [Coding Rules](https://lorebo.com/use-cases/coding-rules) shows an agent reading applicable rules and exceptions during an educational code review.

## Connect an application with the SDK

The separate [Lorebo SDK](https://github.com/lexrag/lorebo-sdk) provides Python and TypeScript clients for a running Lorebo MCP endpoint. `capture` saves useful knowledge; `explore` retrieves answers with source references. The SDK README contains the installation and working code examples.

Your application chooses its model and workflow. An external model provider receives the knowledge included in its requests; keeping the database local does not make an external model request local.

## Persistence, backup and upgrades

- Keep one runtime in charge of a profile; do not run simultaneous writers on the same files.
- For native deployments, back up the complete profile and every hosted base, including attachments, with Headless stopped.
- For Docker, preserve and back up the complete data volume before replacing the container.
- Record the runtime version or digest for recovery, and check health after an upgrade.

## Registry metadata

[`server.json`](server.json) describes the installable `com.lorebo/headless` MCP package and links to this public documentation repository.

The Registry descriptor has its own required, immutable publication version, independent of Desktop, Headless and SDK release numbers. The OCI package follows the `stable` Headless channel, so promoting a compatible image to that tag does not require editing this repository or republishing the descriptor.

Publish a new metadata revision when installation or connection details change, such as the repository URL, transport, runtime arguments or compatibility requirements. Publishing Registry metadata does not rebuild the runtime or move container tags. Native installer commands above follow the current native release independently.

[Official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers/com.lorebo%2Fheadless/versions/latest) · [Public container](https://github.com/orgs/lexrag/packages/container/package/lorebo-headless)

## Source and licensing

This repository contains documentation and connection metadata only. It does not contain source code for the proprietary Lorebo application or Headless runtime.

The MIT license of the separate [Lorebo SDK](https://github.com/lexrag/lorebo-sdk) applies to those client libraries, not to the Lorebo runtime.
