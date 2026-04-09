# 🔓 How $25 Million Left Resolv Labs — And Why the Code Was Never the Problem

> **Date:** April 7, 2026  
> **Protocol:** Resolv Labs (USR stablecoin)  
> **Loss:** ~$25 million USD  
> **Vector:** Supply chain attack → private key compromise → unbounded minting  
> **Status:** Funds unrecovered. Protocol paused.

---

## Overview

On the night of March 22nd, 2026, an attacker deposited roughly **$300,000 in USDC** and walked away with approximately **$25 million in ETH**.

They didn't find a bug in a smart contract. They didn't exploit a reentrancy loop or manipulate an oracle. They got a key — a single off-chain signing key — and the protocol had no way to stop them from using it.

Eighty million unbacked USR tokens were minted in two transactions. USR crashed 97% within 17 minutes. By morning, the damage had spread across at least a dozen integrated lending markets, vault curators, and yield products.

Eighteen audits. A $500,000 bug bounty. A risk assessment published five days before the exploit.

None of it mattered.

---

## The Architecture That Made This Possible

Resolv's USR minting was **not permissionless** — by design. Every swap request required authorization from a privileged off-chain backend known as `SERVICE_ROLE`.

This was intentional. The two-step deposit-and-mint flow was meant to add an extra control layer between user capital and token issuance.

The problem: that control layer was a **single EOA** with no on-chain ceiling on what it could authorize, no multisig requirement, and sole authority over multiple contracts:

- `USR` minting
- `ExternalRequestsCoordinator`
- `ResolvRequestsMgr`

One key. Multiple blast radii. No circuit breaker.

```
Compromised SERVICE_ROLE EOA: 0x15CAd41e6BdCaDc7121ce65080489C92CF6de398
```

The key had held this authority since **May 2024** — nearly two years — sitting inside Resolv's cloud infrastructure, never rotated, never sharded, never wrapped in a multisig.

As Resolv's own post-mortem put it: the threat model was simply *"the key won't leak."*

It did.

---

## The Attack, Step by Step

### 1. Supply Chain Entry

The attack didn't start inside Resolv. It started at a **third-party project** where a Resolv contractor had previously contributed.

When that project was compromised, the attackers obtained a **GitHub credential** linked to the contractor's account. That credential opened a door into Resolv's own code repositories.

### 2. CI/CD Exfiltration

Once inside, the attackers deployed a **malicious CI/CD workflow** that silently exfiltrated infrastructure credentials — specifically crafted to avoid triggering outbound network traffic detection.

After extraction, they removed their own repository access to minimize forensic footprint.

### 3. Cloud Reconnaissance

The extracted credentials provided access to **Resolv's cloud infrastructure**. Over the following days, the attackers enumerated services and probed for API keys, conducting quiet reconnaissance while the team was unaware.

### 4. Privilege Escalation

Gaining signing authority over the minting key wasn't immediate. Multiple escalation attempts were denied. The attackers ultimately succeeded by abusing a **higher-privileged role's policy management capabilities** to directly modify the minting key's access policy — granting themselves signing authority through a legitimate-looking administrative action.

### 5. The Mint

```
TX 1: 100,000 USDC deposited → 50,000,000 USR minted
0xfe37f25efd67d0a4da4afe48509b258df48757b97810b28ce4c649658dc33743

TX 2: 100,000 USDC deposited → 30,000,000 USR minted
0x41b6b9376d174165cbd54ba576c8f6675ff966f17609a7b80d27d8652db1f18f
```

The contract had one job: verify a valid signature existed. It didn't validate economic rationality. It didn't check whether 100K USDC justifies 50M USR. The contract worked **exactly as designed**.

---

## The Exit

Eighty million USR is a lot of tokens to offload without destroying your own position. The attacker was methodical:

| Step | Action |
|------|--------|
| 1 | Convert raw USR → **wstUSR** (wrapped staked version, deeper liquidity) |
| 2 | Route wstUSR through **Curve, Uniswap, and other DEXes** into USDC/USDT |
| 3 | Swap stablecoins into **ETH** — the final destination |

**Attacker wallets:**

