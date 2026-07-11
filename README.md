## Systems engineer · Rust / Go

Two decades of production software. The last ten years — high-load Go microservices
for US healthcare platforms: HIPAA compliance, fault-tolerant PostgreSQL (Patroni HA),
Kubernetes (GKE), multi-tenant sharded architectures.

Now building in **Rust**: developer tooling for AI coding agents, Solana programs,
and mobile backends.

### Building now

| Project | What it is |
|---|---|
| [code-search-mcp](https://github.com/rutmir/code-search-mcp) | Semantic code-search MCP server for Claude Code / Cursor — hybrid retrieval (embeddings + BM25 + reranking), tree-sitter AST chunking for 9 languages; 30–100× fewer tokens per codebase exploration |
| [lsp-bridge-mcp](https://github.com/rutmir/lsp-bridge-mcp) | Bridges rust-analyzer and the Dart language server to AI agents — exact go-to-definition / references / implementations instead of grep heuristics |
| [flutter-build-mcp](https://github.com/rutmir/flutter-build-mcp) | Wraps `flutter build / test / analyze` into structured JSON diagnostics for agent fix→build→fix loops |
| [solana-crowdfunding](https://github.com/rutmir/solana-crowdfunding) | Whitelist-gated on-chain crowdfunding pool: PDA vaults, deposit-burn mechanics, founder-certificate NFTs (Anchor) |
| [faith_compass](https://github.com/rutmir/faith_compass) · [meditation_timer](https://github.com/rutmir/meditation_timer) | Flutter apps with Rust (Axum) backends and LLM integration, published on Google Play |

**Stack:** Rust (Tokio, Axum, tree-sitter) · Go · PostgreSQL / Patroni · Kubernetes · Docker · Flutter · Solana / Anchor

**Domain:** fintech-oriented — degree in financial analysis, FSFR series 1.0 certificates.
I build systems where the margin for error is zero.

🌐 [roex.pro](https://roex.pro) · ✈️ [@rutmir](https://t.me/rutmir)
