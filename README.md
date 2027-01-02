# FairAnvil B2A Deterministic Compilers (Remote MCP Suite)

[![mcptry](https://mcptry.com/badge/com.fairanvil/b2a-compilers)](https://mcptry.com/servers/com.fairanvil/b2a-compilers)
[![mcptry](https://mcptry.com/badge/com.fairanvil/b2a-router-mcp)](https://mcptry.com/servers/com.fairanvil/b2a-router-mcp)
[![mcptry](https://mcptry.com/badge/com.fairanvil/banking-payments-mcp)](https://mcptry.com/servers/com.fairanvil/banking-payments-mcp)
[![mcptry](https://mcptry.com/badge/com.fairanvil/accounting-tax-mcp)](https://mcptry.com/servers/com.fairanvil/accounting-tax-mcp)
[![mcptry](https://mcptry.com/badge/com.fairanvil/global-einvoicing-mcp)](https://mcptry.com/servers/com.fairanvil/global-einvoicing-mcp)
[![mcptry](https://mcptry.com/badge/com.fairanvil/payroll-hr-mcp)](https://mcptry.com/servers/com.fairanvil/payroll-hr-mcp)
[![mcptry](https://mcptry.com/badge/com.fairanvil/quant-xbrl-mcp)](https://mcptry.com/servers/com.fairanvil/quant-xbrl-mcp)
[![mcptry](https://mcptry.com/badge/com.fairanvil/edi-supply-chain-mcp)](https://mcptry.com/servers/com.fairanvil/edi-supply-chain-mcp)
[![mcptry](https://mcptry.com/badge/com.fairanvil/healthcare-edi-mcp)](https://mcptry.com/servers/com.fairanvil/healthcare-edi-mcp)
[![mcptry](https://mcptry.com/badge/com.fairanvil/secops-iot-mcp)](https://mcptry.com/servers/com.fairanvil/secops-iot-mcp)

Official public documentation, MCP client configurations, and quickstart examples for **FairAnvil's 99 pre-compiled deterministic B2A compilers** (`v2.18.0`), served over remote **MCP Streamable HTTP** (`2024-11-05` / `2025-03-26` / `2025-06-18`) and **OpenAPI 3.1 REST** — alongside **82 free zero-login browser calculators** under `https://fairanvil.com/tools/`.

> **Note:** This repository hosts public documentation, client schemas, and integration examples only. All deterministic compiler execution runs remotely on Cloudflare edge servers (`https://fairanvil.com`). Zero API key is required to start (**5 free keyless trial calls**).

## Quick Links

- **Developer & Agent Portal:** https://fairanvil.com/developers.html
- **82 Free Browser Calculators:** https://fairanvil.com/tools/
- **Drop-In Agent `SKILL.md`:** https://fairanvil.com/skill.md
- **OpenAPI 3.1 Spec:** https://fairanvil.com/openapi.json
- **Official MCP Registry Manifest:** https://fairanvil.com/server.json
- **Compute & Token Savings Benchmarks:** https://fairanvil.com/benchmarks.json
- **Live Public Telemetry:** https://fairanvil.com/api/v1/telemetry/public
- **Support:** support@fairanvil.com

## Remote MCP Endpoints (All 10 Published on Official MCP Registry)

| Endpoint | Registry Name | Tools | Best For |
|---|---|---:|---|
| **`https://fairanvil.com/api/mcp/router`** | `com.fairanvil/b2a-router-mcp` | **3** (2,725 B) | **Recommended.** Ultra-light meta-router with `intent` routing, compact `signature` search, auto-summary (`>12 KB`), chunked replay, staging & pipelines. |
| `https://fairanvil.com/api/mcp/banking-payments` | `com.fairanvil/banking-payments-mcp` | 18 | NACHA ACH, SEPA `pain.001`/`008`, SWIFT `MT103`/`pacs.008`/`pacs.004`/`camt.056`, `camt.053`/`054`, FIX 4.4, ISO 8583, FpML/ISDA, Basel III, Bonds |
| `https://fairanvil.com/api/mcp/accounting-tax` | `com.fairanvil/accounting-tax-mcp` | 18 | Amazon SP-API V2 settlements, QuickBooks/Xero/1099-K, MACRS/§179, ASC 606/718/842, FIFO/LIFO/WAC, 3-way AP match, CECL/IFRS 9, UK MTD VAT, US Sales Tax Nexus |
| `https://fairanvil.com/api/mcp/global-einvoicing` | `com.fairanvil/global-einvoicing-mcp` | 17 | Peppol UBL, Factur-X, FatturaPA, CFDI 4.0, ZATCA Phase 2, Japan T-Number, Poland KSeF, Romania e-Factura, India GST IRN, Spain Veri*Factu, Brazil NF-e & NT 2025.002 (`IBS`/`CBS`/`IS`), Hungary NAV 3.0 (SHA3-512), Greece myDATA, EU OSS/IOSS VAT, France PPF/CDAR/Flux 10, Malaysia LHDN MyInvois, Turkey GİB UBL-TR/Tevkifat |
| `https://fairanvil.com/api/mcp/payroll-hr` | `com.fairanvil/payroll-hr-mcp` | 5 | US FICA/OASDI, US FLSA §778 Overtime (CA §510) + Form 941/FUTA/W-2 reconciliation, UK HMRC 2026/27 PAYE/NIC RTI FPS, Germany BMF PAP 2026 Lohnsteuer/PUEG SV & DATEV |
| `https://fairanvil.com/api/mcp/quant-xbrl` | `com.fairanvil/quant-xbrl-mcp` | 6 | IFRS 17 CSM/Loss Component, Solvency II SCR/MCR & Cornish-Fisher VaR/CVaR, FX Garman-Kohlhagen & Black-76 Greeks/IV, CLO/ABS OC/IC waterfall, FREE XBRL/iXBRL ESEF auditor |
| `https://fairanvil.com/api/mcp/edi-supply-chain` | `com.fairanvil/edi-supply-chain-mcp` | 17 | ANSI X12 (`850`/`855`/`856`/`810`/`820`), UN/EDIFACT, GS1 EPCIS 2.0, ZPL, FTA/USMCA RVC & Section 301/232 duty stacking, FREE WCO HS/HTS/CN/TARIC/NCM auditor, Hazmat, EU EUDR GeoJSON, AIA G702/G703, CBAM/GHG |
| `https://fairanvil.com/api/mcp/healthcare-edi` | `com.fairanvil/healthcare-edi-mcp` | 9 | HL7 v2, FHIR R4, HIPAA X12 (`835`/`837P`/`270`/`271`/`276`/`277CA`), NCPDP D.0, NDC/LOINC/ICD-10/NPI |
| `https://fairanvil.com/api/mcp/secops-iot` | `com.fairanvil/secops-iot-mcp` | 16 | CVSS v3.1/v4.0, OpenAPI breaking-change diff, RFC 8949 CBOR / WebAuthn COSE, X.509/JWT, SPF/DMARC/DKIM, VLSM/CIDR IPv4/IPv6, HTTP SRI/CSP/CORS, Modbus CRC-16, CAN J1939 DBC, NMEA 0183/AIS |
| `https://fairanvil.com/api/mcp` | `com.fairanvil/b2a-compilers` | 99 | Full catalog mounted directly in one server. |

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

```bash
# 1. List tools on FairAnvil's 3-tool Meta-Router (2,725 bytes)
curl -sS -X POST https://fairanvil.com/api/mcp/router \
  -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'

# 2. Auto-detecting FREE HS/HTS/TARIC/NCM auditor (0 Credits, no API key required)
curl -sS -X POST https://fairanvil.com/api/mcp/router \
  -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"run_fairanvil_compiler","arguments":{"tool_name":"audit_hs_hts_cn_taric_schedule_b_codes","arguments":{"codes":["0101.21","7208.10.0000"]}}}}'

# 3. FREE XBRL / Inline iXBRL ESEF Calculation Linkbase auditor (0 Credits)
curl -sS -X POST https://fairanvil.com/api/mcp/router \
  -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"run_fairanvil_compiler","arguments":{"tool_name":"audit_xbrl_ixbrl_esef_calculation_linkbase","arguments":{"facts":[{"concept":"Assets","context_ref":"a","value":"0.3"},{"concept":"Liabilities","context_ref":"a","value":"0.1"},{"concept":"StockholdersEquity","context_ref":"a","value":"0.2"}]}}}}'
```

## Pricing & Zero-Friction Billing

- **Free Keyless Trial:** 5 free metered calls automatically provisioned on first call (zero signup, zero API key required).
- **Free Email Bonus:** +20 additional free credits unlocked in-chat via `manage_b2a_agent_credits` (`action: "unlock_20_free_with_email"`).
- **In-Chat 1-Step Checkout (v2.18.0):** Agents can mint a pre-linked dynamic Creem checkout link directly inside chat via `manage_b2a_agent_credits` (`action: "create_checkout_session"`, `pack: "100"` for `$1.99` / 100 calls, `"500"` for `$10`, or `"3500"` for `$49`).
- **Free Unlimited Tools:** 15 utility compilers cost **0 credits** (including WCO HS/HTS/TARIC/NCM auditor, XBRL/iXBRL ESEF auditor, OpenAPI diff, CVSS, X.509/JWT, RFC 8949 CBOR/WebAuthn).
- **Paid Tools:** **1 credit / call** (**0 credits charged** on `HTTP 422` validation errors, which now include a runnable `schema_hint.minimal_example`).
- **B2A Micro-Starter Pack:** **`$1.99` USD** for **100 calls** (`$0.0199`/call, never expires) — one-click dynamic checkout via `manage_b2a_agent_credits` (`action: "create_checkout_session"`), `POST /api/v1/credits/checkout-session` (`pack: "100"`), or the [developer portal](https://fairanvil.com/developers.html#topup).
- **Prepaid Credit Packs:** **`$10` USD** for 500 calls (`$0.020`/call) or **`$49` USD** for 3,500 calls (`$0.014`/call).
- **Human Ledger Companion:** 7-day quick pass (`$2.99`), monthly (`$9`), 2027 tax pass (`$19`), and annual (`$69`) plans at https://fairanvil.com/ledger.html.

## v2.15 – v2.18.0 Highlights

- **v2.18.0 — In-Chat `$1.99` Checkout, Wave-2 422 Smoothing & +6 Free Browser Tools:** Added `manage_b2a_agent_credits` `action: "create_checkout_session"` (`$1.99` / 100-call Micro-Starter default), proactive low-balance `urgent_agent_instruction` & `can_unlock_20_free_with_email` on metered `200` responses, `?autocheckout=1` instant reload redirect, zero-overhead `schema_hint.minimal_example` on `HTTP 422` responses (0 bytes added to `tools/list`), Wave-2 alias smoothing across 7 high-volume compilers (CVSS, NCPDP D.0, Marketplace CSV, HIPAA 837P, FHIR R4, Amazon V2, COSE/CBOR), and 6 new zero-login browser calculators (`76 → 82` tools: Turkey GİB UBL-TR/Tevkifat, India GST IRN/GSTIN, Spain Veri*Factu SHA-256 Huella, US FLSA Overtime/941, CVSS v3.1/v4.0, XBRL/iXBRL SEC/ESEF Auditor).
- **v2.17.1 — Evening First-Call Ergonomics Polish:** Smoothed parameter aliases and pure/deterministic normalization across 7 high-traffic compilers (`compile_france_ppf_facturation_cdar_ereporting`, `audit_xbrl_ixbrl_esef_calculation_linkbase`, `compile_us_flsa_overtime_941_futa_w2_reconciler`, `compile_zatca_phase2_saudi_einvoice_tlv_qr`, `compile_emvco_merchant_qr_payload`, `audit_hs_hts_cn_taric_schedule_b_codes`, `audit_medical_ndc_loinc_icd10_rx_identifiers`) with zero relaxation of statutory checksums or calendar validation.
- **v2.17.0 — Zero-PII `error_code` Telemetry, Hardened Webhooks & +6 Free Tools:** Added static allowlisted `error_code` classification and `top_422_reasons` on `/api/v1/telemetry/public`, live Creem HMAC-SHA256 webhook signature enforcement (with authenticated `/v1/checkouts` upstream verification fallback), alias smoothing across 8 compilers, and 6 new zero-login browser calculators (`70 → 76` tools).
- **v2.16.0 — Ultra-Low-Price Icebreaker Packs:** Launched the `$1.99` / 100-call B2A Micro-Starter pack (featured first in `HTTP 402` `user_action_markdown` and the express checkout banner) and the `$2.99` Human Ledger 7-Day Quick Pass.
- **v2.15.0 — Dynamic Checkout Sessions & +5 Free Tools:** Added `POST /api/v1/credits/checkout-session` with buyer-email auto-provisioning, express inline `+20` email unlock banner on `/developers.html`, rolling 24h `validation_422_by_tool` telemetry, and 5 interactive browser calculators (Brazil NT 2025.002 IBS/CBS, EU OSS/IOSS VAT, Amazon Settlement V2 → QuickBooks/Xero, UK PAYE/NIC, Germany Lohnsteuer).
- **Official MCP Registry:** All **10** server manifests published with `48x48`/`128x128` PNG icons, frozen tool `annotations`, 100% documented properties, and linked docs repository metadata.

## License

MIT License — see [`LICENSE`](./LICENSE).