```
EOA 1: 0x04A288a7789DD6Ade935361a4fB1Ec5db513caEd
EOA 2: 0xb945ec1be1f42777f3aa7d683562800b4cdd3890
EOA 3: 0x9feeeaec113e6d2dcd5ac997d5358eee41836e5f

Consolidation wallet: 0x8ED8cF0C1c531C1b20848E78f1CB32fa5B99b81C
```

~**11,408 ETH (~$24.3M)** consolidated in a single wallet. No mixer. No Tornado Cash. No bridge hop. Just sitting there.

Return on investment for the attacker: **83x** on a $300K deposit.

---

## Collateral Damage: Morpho and the Auto-Supply Problem

The direct exploit damage was bad. What followed made it significantly worse.

### Phase 1 — The Public Allocator Trap

Morpho's **Public Allocator** allows curators to automatically route capital to high-utilization markets. Under normal conditions, this is an intelligent yield optimization.

During a live exploit against a hardcoded oracle, it becomes **an automatic credit line for anyone holding depegged collateral**.

Multiple curators — including Gauntlet, Re7 Labs, kpk, and 9summits — had automatic supply enabled into Resolv-related markets. Twenty minutes after the exploit began, at **2:41 AM UTC**, Gauntlet's allocations started flowing into the broken wstUSR/USDC market.

The oracles were hardcoded. They couldn't reprice. Borrowers began draining liquidity as fast as it arrived.

Gauntlet's auto-supply ran for **roughly 90 minutes** before it was noticed and disabled.

**Total USDC fed into broken markets by curators: ~$6.2 million — 96% from Gauntlet vaults.**

### Phase 2 — Force-Inject Attack

Once curators set supply caps to zero (the standard defensive move), a second, more deliberate attack followed.

By calling Morpho's `supply()` function with a vault's address as the beneficiary, anyone can **force a vault to accumulate market shares it never chose to hold**.

The attacker:
1. Flash-loaned a large share of the target vault's supply
2. Force-injected USDC liquidity into the wstUSR/USDC market
3. Deposited devalued wstUSR as collateral — still valued at $1 by the hardcoded oracle
4. Borrowed the freshly available USDC
5. Repaid the flash loan
6. Exited with the spread

> Morpho's own documentation explicitly warns that setting supply caps to zero does not prevent this class of attack.

### Full Exposure Map

| Protocol / Venue | Impact |
|-----------------|--------|
| Morpho (Gauntlet vaults) | ~$6M in drained USDC |
| Fluid (Arbitrum, Base, Ethereum, Plasma) | $11M+ bad debt (repaid) |
| Venus Protocol Flux | $31.6M USR debt (repaid) |
| Lista DAO | $8.4M of $8.6M repaid |
| Inverse Finance | 340,060 DOLA residual bad debt |
| Midas (mBASIS, mAPOLLO, mEDGE) | Precautionary withdrawals |
| Euler, Seamless, Re7, Apostro, Keyrock | Varying exposure |
| Stream Finance | ~$17M pre-exploit exposure, outcome uncertain |

---

## Response and Recovery

| Action | Status |
|--------|--------|
| Protocol paused | ✅ Within ~3 hours of first transaction |
| SERVICE_ROLE key revoked | ✅ |
| Compromised tokens burned/blacklisted | ✅ ~57% (46M of 80M USR) |
| wstUSR/stUSR in hacker wallets burned | ✅ 36.73M tokens (April 6th contract upgrade) |
| Pre-exploit USR holders compensated (1:1) | ✅ 98%+ processed |
| On-chain message to attacker (90% return offer) | Sent — no response |
| Attacker funds moved | ❌ Sitting untouched |
| Law enforcement engaged | ✅ Mandiant + ZeroShadow investigating |
| Insider involvement | ❌ No evidence found |

---

## Root Cause Summary

This was not a smart contract vulnerability. The contracts functioned exactly as written.

The attack surface was entirely **off-chain**:

```
Contractor's GitHub credential (third-party project)
        ↓
Access to Resolv's code repositories
        ↓
Malicious CI/CD workflow → cloud credential exfiltration
        ↓
Cloud infrastructure reconnaissance
        ↓
Privilege escalation via policy manipulation
        ↓
Signing authority over SERVICE_ROLE
        ↓
Unlimited USR minting — $25M exit
```

**Three compounding failures:**

