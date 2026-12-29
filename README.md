# MonitUp MCP Server — Software Usage Analytics for AI Agents

Ask an AI assistant how a team uses software. MonitUp MCP Server exposes software usage analytics, application usage and computer activity through the [Model Context Protocol (MCP)](https://modelcontextprotocol.io/), so AI agents can retrieve usage evidence and explain it in everyday language.

**Try the public demo:** `https://mcp.monitup.com/mcp` · **Transport:** Streamable HTTP · **Authentication:** None

**Synthetic demo data only.** The public endpoint represents a fictional UK engineering company with 50 Windows computers. It does not connect to MonitUp customer accounts or expose real customer or employee records. This repository contains public documentation and connection metadata; MonitUp's server implementation is proprietary.

[Product & demo guide](https://www.monitup.com/mcp) · [Official MCP Registry listing](https://registry.modelcontextprotocol.io/?q=com.monitup%2Fsoftware-usage-analytics-demo) · [Privacy policy](https://www.monitup.com/privacy-policy) · [Support](mailto:info@monitup.com)

## What you can explore

- **Software license renewal analysis:** investigate application usage before a renewal conversation, then identify the license and contract information still needed.
- **Application adoption:** compare foreground application minutes and the number of computers using an application across two fixed weeks.
- **Computer activity overview:** summarize reporting computers, recorded activity minutes and the most-used applications.
- **AI-assisted reporting:** turn read-only tool results into an evidence-based summary for IT, software asset management or workforce analytics discussions.

Usage evidence can support a license optimization review. It does not establish license assignments, unused licenses, contractual compliance or savings. Distinct computer counts are not people or license counts. Recorded foreground activity is not working time, attendance, employee performance or productivity.

## Connect over Streamable HTTP

| Setting | Value |
| --- | --- |
| Server name in your client | `monitup-demo` |
| MCP endpoint | `https://mcp.monitup.com/mcp` |
| Transport | Streamable HTTP |
| Authentication | None; no API key, bearer token or customer credentials |
| Tools | Three read-only tools |
| Official Registry identity | `com.monitup/software-usage-analytics-demo` |

Use a client that supports remote MCP over Streamable HTTP. Add the full endpoint, including `/mcp`, discover the tools, then try: **“Use MonitUp to summarize application usage for week_2.”** Confirm that your assistant actually calls a MonitUp tool and labels the answer as synthetic demo data.

The endpoint is an MCP service, not a normal web page. Opening it in a browser is not a connectivity test. Custom clients should complete MCP initialization, send `notifications/initialized`, and use `tools/list` and `tools/call`. For HTTP requests, accept both `application/json` and `text/event-stream`; a Streamable HTTP response may use an SSE-formatted body. See the [transport specification](https://modelcontextprotocol.io/specification/2025-03-26/basic/transports).

### ChatGPT on the web

1. Open [ChatGPT Plugins](https://chatgpt.com/plugins), select **+**, then **Add custom MCP server**.
2. Name it **MonitUp Demo** and enter `https://mcp.monitup.com/mcp` as the **Server URL**.
3. Select **No authentication**, review the displayed permissions and warning, then choose **Create as a plugin**.
4. Install the resulting personal or workspace plugin and select it for a conversation. Ask for the `week_2` overview.

Workspace permissions and account restrictions determine whether custom MCP connections are available. Follow [OpenAI's current custom MCP server instructions](https://developers.openai.com/api/docs/guides/custom-mcp-server) if your interface differs. Adding a custom connection does not mean MonitUp has a ChatGPT marketplace listing.

### Claude and Claude Desktop

1. Open Claude's **Connectors** page. For an individual account, choose **+ Add → Add custom connector**.
2. Enter `https://mcp.monitup.com/mcp`, continue, and use **MonitUp Demo** as the name.
3. Choose **No sign-in** for the public demo and finish adding the connector.
4. Enable it for your conversation through **+ → Connectors**, then ask for the `week_2` overview.

For managed workspaces, an authorized owner may need to add the custom web connector first. Availability depends on the account and organization policy. See [Claude's official remote MCP connector guide](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp).

For **Claude Code**, add the remote HTTP server from your terminal:

```sh
claude mcp add --transport http monitup-demo https://mcp.monitup.com/mcp
```

Run `/mcp` in Claude Code to inspect its status and tools. See the [official Claude Code MCP documentation](https://code.claude.com/docs/en/mcp).

### Cursor

Merge this entry into your project `.cursor/mcp.json` or user-level `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "monitup-demo": {
      "url": "https://mcp.monitup.com/mcp"
    }
  }
}
```

Open MCP settings, enable the server and inspect the discovered tools. Ask Agent to use MonitUp for a `week_2` overview. No local server package or authentication header is needed. See the [vendor MCP configuration documentation](https://cursor.com/docs/context/mcp) for your installed version.

### VS Code with GitHub Copilot

1. Open a local workspace with Copilot enabled. Run **MCP: Add Server** from the Command Palette; the current Copilot interface also offers **Chat: Open Customizations → MCP Servers → Add Server**.
2. Choose **HTTP (HTTP or Server-Sent Events)** and enter `https://mcp.monitup.com/mcp`.
3. Use the server ID `monitup-demo` and select the desired configuration scope. Current Copilot versions offer **Global → Copilot Global** for personal use.
4. Review any server trust request, enable the tools and ask Copilot to use MonitUp for the `week_2` overview. Inspect the tool call to verify the connection.

See [VS Code's official MCP setup guide](https://code.visualstudio.com/docs/agent-customization/mcp-servers). Configuration destinations differ across versions and agent harnesses; use the guided flow for your version.

**Verification scope:** the connection instructions above were checked against vendor documentation on December 29, 2026. MCP initialization, tool discovery and calls to all three tools were verified directly against the live endpoint. These checks do not constitute end-to-end testing in every client UI or vendor certification.

## Tool reference

The following reference is based on the live `tools/list` response. The complete advertised input schemas, output schemas, descriptions and annotations are preserved in [docs/tool-schemas.json](docs/tool-schemas.json).

All three tools declare `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true` and `openWorldHint: false`. Inputs are objects; no fields are required and extra properties are not accepted.

### Demo periods and measurement

| Period | Dates, inclusive | Time zone |
| --- | --- | --- |
| `week_1` | December 7–13, 2026 | `Europe/London` |
| `week_2` | December 14–20, 2026 | `Europe/London` |

`week_2` is the default/latest **fixture**, not the week before today's date. The demo has no arbitrary date ranges or real-time reporting. Minutes represent recorded foreground application usage. An individual computer can appear under multiple applications, so application computer counts should not be added together as a team total.

### `get_team_overview`

**Title:** Team Computer Activity Overview

| Input | Type | Behavior |
| --- | --- | --- |
| `period` | Optional string | `week_1` or `week_2`; defaults to `week_2` |

Example arguments:

```json
{"period":"week_2"}
```

Returns the selected period, `totalRegisteredComputers`, `computersReportingActivity`, `totalRecordedActivityMinutes`, `averageRecordedActivityMinutesPerReportingComputer` and `mostUsedApplications` (the top five by minutes). Application rows include name, minutes, distinct computers and usage percentages.

### `get_application_usage`

**Title:** Software & Application Usage Analytics

| Input | Type | Behavior |
| --- | --- | --- |
| `period` | Optional string | `week_1` or `week_2`; defaults to `week_2` |
| `application` | Optional string, 1–80 characters | Exact application name; case-insensitive, with surrounding whitespace ignored. Omit to return all nine applications, including zero usage. |

Accepted names: `AutoCAD`, `SolidWorks`, `Microsoft Excel`, `Microsoft Teams`, `Outlook`, `Adobe Acrobat`, `Google Chrome`, `Microsoft Project`, `Other applications`.

```json
{"period":"week_2","application":"AutoCAD"}
```

Returns the period, reporting computer count, total application minutes, `applicationFilter` and application rows sorted by descending usage. Each row contains `applicationName`, `usageMinutes`, `uniqueComputers`, `percentageOfReportingComputers` and `percentageOfTotalApplicationUsage`.

Percentage denominators always include **all reporting computers** and **all application minutes** in the selected week, even when the result is filtered to one application.

### `compare_periods`

**Title:** Weekly Software Usage Comparison

No inputs. Pass an empty object:

```json
{}
```

Compares baseline `week_1` with comparison `week_2`. Returns `baselinePeriod`, `comparisonPeriod`, `recordedActivityMinutes`, `computersReportingActivity` and per-application `usageMinutes` and `uniqueComputers` comparisons.

Each comparison includes `baseline`, `comparison`, `absoluteDifference`, `percentageDifference` and `percentageStatus`. Difference means **comparison minus baseline**. A zero baseline produces `percentageDifference: null` and `percentageStatus: "undefined_zero_baseline"`, including zero-to-zero comparisons; it is not a 0% or infinite change.

### Result envelope

Structured tool results contain `demo`, `data` and `error`. The `demo` object identifies the synthetic dataset and measurement/interpretation boundaries. Inspect `error` before using `data`; an error result can have `data: null`. The advertised schemas allow numeric fields as JSON numbers or numeric strings, so custom consumers should handle either representation. Use the schema snapshot for exact field types and required fields.

## Example prompts

**Start with an overview**

> Use MonitUp's get_team_overview for week_2. Summarize reporting computers, foreground application minutes and the five most-used applications. Include the exact dates and label everything as synthetic demo data.

**Review a software license renewal**

> In this hypothetical demo scenario, we pay for 45 AutoCAD licenses. Use get_application_usage for AutoCAD in week_2 and compare_periods to summarize usage evidence for a renewal review. Distinguish computers from licenses and people. List the license assignments, contract terms and longer observation history needed before recommending any reduction. Do not claim confirmed unused licenses or savings.

**Compare application adoption**

> Compare SolidWorks usage in week_1 and week_2. Show the change in foreground minutes and distinct computers, then explain what the demo can and cannot tell us about adoption.

**Handle a zero baseline**

> Compare Microsoft Project across the two demo weeks. Explain why the percentage change is undefined when the baseline is zero, using the tool's percentageStatus.

**Prepare an IT summary**

> Use MonitUp to rank all nine applications by week_2 minutes and show their share of reporting computers. Explain the denominators and avoid interpreting activity as employee productivity.

## Verified demo example

On December 29, 2026, `get_application_usage` with `{"period":"week_2","application":"AutoCAD"}` returned **32 distinct computers**, **20,695 foreground application minutes**, **69.57% of the 46 reporting computers**, and **22.47% of all application minutes**. There are 50 registered demo PCs. These are repeatable synthetic figures, not measurements from a customer organization or proof of 32 required licenses.

## Use MonitUp with your company's data

**Interested in connecting your own organization? [Request early access at info@monitup.com](mailto:info@monitup.com?subject=MonitUp%20MCP%20early%20access)** or visit [monitup.com/mcp](https://www.monitup.com/mcp).

Tell us your use case, preferred AI assistant and the software decisions you want to support. Real-account connectivity is not yet available through this public demo; no release date is promised. Do not send credentials, employee records or customer data to try the demo.

## Registry metadata, privacy and support

- [Official MCP Registry listing](https://registry.modelcontextprotocol.io/?q=com.monitup%2Fsoftware-usage-analytics-demo) and [latest Registry API record](https://registry.modelcontextprotocol.io/v0.1/servers/com.monitup%2Fsoftware-usage-analytics-demo/versions/latest)
- [server.json](server.json): Registry metadata version `0.1.1`, with this public documentation repository. Metadata versions are separate from the running server's reported version.
- [MonitUp MCP product documentation](https://www.monitup.com/mcp)
- [MonitUp privacy policy](https://www.monitup.com/privacy-policy)
- [Support and early access](mailto:info@monitup.com)

The demo provides aggregate application reports only: no real employee records, screenshots or customer-account access. Information you type into an AI assistant is subject to that provider's policies; review its privacy controls. For connection issues, include the client/version, tool name and error message when contacting support, with any secrets or personal data removed.

The Official MCP Registry and GitHub's curated MCP Registry are separate directories. This documentation does not claim GitHub MCP Registry acceptance or endorsement by any client vendor.

## Documentation license

Copyright © 2026 MonitUp. Original documentation and connection metadata in this repository are licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE). Attribute **MonitUp** and link to [this repository](https://github.com/MonitUp/monitup-mcp); indicate changes when adapting the documentation.

This license **does not cover proprietary MonitUp source code, binaries, hosted software or services**, customer data, or third-party materials. MonitUp names, logos and trademarks are not licensed by this documentation license. See [LICENSE-SCOPE.md](LICENSE-SCOPE.md) for scope and exclusions.
