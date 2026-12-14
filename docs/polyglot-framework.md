# Polyglot MCP Kit Framework (`MCP / CLI -> API`)

**MCP Kit** is a 4-repository polyglot framework for building strictly typed, dual-surface (**MCP + CLI**) servers that share a single in-process domain API—eliminating the `MCP -> CLI -> API` subprocess anti-pattern across TypeScript, Go, and Python.

- **Live Documentation Portal:** [mcp-kit.helms.ai](https://mcp-kit.helms.ai/) ([Docs Browser](https://mcp-kit.helms.ai/docs))

## The 4-Repository Family

All four repositories are documented together on [mcp-kit.helms.ai](https://mcp-kit.helms.ai/) and grouped under `Helms-AI/mcp-kit` using the `helms-group-schema-polyglot-runtime` topic protocol:

| Repository                                                          | Role                                                                                | Package / Module                 | Runtime Stack                                                        |
| :------------------------------------------------------------------ | :---------------------------------------------------------------------------------- | :------------------------------- | :------------------------------------------------------------------- |
| [**`Helms-AI/mcp-kit`**](https://github.com/Helms-AI/mcp-kit)       | Umbrella, canonical `OperationSpec v1` schema, shared docs & backward-compat facade | `@helms-ai/mcp-kit`              | Spec, docs, legacy TS exports                                        |
| [**`Helms-AI/mcp-kit-ts`**](https://github.com/Helms-AI/mcp-kit-ts) | TypeScript runtime (`helms-group-role-ts`)                                          | `@helms-ai/mcp-kit-ts`           | Strict TS + `@modelcontextprotocol/sdk` + Zod + `./commands`         |
| [**`Helms-AI/mcp-kit-go`**](https://github.com/Helms-AI/mcp-kit-go) | Go runtime (`helms-group-role-go`)                                                  | `github.com/Helms-AI/mcp-kit-go` | Go generics `Spec[In, Out]` + `go-sdk/mcp` + CLI/MCP parity          |
| [**`Helms-AI/mcp-kit-py`**](https://github.com/Helms-AI/mcp-kit-py) | Python runtime (`helms-group-role-py`)                                              | `helms-mcp-kit` (`mcp_kit_py`)   | Strict Python `Generic[TIn, TOut]` + Stdio JSON-RPC + CLI dispatcher |

## Architecture

1. **Canonical Contract (`schemas/mcp-operation-spec.v1.json`)**:
   Each server declares its operations once—CLI path, MCP tool name/title/description (`[WRITE]` + `readOnlyDescription`), JSON Schema `inputSchema`/`outputSchema`, and policy (`read` | `write` | `destructive`, `audit`, `idempotent`).
2. **Polyglot Codegen & Black-Box TCK (`Helms-AI/harness-spi`)**:
   `harness-spi`'s `codegen-core` compiles `OperationSpec v1` into typed `Input`/`Output` DTOs, a single dual-surface `CommandSpec` registry, CLI router, MCP registration, and typed client SDK stubs for **TypeScript (`ts-kit` & `ts-zero-dep`)**, **Go (`go`)**, and **Python (`py`)**. The `mcp-server-runtime@1` TCK verifies CLI ↔ MCP parity and runtime guards across all three languages.
3. **Idiomatic Per-Language Runtimes (`mcp-kit-ts`, `mcp-kit-go`, `mcp-kit-py`)**:
   Every runtime enforces the same core invariants in-process:
   - `x-mcp-read-only: true` strips write/destructive tools and swaps descriptions to `readOnlyDescription`.
   - `[WRITE]` prefix and `<toolPrefix>_` naming invariants are validated at startup.
   - `x-request-id` correlation flows through structured logs and write audit trails.
   - File-based token stores are refused inside Kubernetes (`KUBERNETES_SERVICE_HOST`).
   - `/healthz` and `/readyz` readiness endpoints are standardized across hosted servers.

## Topic Grouping Schema (`helms-ctl`)

All four repositories participate in the `helms-group-mcp-kit` group with schema `polyglot-runtime`:

- Primary site/docs hub (`Helms-AI/mcp-kit`): `helms-group-mcp-kit`, `helms-group-primary`, `helms-group-schema-polyglot-runtime`, `helms-project`, `helms-project-mcp-kit`, `helms-project-primary`
- Language runtime companions (`mcp-kit-ts`, `mcp-kit-go`, `mcp-kit-py`): `helms-group-mcp-kit`, `helms-group-role-{ts|go|py}`, `helms-project`, `helms-project-mcp-kit`