1. **Single point of trust** — one EOA with unbounded authority and no multisig requirement
2. **No runtime anomaly detection** — three full exploit cycles completed before any public alert
3. **Supply chain blind spot** — contractor access at a third-party project was treated as out of scope

As Chainalysis noted: *as DeFi systems use more external services, privileged keys, and cloud infrastructure, the attack surface expands far beyond the blockchain itself.*

---

## What Would Have Prevented This

| Control | Would It Have Helped? |
|--------|----------------------|
| Multisig on SERVICE_ROLE | ✅ Yes — attacker couldn't have acted unilaterally |
| On-chain mint cap (e.g., max per block) | ✅ Yes — limits blast radius |
| Key rotation policy | ✅ Yes — reduces 2-year exposure window |
| CI/CD secrets scanning | ✅ Yes — catches exfiltration workflows |
| Cloud infrastructure access review | ✅ Yes — detects unauthorized reconnaissance |
| Real-time anomaly detection + auto-pause | ✅ Yes — QuillAudits estimated losses cut to ~$8M on TX 1 |
| Contractor access lifecycle management | ✅ Yes — root entry point closed |
| Oracle circuit breakers on lending markets | ✅ Partial — limits secondary damage |

---

*The code was reviewed 18 times. The infrastructure wasn't.*

---

---

## 🛡️ Prevent the Next One — ByteScan Security Services

> The Resolv Labs exploit is a case study in what on-chain audits don't cover.  
> The entry point was a CI/CD pipeline. The weapon was a cloud credential. The kill shot was a signing key with no guard rail.

**[ByteScan](https://bytescan.net)** is a Berlin-based cybersecurity research lab specializing in exactly this class of threat — the intersection of Web3 protocol security and the off-chain infrastructure that underpins it.

### What We Cover

#### 🔍 Smart Contract Auditing
Deep manual review of Solidity, Rust, and Move contracts. We go beyond automated tooling — tracing privilege escalation paths, economic attack vectors (oracle manipulation, donation attacks, flash loan abuse), and cross-contract interaction risks. Every finding is verified against deployed on-chain source before a severity label is assigned.

#### ☁️ Cloud & Infrastructure Security
The Resolv attack started in a CI/CD pipeline. We audit:
- GitHub Actions and CI/CD workflow configurations for secrets exfiltration risks
- Cloud IAM policies and privilege escalation paths (AWS, GCP, Azure)
- Key management practices — rotation policies, access scope, multisig requirements
- Contractor and third-party access lifecycle management

#### 🔑 Privileged Key & Signing Architecture Review
We assess the blast radius of every privileged key in your system:
- Who holds it, how it's stored, what it controls
- Whether a single compromise gives unlimited authority
- Multisig requirements and on-chain rate limiting as defense layers

#### 🚨 Security Monitoring & Incident Response Readiness
Real-time anomaly detection matters more than most protocols realize — the Resolv attacker completed **three full iterations** before the first public alert. We help you build:
- On-chain transaction monitoring with auto-pause capability
- Off-chain cloud and API access anomaly detection
- Incident response playbooks with clear escalation paths

#### 🧪 Penetration Testing & Red Team Exercises
Web, API, cloud, and protocol-level penetration testing. We simulate the full attack chain — not just the smart contract surface.

#### 📋 ISO 27001 Readiness Assessments
For protocols and DeFi teams operating under EU/UK regulatory frameworks, we provide structured gap analysis and readiness assessments toward ISO 27001 certification.

---

### Why ByteScan

- Independent security research lab — no conflicts of interest, no preferred outcomes
- Active bug bounty and CVE research background — we think like attackers
- Published CVE track record across multiple software ecosystems
- Deep DeFi-specific expertise: oracle attacks, Compound V2/Aave V2 fork patterns, supply chain risks
- Serving EU, UK, and US clients from Berlin

---

### Get in Touch

| | |
|--|--|
| 📧 Email | [audit@bytescan.net](mailto:audit@bytescan.net) |
| 🌐 Website | [bytescan.net](https://bytescan.net) |
| 🐦 Twitter/X | [@Bytescan_](https://twitter.com/Bytescan_) |

> **"The contracts were reviewed 18 times. The infrastructure wasn't.  
> Don't let your off-chain attack surface be the footnote in a post-mortem."**

---

*ByteScan — Security Research & Auditing. Berlin.*
