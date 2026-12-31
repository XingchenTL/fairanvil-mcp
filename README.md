# FairAnvil B2A Deterministic Compilers (Remote MCP Suite)

[![mcptry](https://mcptry.com/badge/com.fairanvil/b2a-compilers)](https://mcptry.com/servers/com.fairanvil/b2a-compilers)
[![mcptry](https://mcptry.com/badge/com.fairanvil/b2a-router-mcp)](https://mcptry.com/servers/com.fairanvil/b2a-router-mcp)
[![mcptry](https://mcptry.com/badge/com.fairanvil/banking-payments-mcp)](https://mcptry.com/servers/com.fairanvil/banking-payments-mcp)
[![mcptry](https://mcptry.com/badge/com.fairanvil/accounting-tax-mcp)](https://mcptry.com/servers/com.fairanvil/accounting-tax-mcp)
[![mcptry](https://mcptry.com/badge/com.fairanvil/global-einvoicing-mcp)](https://mcptry.com/servers/com.fairanvil/global-einvoicing-mcp)
[![mcptry](https://mcptry.com/badge/com.fairanvil/payroll-hr-mcp)](https://mcptry.com/servers/com.fairanvil/payroll-hr-mcp)
[![mcptry](https://mcptry.com/badge/com.fairanvil/edi-supply-chain-mcp)](https://mcptry.com/servers/com.fairanvil/edi-supply-chain-mcp)
[![mcptry](https://mcptry.com/badge/com.fairanvil/healthcare-edi-mcp)](https://mcptry.com/servers/com.fairanvil/healthcare-edi-mcp)
[![mcptry](https://mcptry.com/badge/com.fairanvil/secops-iot-mcp)](https://mcptry.com/servers/com.fairanvil/secops-iot-mcp)

Official public documentation, MCP client configurations, and quickstart examples for **FairAnvil's 89 pre-compiled deterministic B2A compilers** (`v2.12.0`), served over remote **MCP Streamable HTTP** (`2025-03-26`) and **OpenAPI 3.1 REST**.

> **Note:** This repository hosts public documentation, client schemas, and integration examples only. All deterministic compiler execution runs remotely on Cloudflare edge servers (`https://fairanvil.com`). Zero API key is required to start (**5 free keyless trial calls**).

## Quick Links

- **Developer & Agent Portal:** https://fairanvil.com/developers.html
- **Drop-In Agent `SKILL.md`:** https://fairanvil.com/skill.md
- **OpenAPI 3.1 Spec:** https://fairanvil.com/openapi.json
- **Official MCP Registry Manifest:** https://fairanvil.com/server.json
- **Compute & Token Savings Benchmarks:** https://fairanvil.com/benchmarks.json
- **Live Public Telemetry:** https://fairanvil.com/api/v1/telemetry/public
- **Support:** support@fairanvil.com

## Remote MCP Endpoints (All 9 Published on Official MCP Registry)

| Endpoint | Registry Name | Tools | Best For |
|---|---|---:|---|
| **`https://fairanvil.com/api/mcp/router`** | `com.fairanvil/b2a-router-mcp` | **3** (2,668 B) | **Recommended.** Ultra-light meta-router with `intent` routing, compact `signature` search, auto-summary (`>12 KB`), staging & batch pipelines. |
| `https://fairanvil.com/api/mcp/banking-payments` | `com.fairanvil/banking-payments-mcp` | 18 | NACHA ACH, SEPA `pain.001`/`008`, SWIFT `MT103`/`pacs.008`/`pacs.004`/`camt.056`, `camt.053`/`054`, FIX 4.4, ISO 8583, FpML/ISDA, Basel III, Bonds |
| `https://fairanvil.com/api/mcp/accounting-tax` | `com.fairanvil/accounting-tax-mcp` | 17 | QuickBooks/Xero/1099-K, MACRS/§179, ASC 606/718/842, FIFO/LIFO/WAC, 3-way AP match, CECL/IFRS 9, UK MTD VAT, US Sales Tax Nexus |
| `https://fairanvil.com/api/mcp/global-einvoicing` | `com.fairanvil/global-einvoicing-mcp` | 13 | Peppol UBL, Factur-X/ZUGFeRD, FatturaPA, CFDI 4.0, ZATCA Phase 2, Japan T-Number, Poland KSeF, Romania e-Factura, India GST IRN, Spain Veri*Factu, Brazil NF-e & NT 2025.002 (`IBS`/`CBS`/`IS`), Hungary NAV 3.0 (SHA3-512), Greece AADE myDATA |
| `https://fairanvil.com/api/mcp/payroll-hr` | `com.fairanvil/payroll-hr-mcp` | 5 | US FICA/OASDI, US FLSA §778 Overtime (CA §510) + Form 941/FUTA/W-2 reconciliation, UK HMRC 2026/27 PAYE/NIC RTI FPS, Germany BMF PAP 2026 Lohnsteuer/PUEG SV & DATEV |
| `https://fairanvil.com/api/mcp/edi-supply-chain` | `com.fairanvil/edi-supply-chain-mcp` | 17 | ANSI X12 (`850`/`855`/`856`/`810`/`820`), UN/EDIFACT, GS1 EPCIS 2.0, ZPL, FTA/USMCA RVC & Section 301/232 duty stacking, FREE WCO HS/HTS/CN/TARIC/NCM auditor, Hazmat, EU EUDR GeoJSON, AIA G702/G703, CBAM/GHG |
| `https://fairanvil.com/api/mcp/healthcare-edi` | `com.fairanvil/healthcare-edi-mcp` | 9 | HL7 v2, FHIR R4, HIPAA X12 (`835`/`837P`/`270`/`271`/`276`/`277CA`), NCPDP D.0, NDC/LOINC/ICD-10/NPI |
| `https://fairanvil.com/api/mcp/secops-iot` | `com.fairanvil/secops-iot-mcp` | 16 | CVSS v3.1/v4.0, OpenAPI breaking-change diff, RFC 8949 CBOR / WebAuthn COSE, X.509/JWT, SPF/DMARC/DKIM, VLSM/CIDR IPv4/IPv6, HTTP SRI/CSP/CORS, Modbus CRC-16, CAN J1939 DBC, NMEA 0183/AIS |
| `https://fairanvil.com/api/mcp` | `com.fairanvil/b2a-compilers` | 89 | Full catalog mounted directly in one server. |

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

### cURL (Keyless `tools/list`, Signature Search & Single-Hop Intent Execution)

```bash
# 1. List tools on FairAnvil's 3-tool Meta-Router (2,668 bytes)
curl -sS -X POST https://fairanvil.com/api/mcp/router \
  -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'

# 2. Compact TypeScript-style signature search (0 Credits, no API key required)
curl -sS -X POST https://fairanvil.com/api/mcp/router \
  -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"search_fairanvil_compilers","arguments":{"query":"zatca saudi invoice","schema_mode":"signature","limit":3}}}'

# 3. Run a FREE compiler in a single hop (0 Credits, no API key required)
curl -sS -X POST https://fairanvil.com/api/mcp/router \
  -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"run_fairanvil_compiler","arguments":{"tool_name":"audit_hs_hts_cn_taric_schedule_b_codes","arguments":{"codes":["0101.21",{"system":"TARIC_10","code":"7208.10.0000"}]}}}}'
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
  arguments: { query: 'uk paye rti', schema_mode: 'signature', limit: 2 }
});
console.log(search.result.content[0].text);
```

## Pricing & Zero-Friction Billing

- **Free Keyless Trial:** 5 free metered calls automatically provisioned on first call (zero signup, zero API key required).
- **Free Email Bonus:** +20 additional free credits unlocked in-chat via `manage_b2a_agent_credits` (`action: "unlock_20_free_with_email"`).
- **Free Unlimited Tools:** 14 utility compilers cost **0 credits** (including WCO HS/HTS/TARIC/NCM auditor, OpenAPI diff, CVSS, X.509/JWT, RFC 8949 CBOR/WebAuthn).
- **Paid Tools:** **1 credit / call** (**0 credits charged** on `HTTP 422` validation errors).
- **Prepaid Credit Packs:** `$10` for 500 calls (`$0.020`/call) or `$49` for 3,500 calls (`$0.014`/call).

## v2.11 – v2.12 Highlights

- **Batch 9 (`v2.12.0`):** Added 7 deterministic compilers across Brazil NF-e Tax Reform NT 2025.002 (`IBS`/`CBS`/`IS`), Hungary NAV 3.0 (pure-JS FIPS 202 SHA3-512) & Greece AADE myDATA, UK HMRC 2026/27 PAYE/NIC RTI FPS, Germany BMF PAP 2026 Lohnsteuer/PUEG SV, US FLSA §778 Overtime + 941/FUTA/W-2 reconciliation, FTA/USMCA RVC & Section 301/232 duty stacking, and FREE WCO HS/HTS/CN/TARIC/NCM auditor.
- **7 Disjoint Vertical Packs:** Split out dedicated `global-einvoicing` (`13` tools) and `payroll-hr` (`5` tools) endpoints so every vertical pack stays focused and lightweight.
- **Ultra-Low-Token Engine (`v2.11.0`):** Added `schema_mode: "signature"` (`<= 377 B` single-line TypeScript signatures), zero-search single-hop `intent` + `pack` resolution, and lossless `_output: { mode: "auto" }` auto-summarization over 12 KB (default on single router calls).
- **MCP `2025-03-26` Compliance:** Frozen tool `annotations`, 100% documented `inputSchema` properties, `48x48`/`128x128` PNG icons, and linked repository metadata across all 9 Official MCP Registry manifests and SEP-2127 Server Cards.

## License

MIT License — see [`LICENSE`](./LICENSE).
