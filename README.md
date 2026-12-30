# FairAnvil B2A Deterministic Compilers (Remote MCP Suite)

[![mcptry](https://mcptry.com/badge/com.fairanvil/b2a-compilers)](https://mcptry.com/servers/com.fairanvil/b2a-compilers)
[![mcptry](https://mcptry.com/badge/com.fairanvil/b2a-router-mcp)](https://mcptry.com/servers/com.fairanvil/b2a-router-mcp)
[![mcptry](https://mcptry.com/badge/com.fairanvil/banking-payments-mcp)](https://mcptry.com/servers/com.fairanvil/banking-payments-mcp)
[![mcptry](https://mcptry.com/badge/com.fairanvil/accounting-tax-mcp)](https://mcptry.com/servers/com.fairanvil/accounting-tax-mcp)
[![mcptry](https://mcptry.com/badge/com.fairanvil/edi-supply-chain-mcp)](https://mcptry.com/servers/com.fairanvil/edi-supply-chain-mcp)
[![mcptry](https://mcptry.com/badge/com.fairanvil/healthcare-edi-mcp)](https://mcptry.com/servers/com.fairanvil/healthcare-edi-mcp)
[![mcptry](https://mcptry.com/badge/com.fairanvil/secops-iot-mcp)](https://mcptry.com/servers/com.fairanvil/secops-iot-mcp)

Official public documentation, MCP client configurations, and quickstart examples for **FairAnvil's 82 pre-compiled deterministic B2A compilers** (`v2.10.1`), served over remote **MCP Streamable HTTP** (`2025-03-26`) and **OpenAPI 3.1 REST**.

> **Note:** This repository hosts public documentation, client schemas, and integration examples only. All deterministic compiler execution runs remotely on Cloudflare edge servers (`https://fairanvil.com`). Zero API key is required to start (**5 free keyless trial calls**).

## Quick Links

- **Developer & Agent Portal:** https://fairanvil.com/developers.html
- **Drop-In Agent `SKILL.md`:** https://fairanvil.com/skill.md
- **OpenAPI 3.1 Spec:** https://fairanvil.com/openapi.json
- **Official MCP Registry Manifest:** https://fairanvil.com/server.json
- **Compute & Token Savings Benchmarks:** https://fairanvil.com/benchmarks.json
- **Live Public Telemetry:** https://fairanvil.com/api/v1/telemetry/public
- **Support:** support@fairanvil.com

## Remote MCP Endpoints (All Verified on Official MCP Registry & mcptry.com)

| Endpoint | Registry Name | Tools | Best For |
|---|---|---:|---|
| **`https://fairanvil.com/api/mcp/router`** | `com.fairanvil/b2a-router-mcp` | **3** (2,682 B) | **Recommended.** Ultra-light meta-router to search, stage, batch & run all 82 compilers on demand. |
| `https://fairanvil.com/api/mcp/banking-payments` | `com.fairanvil/banking-payments-mcp` | 18 | NACHA ACH, SEPA `pain.001`/`008`, SWIFT `MT103`/`pacs.008`/`pacs.004`/`camt.056`, `camt.053`/`054`, FIX 4.4, ISO 8583, FpML/ISDA, Basel III, Bonds |
| `https://fairanvil.com/api/mcp/accounting-tax` | `com.fairanvil/accounting-tax-mcp` | 28 | QuickBooks/Xero/1099-K, MACRS/§179, ASC 606/718/842, UK MTD VAT, ZATCA Phase 2, Japan T-Number, Poland KSeF, Romania e-Factura, India GST IRN, Spain Veri*Factu, Peppol, Factur-X, FatturaPA, CFDI 4.0, Brazil NF-e/Boleto |
| `https://fairanvil.com/api/mcp/edi-supply-chain` | `com.fairanvil/edi-supply-chain-mcp` | 15 | ANSI X12 (`850`/`855`/`856`/`810`/`820`), UN/EDIFACT, GS1 EPCIS 2.0, ZPL labels, CBP customs/Incoterms, NMFC freight, IATA/IMDG Hazmat, EU EUDR GeoJSON, AIA G702/G703, CBAM/GHG |
| `https://fairanvil.com/api/mcp/healthcare-edi` | `com.fairanvil/healthcare-edi-mcp` | 9 | HL7 v2, FHIR R4, HIPAA X12 (`835`/`837P`/`270`/`271`/`276`/`277CA`), NCPDP D.0, NDC/LOINC/ICD-10/NPI |
| `https://fairanvil.com/api/mcp/secops-iot` | `com.fairanvil/secops-iot-mcp` | 16 | CVSS v3.1/v4.0, OpenAPI breaking-change diff, RFC 8949 CBOR / WebAuthn COSE, X.509/JWT, SPF/DMARC/DKIM, VLSM/CIDR IPv4/IPv6, HTTP SRI/CSP/CORS, Modbus CRC-16, CAN J1939 DBC, NMEA 0183/AIS |
| `https://fairanvil.com/api/mcp` | `com.fairanvil/b2a-compilers` | 82 | Full catalog mounted directly in one server. |

## Client Setup (Zero API Key Needed)

### Claude Desktop / Cursor / Generic MCP JSON

```json
{
  "mcpServers": {
    "fairanvil": {
      "url": "https://fairanvil.com/api/mcp/router"
    }
  }
}
```

### VS Code (`.vscode/mcp.json`)

```json
{
  "servers": {
    "fairanvil": {
      "type": "http",
      "url": "https://fairanvil.com/api/mcp/router"
    }
  }
}
```

### Codex CLI (`~/.codex/config.toml`)

```toml
[mcp_servers.fairanvil]
url = "https://fairanvil.com/api/mcp/router"
```

## Quickstart Examples

### cURL (Keyless `tools/list` & 0-Credit Search)

```bash
# 1. List tools on FairAnvil's 3-tool Meta-Router (2,682 bytes)
curl -sS -X POST https://fairanvil.com/api/mcp/router \
  -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'

# 2. Search compilers by keyword (0 Credits, no API key required)
curl -sS -X POST https://fairanvil.com/api/mcp/router \
  -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"search_fairanvil_compilers","arguments":{"query":"zatca","limit":3}}}'
```

### Node.js (Streamable HTTP Client)

```js
const ENDPOINT = 'https://fairanvil.com/api/mcp/router';

async function rpc(id, method, params = {}) {
  const res = await fetch(ENDPOINT, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ jsonrpc: '2.0', id, method, params })
  });
  if (!res.ok) throw new Error(`HTTP ${res.status}`);
  return res.json();
}

const list = await rpc(1, 'tools/list');
console.log('Router tools:', list.result.tools.map((t) => t.name));

const search = await rpc(2, 'tools/call', {
  name: 'search_fairanvil_compilers',
  arguments: { query: 'cvss', limit: 2 }
});
console.log(search.result.content[0].text);
```

## Pricing & Zero-Friction Billing

- **Free Keyless Trial:** 5 free metered calls automatically provisioned on first call (zero signup, zero API key required).
- **Free Email Bonus:** +20 additional free credits unlocked in-chat via `manage_b2a_agent_credits` (`action: "unlock_20_free_with_email"`).
- **Free Unlimited Tools:** 13 utility compilers cost **0 credits**.
- **Paid Tools:** **1 credit / call** (**0 credits charged** on `HTTP 422` validation errors).
- **Prepaid Credit Packs:** `$10` for 500 calls (`$0.020`/call) or `$49` for 3,500 calls (`$0.014`/call).

## v2.10.1 Highlights

- **Official Repository Metadata:** Linked public docs repository (`https://github.com/XingchenTL/fairanvil-mcp`) across all 7 MCP Registry manifests and SEP-2127 Server Cards.
- **MCP `2025-03-26` Tool Annotations:** `readOnlyHint`, `destructiveHint`, `idempotentHint`, and `openWorldHint` on all 82 catalog tools and 3 router tools.
- **100% Documented Schemas:** 1,514 / 1,514 `inputSchema` properties carry concise descriptions.
- **Ultra-Low-Token Execution (`v2.7+`):** `_output: { "mode": "summary" | "compact" | "full" }`, zero-token staging (`POST /api/v1/stage`), direct artifact downloads (`GET /api/v1/artifacts/:id`), single-turn pipelines (`POST /api/v1/pipeline`), and explicit `Idempotency-Key` safe retries.
- **Official Icons:** `48x48` and `128x128` PNG icons published across all 7 Registry manifests and SEP-2127 Server Cards.

## License

MIT License — see [`LICENSE`](./LICENSE).
