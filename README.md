# Lorebo MCP

Public documentation and MCP Registry connection metadata for **Lorebo**, a local-first knowledge system backed by a graph database.

People and AI agents work with the same connected notes and sources. People can inspect and edit knowledge in Lorebo Desktop, while connected agents retrieve and maintain it through MCP.

[Get started with Lorebo Desktop](https://lorebo.com/get-started#desktop-setup) · [Coding Rules example](https://lorebo.com/use-cases/coding-rules) · [Server setup](https://lorebo.com/product/headless#quick-start)

## What the server does

The Lorebo MCP server lets compatible AI clients:

- Search and read knowledge, including the sources and relationships behind it.
- Save and update notes, decisions, project rules and reusable context.
- Work with connected pages and accessible knowledge bases.
- Retrieve saved context in a later task or conversation.

Actions remain subject to the connected runtime's permissions and account capabilities. The agent should select the intended writable base and read saved changes back to verify them.

## Choose an operating mode

**Desktop** is the main visual experience. Install Lorebo Desktop, then use its setup instructions to connect your AI client. Its local MCP endpoint is `http://127.0.0.1:8757/mcp`.

**Headless** is the optional server/container operating mode. The Registry entry `com.lorebo/headless` describes the public container below. The container image is Linux amd64; ARM hosts require amd64 emulation.

## Run the listed Headless container

Requires Docker:

```bash
docker run --detach --name lorebo-mcp \
  --publish 127.0.0.1:8758:8758 \
  --volume lorebo-headless-mcp-data:/data \
  ghcr.io/lexrag/lorebo-headless:0.4.14
```

Add an HTTP MCP server in your compatible client using:

```text
Transport: Streamable HTTP
URL: http://127.0.0.1:8758/mcp
```

This is an HTTP endpoint, not a stdio command. The example listens only on localhost. Remote deployment requires the operator's HTTPS and authentication configuration; the Registry does not provide a shared public Lorebo endpoint.

The named volume preserves your knowledge across container replacement. Back up the complete volume before upgrading, and avoid simultaneous writers on the same volume.

## Try a knowledge workflow

1. Connect the MCP client and identify the accessible bases.
2. Select the intended writable base.
3. Ask the agent to save a useful project decision or note and read it back.
4. Start a later session and ask the agent to retrieve the saved context.

For a guided practical example, see [Coding Rules](https://lorebo.com/use-cases/coding-rules). Its demo shows an agent reading applicable rules and exceptions during an educational code review.

## Registry metadata

[`server.json`](server.json) contains the installable MCP package descriptor and the link to this public documentation repository.

The proposed Registry metadata version `0.4.15-registry.1` references the unchanged **runtime 0.4.14** container at its immutable digest. It is a metadata revision, not a new Desktop, runtime or SDK release.

[Official MCP Registry entry](https://registry.modelcontextprotocol.io/v0.1/servers/com.lorebo%2Fheadless/versions/latest) · [Published container](https://github.com/orgs/lexrag/packages/container/package/lorebo-headless)

## Source and licensing

This repository contains documentation and connection metadata only. It does not contain the source code of the proprietary Lorebo application or Headless runtime.

The separate [Lorebo SDK](https://github.com/lexrag/lorebo-sdk) contains MIT-licensed Python and TypeScript client libraries. Its license does not apply to the Lorebo runtime.
