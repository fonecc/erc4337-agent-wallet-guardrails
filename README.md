# ERC-4337 AI Agent Wallet Guardrails (Reference Patterns)

[![Tests status](https://github.com/fonecc/erc4337-agent-wallet-guardrails/actions/workflows/test.yml/badge.svg?branch=main&event=push)](https://github.com/fonecc/erc4337-agent-wallet-guardrails/actions/workflows/test.yml)

Reference patterns and security checklist for giving autonomous AI agents bounded EVM payment permissions without handing over a master private key.

[简体中文](README.zh-CN.md)

## Foundry Demo Architecture

```mermaid
flowchart TD
    Owner["Owner: separate management key"] -->|Grant or revoke a session| Wallet["SessionWallet: on-chain policy"]
    Agent["Agent: isolated session key"] -->|Sign a payment request| Relay["Relayer: no agent private key required"]
    Relay -->|Call pay| Wallet
    Wallet --> Check{"Valid signature, nonce, budget, recipient, and active session?"}
    Check -->|Deduct budget and increment nonce| Recipient["Approved recipient receives ETH"]
    Check -->|Reject| Revert["Transaction reverts"]
    Wallet -.->|Read confirmed grant| Backend["Backend registration: retry API only"]
```

## 15-second local test demo

![Foundry terminal demo: 7 tests passed, 0 failed](docs/assets/foundry-test.gif)

## Quickstart

Install [Git](https://git-scm.com/) and [Foundry](https://getfoundry.sh/) first. The first run may download Solidity 0.8.30; tests do not require an RPC endpoint, private keys, or deployment.

```bash
git clone https://github.com/fonecc/erc4337-agent-wallet-guardrails.git
cd erc4337-agent-wallet-guardrails
forge test -vv
```

Expected: **7 passed, 0 failed**. The demo validates and executes payments in one `pay` call; it does not implement ERC-4337 `EntryPoint`, `validateUserOp`, or backend registration. The dashed line shows where backend integration would fit. See the [Foundry demo guide](docs/foundry-demo.md).

## Why EOAs Break for Autonomous Agents
If an LLM agent holds a raw EOA private key, a single prompt injection or tool-calling bug drains the entire wallet. Putting spending rules only inside your backend API doesn't protect you if the signing key itself leaks.

## Core Guardrail Architecture
1. **Key Separation**: The owner reviews policy parameters (asset, cap, recipient scope, expiry) and authorizes only the agent's public address. The agent signs inside its own isolated Node.js runtime.
2. **Contract-Enforced Validation**: Spending caps and expiry checks happen on-chain during ERC-4337 `UserOperation` validation—not in prompt instructions.
3. **Revocation Blocks Pre-Signed Ops**: When the owner revokes a session, even a `UserOperation` signed before revocation is rejected by the Guard during bundler validation.
4. **Decoupled On-Chain vs. API Sync**: Separate chain confirmation from backend registration so a transient API error retries registration without sending duplicate on-chain grant transactions.
5. **Mandatory Key Rotation**: Re-authorizing after revocation requires a fresh agent public key to prevent stale session replay.

## Full Source Code & Custom Integration
Need the complete working stack (**Solidity + ERC-4337 + Foundry + Next.js + viem**) with owner approval UI, session dashboard, and custom integration into your agent runtime?

- Product architecture & walkthrough: [Agent Wallet Guard — Fone (0xF1)](https://fone.cc/products/agent-wallet-guard/)
- Permission & execution flow: [Permissions & Execution Spec](https://fone.cc/products/agent-wallet-guard/permissions/)
- Custom Web3 & AI Agent engineering: [AI Agent Development Services](https://fone.cc/services/ai-agent-development/)
