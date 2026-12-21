# MCP 2.0 Gateway & x402 Monetization (`mcp.dubwarz.live`)

JINXAI NEXUS implements the **Model Context Protocol JSON-RPC 2.0 (`2025-06-18`)** specification natively rather than bolting an external Python stdio wrapper onto a legacy GUI.

## Client Configuration (Claude Desktop, Cursor, Windsurf, Cline)

```json
{
  "mcpServers": {
    "jinxai-nexus": {
      "type": "streamable-http",
      "url": "https://mcp.dubwarz.live/MCP"
    }
  }
}
```

- **Official MCP Registry:** `io.github.aeuphoraex/jinxai-nexus-mcp` (`https://registry.modelcontextprotocol.io/v0.1/servers?search=jinxai-nexus-mcp`)
- **Discovery & Handshake:** `POST https://mcp.dubwarz.live/MCP` (`initialize`) answers unauthenticated `200 OK`.
- **Metered Compute Tools:** Paid remote compute tools return standard HTTP `402` with an **x402 v1** body on **Base USDC (`eip155:8453`)** for autonomous agent-to-service settlement.

## Verified Remote Hypersolution Chain
1. **`gguf_inspect`** — Parses GGUF v3 binary headers, tensor counts, quantization types (`Q4_0`, `Q8_0`, `F16`), and effective bits per parameter without loading full weights into VRAM.
2. **`btc158_compress`** — 2.5-bit ternary block compression achieving **12.8x compression vs FP32**, **6.4x vs FP16**, and **1.8x vs Q4_0** in **22.08 ms** measured quantize time (256x512 group-32 reference matrix).
3. **`edge_offload_plan`** — Models a 3B 2-bit payload (**0.698 GB** weights) distributed across **Browser WebGPU (20%)**, **Phone NPU (60%)**, and **CPU AVX2 (20%)** at **$1.56/mo vs $36/mo cloud-only (95.7% cost reduction)**.

## Companion Local Rust Endpoint
The local `nexus-host` binary (`127.0.0.1:8780/mcp`) exposes **16 built-in Rust MCP tools** covering module lifecycle control, live RF snapshots, Sentinel chain execution, taxonomy classification, ternary coding, and Nova Ledger prediction/scoring.

Return to [[Home]] or compare [[JINXAI NEXUS vs. ComfyUI|JINXAI-NEXUS-vs-ComfyUI]].