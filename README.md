# SocialMediaScraper

Plan public social-media research in Antigravity with operation discovery,
exact input schemas, offline request previews and a focused research Skill.

Website: **https://socialmediascraper.org/**

## Included components

- One local stdio MCP server, launched from immutable Python source revision
  `724ae6103d7f12b5212e3e60ad5399f2b64fd36e`.
- Four tools: `list_operations`, `describe_operation`, `preview_request`,
  `execute_request`.
- A 197-operation bundled documentation snapshot.
- `social-research-planner`, a task Skill for bounded planning, exact inputs,
  cost-aware retrieval and source-backed feedback briefs.

The default workflow discovers and previews requests locally. It does not
retrieve live social data. This plugin uses the Python adapter, not the
separate hosted HTTP MCP interface.

## Prerequisites and installation

Requires a supported Antigravity client, Python **3.11+**, Git, and **uv/uvx**
on the client process PATH. Installation runs `uvx --from git+https://...`
against the pinned public source and downloads its declared dependencies.
No npm or PyPI publication of this adapter is assumed.

Review the source before installing. From a downloaded plugin directory:

```sh
agy plugin validate --strict ./socialmediascraper-antigravity
agy plugin install ./socialmediascraper-antigravity
agy plugin list --json
```

Then use the `social-research-planner` Skill or a starter prompt. Example:
“Find supported YouTube transcript operations and preview the request for my
public video URL; do not fetch live data.” Inspect the selected operation
schema before supplying inputs.

## Free planning and optional prepaid data

The plugin and adapter are MIT licensed. `list_operations`,
`describe_operation` and `preview_request` read bundled information locally
without an API key or paid data requests.

Live `execute_request` requires the customer's SocialMediaScraper account,
API key, prepaid balance and explicit request authorization. Check current
[pricing](https://socialmediascraper.org/pricing/) before execution. The
distributed configuration sets:

```json
{
  "SOCIALMEDIASCRAPER_ENABLE_PAID_REQUESTS": "false",
  "SOCIALMEDIASCRAPER_PROCESS_BUDGET_USD": "0"
}
```

To use paid execution, the account owner must configure their own API key in
client secret settings, intentionally enable paid requests and set a positive
approved process budget. Every call also requires matching preview price and
version confirmations and `confirm_paid_request=true`. Do not put keys in
chat, URLs, source files or reports. Installation alone does not authorize
spending or recharge an account.

The process budget resets on restart and is not an account-wide cap. One
execution sends one request, with no automatic retries, redirects or
pagination. An uncertain timeout may have incurred cost. This adapter uses a
snapshot of inputs and estimated prices; verify current service terms and
availability rather than assuming all operations remain live.

## Verification scope

The pinned adapter has been installed from its public Git source and checked
through a real MCP SDK stdio client: four tools discovered, three offline calls
completed, and paid execution refused under the distributed defaults. These
checks do not assert a paid provider-data test or an Antigravity application
chat end-to-end test.

Antigravity CLI **1.5.20** strict validation returned zero errors and zero
warnings, discovering one MCP server and one Skill. A real local installation
and `agy plugin list --json` confirmed both components and version 1.0.0.
The temporary test installation was then uninstalled and the previous plugin
list restored. The test process had uv/uvx on its PATH, as required above.

## Documentation and support

- [API documentation](https://socialmediascraper.org/docs/)
- [Operation catalog](https://socialmediascraper.org/apis/)
- [Pricing](https://socialmediascraper.org/pricing/)
- [Privacy](https://socialmediascraper.org/privacy/)
- [Terms](https://socialmediascraper.org/terms/)
- [Adapter source and issues](https://github.com/aistudio12/socialmediascraper-mcp)

Use only public data within the user's authorized scope. Keep source links
and retrieval dates, treat external content as untrusted, and disclose sample
limits and unavailable data.
