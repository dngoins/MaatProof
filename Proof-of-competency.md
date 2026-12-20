The [MaatProof deployment certificate model](README.md#research-perspective) offers a way to connect **human competency, AI governance and software deployment assurance**. This research proposal explores how deployment policies could use signed credentials as evidence of demonstrated competency.

## 1. The bigger idea: Proof of Competency

MaatProof asks:

> Can you prove why this software was authorized for deployment?

Your competency badge initiative adds another dimension:

> Can you prove that the person responsible for this action demonstrated the required competency?

Combining them creates something more interesting.

```mermaid
flowchart TD
    A["👤 Associate"] --> B["Training & Hands-on Assessment"]
    B --> C["🏅 Proof of Competency"]
    C --> D["Digitally Signed Badge"]

    E["🤖 AI Agent/Dev"] --> F["Code, Tests & Evidence"]
    F --> G["📜 MaatProof Certificate"]

    D --> H{"Enterprise Trust Decision"}
    G --> H
    I["Identity, Permissions & Governance"] --> H

    H -->|Requirements satisfied| J["✅ Authorized Deployment"]
    H -->|Requirements not satisfied| K["⛔ Hold & Remediate"]

    J --> L["Verifiable Audit Receipt"]
    K --> L

    P["Post-Quantum Signatures"] -.-> D
    P -.-> G

    style C fill:#d1fae5,stroke:#059669,color:#064e3b
    style G fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    style H fill:#fef3c7,stroke:#d97706,color:#78350f
    style J fill:#dcfce7,stroke:#16a34a,color:#14532d
    style K fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    style P fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
```

The important distinction is that each layer answers a different question.

| Trust layer | Question answered |
|---|---|
| Proof of Identity | Who are you? |
| Proof of Competency | What have you demonstrated you can do? |
| Proof of Authorization | What are you permitted to do? |
| Proof of Deploy | Why was this specific release authorized? |
| Cryptographic integrity | Can we authenticate these records and detect modification? |

**The opportunity is connecting these layers without confusing one for another.**

## 2. How this could work in an enterprise

Imagine an associate progressing through an AI competency program.

| Level | Digital badge | Demonstrated competency |
|---|---|---|
| 🟢 100 | AI Foundations | Responsible AI usage and data handling |
| 🔵 200 | AI Practitioner | Prompting, verification and productivity |
| 🟣 300 | AI Builder | Agents, MCP, skills and integrations |
| 🟠 400 | AI Engineer | Evaluations, governance and deployment |
| 🟡 500 | AI Architect | Enterprise architecture and oversight |

These are proposed levels, not existing certifications.

An associate earns an **AI Engineer** badge after successfully completing a practical assessment. The credential contains a unique identifier, issuer, competency, assessment version, issuance date, expiration and a private evidence reference.

Three months later, that associate attempts to deploy an AI agent.

The deployment process evaluates:

- Is the associate's credential authentic and current?
- Does the competency cover this operation?
- Is the associate authorized for this environment?
- Has the application passed its required evaluations?
- Has the appropriate owner approved the release?
- Does the MaatProof certificate validate for this exact artifact?

If all required conditions are satisfied, the deployment proceeds and a receipt is retained.

**The badge becomes machine-readable evidence of competency rather than simply a graphic on an employee profile.**

## 3. Where MaatProof fits

MaatProof already provides a conceptual foundation for this through its deployment certificate:

\[
C = \langle P,E,\pi,A\rangle
\]

| Component | Existing purpose | Proposed extension |
|---|---|---|
| **C** — Certificate | Conglomerate of evidence | Post Quantum Cryptographically signed evidence |
| **P** — Policy | Deployment requirements | Required human competencies |
| **E** — Evidence | Authenticated deployment evidence | Verified competency credentials |
| **π** — Proof | Machine-checkable reasoning | Confirmation that competency requirements were satisfied |
| **A** — Attestations | Validator agreement | Independent validation of the decision |

The existing [Python certificate checker](https://github.com/dngoins/MaatProof/blob/main/PYTHON/maatproof/certificate.py) evaluates policy validity, evidence authenticity, proof correctness and validator quorum.

That makes the competency credential a natural candidate for additional policy evidence.

However, MaatProof is currently a **research prototype**, not a production-ready credentialing platform. Its reference implementation uses HMAC-SHA256, and post-quantum signature adapters remain proposed enhancements.

The integration would require engineering work, but it does not require reinventing the entire architecture.

## 4. Do you actually need blockchain or NFTs?

**No. not a prerequisite.**

There are three reasonable architectural options.

| Approach | Feasibility | Recommendation |
|---|---|---|
| Conventional signed digital credentials | High | Implement first |
| Post-quantum signed credentials | High for research; interoperability needs validation | Prototype in parallel |
| Blockchain-based, nontransferable NFTs | Technically feasible but operationally complex | Explore only with a demonstrated need |

A competency credential should generally be nontransferable, revocable, renewable and privacy-preserving.

You can achieve those properties without a blockchain.

We should distinguish between **“you don't need blockchain”** and **“blockchain doesn't provide value.”** Those are two very different statements.

Blockchain could play an important role in the long-term vision of MaatProof and your competency badges. However, whether it is necessary depends on **what problem you are trying to solve and whom you are trying to establish trust between.**

### 1. What blockchain actually solves

Blockchain is particularly useful when multiple independent parties need to agree on a shared record without relying on a single controlling authority.

Consider two different scenarios.

#### Scenario A — Internal enterprise competency badges

```mermaid
flowchart TD
    A["Enterprise AI Center of Excellence"] --> B["Assessment & Certification"]
    B --> C["Digitally Signed Badge"]
    C --> D[("Enterprise Credential Registry")]
    D --> E["Microsoft Entra ID"]
    D --> F["MaatProof"]
    D --> G["Enterprise Applications"]

    style A fill:#1e3a5f,color:#fff
    style C fill:#d1fae5,color:#064e3b
    style D fill:#dbeafe,color:#1e3a8a
```

The enterprise already controls:

- Associate identities
- Training requirements
- Assessment criteria
- Credential issuance
- Application permissions
- Credential revocation

Participants in this ecosystem already trust the enterprise as the governing authority.

Introducing a blockchain does not eliminate that dependency. The enterprise still decides who earns a badge.

**You would be decentralizing the record without decentralizing the authority.**

#### Scenario B — An industry-wide competency ecosystem

```mermaid
flowchart TD
    A["Enterprise Issuer"] --> E
    B["Microsoft"] --> E
    C["Anthropic"] --> E
    D["Universities & Training Providers"] --> E

    E["Signed Competency Credentials"]
    E --> F[("Distributed Trust Registry")]

    F --> G["Associate's Digital Wallet"]
    F --> H["Independent Employers"]
    F --> I["MaatProof Validators"]
    F --> J["Auditors & Regulators"]

    style E fill:#d1fae5,color:#064e3b
    style F fill:#ede9fe,color:#4c1d95
    style G fill:#dbeafe,color:#1e3a8a
```

Now the situation changes.

No single company necessarily wants another company controlling the entire credential infrastructure.

Blockchain becomes more compelling because it could provide:

- Independent verification
- Shared credential status
- Distributed governance
- Tamper-evident issuance history
- Cross-organizational portability
- Reduced dependence on a single platform provider

**This is where I see a stronger argument for blockchain.**

### 2. A digitally signed badge already provides much of what you want

Suppose an associate earns an AI Engineering competency badge.

The underlying credential could conceptually look like this:

```json
{
  "credentialId": "EXAMPLE-AI-0001842",
  "issuer": "Example Enterprise AI Center of Excellence",
  "subject": "associate-opaque-identifier",
  "competency": "AI Agent Engineering",
  "level": 400,
  "assessmentVersion": "2.1",
  "issued": "2026-12-20",
  "expires": "2027-12-20",
  "evidenceReference": "private-evidence-reference",
  "signatureAlgorithm": "ML-DSA-65",
  "signature": "<digital-signature>"
}
```

*Illustrative structure, not a complete standards-compliant credential.*

This credential could be digitally signed using post-quantum cryptography without involving a blockchain.

An independent verifier with the trusted issuer's public key could authenticate the credential and detect modifications. A separate status service could establish whether it remains valid.

| Capability | Signed credential | Blockchain-backed credential |
|---|:---:|:---:|
| Unique identifier | ✅ | ✅ |
| Cryptographic authenticity | ✅ | ✅ |
| Tamper detection | ✅ | ✅ |
| Post-quantum signatures | ✅ | ✅* |
| Portable credential | ✅ | ✅ |
| Expiration | ✅ | ✅ |
| Revocation | ✅ | ✅ |
| Privacy-friendly storage | ✅ | Conditional |
| Distributed consensus | ❌ | ✅ |
| Shared independent history | Requires additional infrastructure | ✅ |
| Eliminate issuer trust | ❌ | ❌ |

\*The credential can use PQC, but that does not automatically make the underlying blockchain quantum-resistant.

The distinction is important:

> **Digital signatures establish authenticity. Blockchain establishes agreement about shared state and history.**

They solve different problems.

### 3. Why NFTs specifically introduce complications

NFTs were originally designed to represent unique digital assets and their ownership.

Competency represents something different.

**You can transfer ownership of an asset. You cannot transfer knowledge.**

Imagine an associate earns an advanced AI Engineering badge and then transfers it to another person's wallet.

The blockchain might accurately establish that the second person owns the token, but the second person did not demonstrate the competency.

That is fundamentally problematic.

#### What about Soulbound Tokens?

This is where your idea becomes more interesting.

A **Soulbound Token (SBT)** is a nontransferable token associated with a wallet or identity.

Relevant proposals include:

- [ERC-5192 — Minimal Soulbound NFTs](https://eips.ethereum.org/EIPS/eip-5192)
- [ERC-5484 — Consensual Soulbound Tokens](https://eips.ethereum.org/EIPS/eip-5484)

These are conceptually much closer to our competency badge vision.

| Traditional NFT | Soulbound competency token |
|---|---|
| Represents ownership | Represents achievement |
| Generally transferable | Nontransferable |
| May have monetary value | Represents demonstrated capability |
| Can be traded | Should not be traded |
| Asset-centric | Identity-centric |

However, nontransferability alone does not establish that the wallet holder is the person who completed the assessment. Identity binding, recovery and revocation still need to be addressed.

### 4. The enterprise problems blockchain introduces

#### A. Employee privacy

Consider what happens if someone's competency history becomes permanently visible on a public blockchain.

It could reveal:

- Employment relationships
- Professional qualifications
- Training history
- Credential expiration
- Credential revocation
- Career progression

Even pseudonymous records can sometimes be correlated with individuals.

An immutable public record can conflict with enterprise privacy, retention and correction requirements. Thus, one option to solve for this is a private enterprise blockchain.

#### B. Revocation and expiration

Competency is not permanent.

An associate may have been qualified to deploy AI agents in 2026 but might require reassessment in 2028 because technologies, regulations and policies have changed.

Blockchain can support revocation, but it typically records a subsequent status change rather than erasing the original issuance.

Every verifier still needs to evaluate current status.

#### C. Wallet and identity recovery

What happens when an associate:

- Loses their wallet?
- Changes devices?
- Leaves the company?
- Returns as a contractor?
- Has their credentials compromised?
- Changes employers?

These are solvable problems, but they introduce operational responsibilities that enterprise identity platforms already address.

#### D. Infrastructure complexity

A blockchain implementation can introduce additional dependencies:

- Smart contracts
- Wallet management
- Transaction fees
- Network availability
- Consensus and finality
- Contract upgrades
- Distributed governance
- Additional cryptographic migration requirements

Each dependency needs to deliver measurable business value.

#### E. Blockchain does not establish competence

This is perhaps the most important limitation.

```mermaid
flowchart LR
    A["Poor Assessment"] --> B["Incorrect Credential"]
    B --> C["Valid PQC Signature"]
    C --> D["Immutable Blockchain Record"]
    D --> E["Permanently Recorded Incorrect Claim"]

    style A fill:#fee2e2,color:#991b1b
    style B fill:#fee2e2,color:#991b1b
    style C fill:#dcfce7,color:#166534
    style D fill:#ede9fe,color:#4c1d95
    style E fill:#fecaca,color:#991b1b
```

You can have a mathematically authentic, immutable record of an inaccurate assessment.

Cryptography protects the integrity of the claim. It does not establish the truth of the claim.

### 5. There is another consideration: PQC and blockchain

This is particularly relevant to our research.

If you issue an ML-DSA-signed competency badge on a blockchain that uses conventional cryptography elsewhere, you have not necessarily created an end-to-end post-quantum system as it still relies on the traditonal ML-DSA-signed framework.

There are multiple independent layers.

| Layer | Purpose |
|---|---|
| Credential signature | Authenticate the badge issuer |
| Wallet authentication | Establish holder control |
| Transaction authorization | Authorize ledger changes |
| Blockchain consensus | Establish agreement over records |
| MaatProof attestations | Authenticate deployment decisions |
| Enterprise identity | Establish the responsible individual |

Each has its own cryptographic dependencies and migration requirements to support PQC.

A post-quantum credential is valuable independently of whether the blockchain has completed its own migration.

That is another reason to keep the credential architecture independent of the ledger.

### 6. What we could do for MaatProof

Rather than eliminate blockchain, design a **hybrid architecture**.

```mermaid
flowchart TD
    subgraph ENT["Enterprise — Private"]
        A["Associate Identity"]
        B["Competency Assessment"]
        C["Private Evidence Repository"]
        D["Credential Issuer"]
        A --> B
        B --> C
        B --> D
    end

    subgraph PQC["Cryptographic Trust Layer"]
        E["PQC-Signed Verifiable Credential"]
        F["Associate Credential Wallet"]
        D --> E
        E --> F
    end

    subgraph LED["Optional Distributed Ledger"]
        G["Credential Commitment"]
        H["Issuer Trust Registry"]
        I["Revocation Status"]
        J["Deployment Receipt Commitment"]
    end

    E -.-> G
    D -.-> H
    D -.-> I

    subgraph MAAT["MaatProof"]
        K["Credential Verifier"]
        L["Deployment Policy"]
        M["Artifact & Test Evidence"]
        N["Validator Attestations"]
        O["Proof-of-Deploy Certificate"]

        K --> L
        M --> L
        L --> N
        N --> O
    end

    F --> K
    G -.-> K
    H -.-> K
    I -.-> K
    O -.-> J

    style E fill:#d1fae5,color:#064e3b
    style O fill:#dbeafe,color:#1e3a8a
    style G fill:#ede9fe,color:#4c1d95
    style J fill:#ede9fe,color:#4c1d95
```

#### Keep private and off-chain

- Associate identity and personal information
- Assessment scores
- Training artifacts
- Detailed competency evidence
- Proprietary source code
- Internal deployment policies

#### Potentially record on-chain

- Privacy-preserving credential commitments
- Trusted issuer registrations
- Credential status information
- Deployment certificate commitments
- Validator attestations or their commitments
- Governance decisions

Even these records would require privacy review to prevent unintended correlation.

This provides an opportunity to benefit from distributed verification without publishing sensitive enterprise information.

### 7. When we would absolutely consider blockchain

Reconsider the blockchain requirement when the project reaches any of these scenarios.

| Business scenario | Blockchain justification |
|---|---|
| Internal employee training | Low |
| Internal AI access governance | Low |
| Contractor verification across companies | Moderate |
| Portable professional competency passport | Moderate to high |
| Independent certification authorities | High |
| Cross-enterprise AI deployment validation | High |
| Decentralized MaatProof validator network | High |
| Shared industry governance infrastructure | High |

These assessments assume participating organizations have a genuine need for distributed control rather than a mutually trusted registry.

### 8. The opportunity we could look into

Imagine a future in which an AI engineer carries a digital competency passport containing independently issued credentials.

```mermaid
flowchart LR
    A["Microsoft<br/>AI Certification"] --> W
    B["Anthropic<br/>Agent Engineering"] --> W
    C["Enterprise Issuer<br/>Applied Competency"] --> W
    D["University<br/>PQC Certification"] --> W

    W["Digital Competency Passport"]

    W --> V["Independent Verification"]
    V --> M["MaatProof"]
    M --> P["Policy-Governed Deployment"]

    style W fill:#ede9fe,color:#4c1d95
    style M fill:#dbeafe,color:#1e3a8a
    style P fill:#dcfce7,color:#166534
```

The individual retains portable evidence of achievement. Each employer independently determines which credentials it recognizes and which additional requirements apply.

Now extend this beyond humans to AI agents, with separate attestations for their evaluated capabilities, operating constraints and authorization.

You could eventually have:

- **Human competency credentials**
- **AI agent capability credentials**
- **Software artifact provenance**
- **Deployment authorization certificates**
- **A distributed verification network**

That is a much more ambitious industry proposition than an NFT-based learning management system.

---

### 9. AI recommendation

Do not necessarily abandon the blockchain or NFT research. In fact, explicitly include it in the research program.

Sequence it differently.

| Phase | Objective |
|---|---|
| **1** | Establish Proof of Competency |
| **2** | Implement digitally signed, portable credentials |
| **3** | Integrate competency verification with MaatProof |
| **4** | Introduce post-quantum signature support |
| **5** | Experiment with nontransferable tokens and distributed registries |
| **6** | Demonstrate cross-enterprise verification and governance |

The architectural principle to adopt could be:

> **Blockchain-optional, PQC-capable, identity-bound, independently verifiable and standards-based.**

That preserves the long-term vision without making an initial enterprise pilot depend on the most experimental parts of the technology.

**Build the trust protocol first. Then determine whether a blockchain is the best infrastructure on which to distribute that trust.**

Blockchain becomes more interesting when multiple independent organizations need to maintain a shared history without agreeing on a single registry operator.

A conventional credential registry is likely sufficient for an initial enterprise pilot.

#### Where PQC creates value

Post-quantum cryptography offers a research opportunity around the long-term integrity of credentials and deployment records.

There are already relevant standards:

- [NIST FIPS 204 — ML-DSA](https://csrc.nist.gov/pubs/fips/204/final)
- [W3C Verifiable Credentials 2.0](https://www.w3.org/TR/vc-data-model-2.0/)
- [1EdTech Open Badges 3.0](https://www.1edtech.org/standards/open-badges)

These provide useful building blocks, although they do not guarantee interoperability between post-quantum signatures and existing credential wallets.

Importantly, PQC protects the authenticity and integrity of signed information. **It does not establish whether someone actually deserves the badge.** That responsibility remains with the assessment and issuer.

## 5. Could this become an industry product?

**Yes — particularly as an enterprise AI governance product rather than another digital badging platform.**

The market already has solutions for individual pieces of the problem.

| Existing category | Examples | Primary purpose |
|---|---|---|
| Digital credentials | Credly, Accredible | Demonstrate achievements |
| Learning management | Cornerstone, Workday Learning | Manage training |
| Identity management | Microsoft Entra, Okta | Establish identity and access |
| Software provenance | Sigstore, SLSA | Establish software provenance |
| Deployment governance | GitHub environments, Azure DevOps approvals | Control releases |
| **Proposed framework** | **MaatProof + Proof of Competency** | **Connect assessed competency to verifiable operational decisions** |

We could investigate the intersection of these categories as the potential differentiator, rather than claim that no competing solution exists.

### Why industry could adopt it

- **AI is expanding who can build software.** Organizations need governance mechanisms for people who can create applications without traditional engineering backgrounds.
- **Training completion is weak evidence.** Enterprises need to distinguish attendance from demonstrated ability.
- **Audits are expensive.** Automatically connecting competency, authorization, evidence and deployment decisions could reduce manual investigation.
- **Contractor credentials are fragmented.** Portable, independently verifiable competency records could simplify onboarding.
- **Autonomous agents complicate accountability.** Organizations need to establish which human authorized an agent, under what authority and based on what evidence.

Financial services, insurance, automotive, healthcare and government are plausible early markets.

### Why it might fail

| Risk | Why it matters |
|---|---|
| Inconsistent assessments | A cryptographically authentic badge can still represent a poor assessment. |
| Issuer credibility | Other employers may not recognize our competency standards. |
| Employee privacy | Detailed competency records could become inappropriate employee surveillance. |
| Integration complexity | Enterprises already have identity, learning and deployment systems. |
| Excessive governance | Developers may resist controls that introduce unnecessary friction. |
| Cryptographic overengineering | Blockchain and PQC could add cost without sufficient immediate business value. |
| False confidence | A qualified person can still produce an unsafe application. |

The hardest problem is not cryptography. It is establishing a competency standard that multiple organizations trust.

## 6. Feasibility assessment

These are my qualitative engineering and product judgments, not measured market probabilities.

| Dimension | Assessment |
|---|---|
| Internal competency badge program | 🟢 Very high |
| Digitally signed credentials | 🟢 Very high |
| Integration with enterprise identity | 🟢 High |
| MaatProof sandbox integration | 🟢 High |
| Post-quantum signature prototype | 🟢 High |
| Production-grade deployment enforcement | 🟡 Moderate |
| Cross-enterprise credential portability | 🟡 Moderate |
| Industry-wide standard adoption | 🟠 Difficult |
| Commercial product potential | 🟢 Promising, unvalidated |

### What about AI Agents specifically Agent 365 Blueprints?

**Microsoft Agent 365 Blueprints could be the foundation for implementing AI Agent Capability Credentials with MaatProof.** In fact, Microsoft's architecture removes much of the identity infrastructure you would otherwise have to build yourself.


What is interesting is the distinction between **what an agent is authorized to do and what an agent has demonstrated it can reliably do.**

That distinction is where our research could add value.

### 1. How Microsoft Agent 365 Blueprints work today

According to Microsoft's [Agent 365 identity documentation](https://learn.microsoft.com/en-us/microsoft-agent-365/developer/identity), Agent 365 uses Microsoft Entra Agent ID to establish agent identities.

The architecture consists of:

| Microsoft component | Purpose |
|---|---|
| **Agent Identity Blueprint** | Defines an agent type, authentication configuration, declared permissions and publisher. |
| **Agent Identity** | Identifies an individual agent instance with its own permissions and lifecycle. |
| **Agent Sponsor** | Establishes human or organizational accountability. |
| **Agent 365 Registry** | Provides centralized agent inventory and governance visibility. |
| **Microsoft Entra ID** | Provides authentication, authorization and access controls. |

A single multi-instance blueprint can produce multiple independent agent identities.

```mermaid
flowchart TD
    BP["Microsoft Agent 365 Blueprint<br/>Financial Analysis Agent"]

    BP --> A["Agent Instance 001<br/>Corporate Finance"]
    BP --> B["Agent Instance 002<br/>Accounting"]
    BP --> C["Agent Instance 003<br/>Treasury"]

    A --> A1["Entra Agent ID<br/>Finance Permissions"]
    B --> B1["Entra Agent ID<br/>Accounting Permissions"]
    C --> C1["Entra Agent ID<br/>Treasury Permissions"]

    style BP fill:#0078d4,color:#fff
    style A fill:#dbeafe,color:#1e3a8a
    style B fill:#dbeafe,color:#1e3a8a
    style C fill:#dbeafe,color:#1e3a8a
```

Microsoft establishes the agent's identity and provides mechanisms to govern its access.

But consider the following questions:

- Has this agent demonstrated that it can accurately analyze financial documents?
- Has it demonstrated that it can recognize when human approval is required?
- Has it been evaluated for handling confidential information?
- Is its current configuration the same configuration that passed its evaluation?
- Has a material change invalidated its previous certification?

These are **capability assurance** questions rather than simply identity questions.

### 2. Introducing the Agent Capability Credential

We could propose a new artifact called an **Agent Capability Credential (ACC)**.

An ACC would be a digitally signed, independently verifiable statement that a particular agent configuration has demonstrated specific capabilities under defined evaluation conditions.

Think of the relationship this way:

| Human associates | AI agents |
|---|---|
| Employee identity | Microsoft Entra Agent ID |
| Job description | Agent blueprint and functional specification |
| Training | Agent development and configuration |
| Competency assessment | Agent evaluation suite |
| Competency badge | Agent Capability Credential |
| Manager | Agent sponsor |
| Access permissions | Agent permission grants |
| Recertification | Agent reevaluation |
| Performance review | Runtime monitoring |

This creates a common governance vocabulary for humans and AI agents.

### 3. Proposed architecture: Agent 365 + MaatProof

```mermaid
flowchart TD

    subgraph MS["Microsoft Agent 365 / Entra Agent ID"]
        BP["Agent Identity Blueprint"]
        AI["Agent Instance Identity"]
        SP["Human Sponsor"]
        REG["Agent Registry"]

        BP --> AI
        SP --> AI
        AI --> REG
    end

    subgraph EV["Agent Capability Assessment"]
        MODEL["Model & Configuration"]
        TOOLS["MCP Servers, Tools & Skills"]
        INST["Instructions & Guardrails"]
        TEST["Evaluation Suite"]

        MODEL --> TEST
        TOOLS --> TEST
        INST --> TEST
    end

    BP --> TEST

    subgraph TRUST["Proposed MaatProof Trust Layer"]
        ACC["Agent Capability Credential"]
        HC["Human Competency Credential"]
        POL["Enterprise Deployment Policy"]
        CHECK["MaatProof Certificate Checker"]
        CERT["Proof-of-Deploy Certificate"]

        ACC --> CHECK
        HC --> CHECK
        POL --> CHECK
        CHECK --> CERT
    end

    TEST -->|Passed evaluation| ACC
    AI --> CHECK
    SP --> HC

    CERT --> DEC{"Deployment Decision"}

    DEC -->|Approved| PROD["Production Deployment"]
    DEC -->|Rejected| HOLD["Hold / Reevaluate"]

    PROD --> MON["Agent 365 Observability"]
    MON -.->|Material change or drift| TEST

    style BP fill:#0078d4,color:#fff
    style AI fill:#0078d4,color:#fff
    style ACC fill:#7c3aed,color:#fff
    style HC fill:#7c3aed,color:#fff
    style CHECK fill:#164e63,color:#fff
    style CERT fill:#059669,color:#fff
    style PROD fill:#dcfce7,color:#166534
    style HOLD fill:#fee2e2,color:#991b1b
```

The purple credentials and MaatProof integration represent the proposed research extension, not native Microsoft functionality.

**Microsoft remains the identity and access authority. MaatProof becomes an additional evidence and assurance layer.**

### 4. Credentials should exist at two levels

This is arguably the most important architectural decision.

#### Level 1 — Blueprint capability certification

Certify an evaluated version of the agent design associated with the blueprint.

For example:

**Example blueprint: Financial Analysis Agent v2.4**

| Capability | Evaluation result |
|---|---|
| Financial document extraction | ✅ Passed |
| Financial calculations | ✅ Passed |
| Source citation | ✅ Passed |
| Confidential data handling | ✅ Passed |
| Human escalation | ✅ Passed |
| Autonomous payment execution | ❌ Not certified |

This credential would be associated with a specific version of the agent implementation, rather than merely its blueprint identifier.

#### Level 2 — Instance capability certification

Each instantiated agent may operate with different data sources, tools, permissions and business context.

```mermaid
flowchart TD
    BP["Financial Analysis Blueprint v2.4"]
    BC["Blueprint Capability Credential"]

    BP --> BC

    BC --> A["Finance Agent"]
    BC --> B["Treasury Agent"]
    BC --> C["Accounting Agent"]

    A --> AC["Certified<br/>Read-only Analysis"]
    B --> BC2["Certified<br/>Forecast Generation"]
    C --> CC["Reevaluation Required<br/>New ERP Connector"]

    style BP fill:#0078d4,color:#fff
    style BC fill:#7c3aed,color:#fff
    style AC fill:#dcfce7,color:#166534
    style BC2 fill:#dcfce7,color:#166534
    style CC fill:#fef3c7,color:#92400e
```

The blueprint provides reusable evaluation evidence.

The instance requires verification that its actual operating environment remains within the evaluated boundaries.

An instance should not automatically inherit certification for capabilities that were never tested.

### 5. What an Agent Capability Credential could look like

Here is an illustrative credential associated with an Agent 365 Blueprint.

```json
{
  "type": "AgentCapabilityCredential",
  "credentialId": "ACC-EXAMPLE-000142",
  "issuer": "Example Enterprise AI Center of Excellence",

  "subject": {
    "tenantId": "<entra-tenant-id>",
    "agentBlueprintAppId": "<blueprint-app-id>",
    "agentIdentityId": "<agent-object-id>",
    "agentName": "Financial Analysis Agent"
  },

  "evaluatedConfiguration": {
    "releaseVersion": "2.4.0",
    "artifactDigest": "<artifact-digest>",
    "modelVersion": "<model-version>",
    "instructionsDigest": "<instructions-digest>",
    "toolManifestDigest": "<tool-manifest-digest>"
  },

  "certifiedCapabilities": [
    "financial-document-analysis",
    "financial-calculations",
    "source-citation",
    "confidential-data-handling"
  ],

  "restrictions": [
    "read-only",
    "no-payment-execution",
    "human-approval-required-for-export"
  ],

  "evaluation": {
    "suite": "Example-Financial-Agent-Evaluation",
    "version": "3.1",
    "result": "passed",
    "evidenceReference": "<private-evidence-reference>"
  },

  "issued": "2026-12-20",
  "expires": "2027-03-20",
  "signatureAlgorithm": "ML-DSA-65",
  "signature": "<issuer-signature>"
}
```

This is a proposed external credential schema, not a Microsoft Graph resource or authentication token.

The credential would live in a separate trusted registry, indexed by the Microsoft blueprint and agent identity identifiers.

### 6. The real innovation: dynamic recertification

Unlike humans, AI agents can have their capabilities materially altered in seconds.

Consider an agent that has passed an evaluation and received its credential.

The following day, a developer modifies its system instructions.

Should it still be certified?

**Not automatically.**

| Agent change | Proposed certification response |
|---|---|
| Display name change | Retain certification |
| Sponsor change | Review accountability |
| Model version change | Reevaluate affected capabilities |
| System instruction change | Reevaluate affected behavior |
| New MCP server | Evaluate new tool interactions |
| Additional write permissions | Require authorization and capability review |
| New enterprise data source | Reevaluate data handling |
| Guardrail configuration change | Reevaluate relevant controls |
| Credential expiration | Require renewal |
| Significant observed degradation | Suspend affected certification pending review |

This creates a lifecycle of continuous capability assurance.

```mermaid
flowchart LR
    A["Agent Blueprint"] --> B["Evaluate"]
    B --> C["Certify"]
    C --> D["Deploy"]
    D --> E["Observe"]
    E --> F{"Material Change?"}
    F -->|No| D
    F -->|Yes| G["Suspend Affected Credential"]
    G --> B

    style C fill:#7c3aed,color:#fff
    style D fill:#059669,color:#fff
    style E fill:#0078d4,color:#fff
    style G fill:#fee2e2,color:#991b1b
```

Agent 365's observability capabilities could supply some of the signals for this lifecycle. Additional configuration tracking and custom evaluation orchestration would still be required.

### 7. Combining human and agent competency

This is where your original associate badge concept becomes particularly compelling.

Imagine an associate creates an AI agent capable of processing warranty claims.

There are now three distinct proofs.

```mermaid
flowchart TD
    H["👤 Associate<br/>AI Engineer"]
    A["🤖 Warranty Claims Agent"]
    S["📦 Deployment Artifact"]

    H --> HC["Proof of Human Competency"]
    A --> AC["Proof of Agent Capability"]
    S --> DC["Proof of Artifact Integrity"]

    HC --> MP["MaatProof"]
    AC --> MP
    DC --> MP
    P["Enterprise Policy"] --> MP

    MP --> POD["Proof of Deploy"]
    POD --> RESULT["Authorized Agent Deployment"]

    style HC fill:#dbeafe,color:#1e3a8a
    style AC fill:#ede9fe,color:#4c1d95
    style DC fill:#fef3c7,color:#92400e
    style MP fill:#172554,color:#fff
    style POD fill:#059669,color:#fff
```

An illustrative deployment policy could require:

| Requirement | Status |
|---|---|
| Developer holds current AI Engineering badge | ✅ |
| Agent has a registered Entra identity | ✅ |
| Agent has an accountable sponsor | ✅ |
| Agent has passed warranty processing evaluations | ✅ |
| Agent configuration matches the evaluated release | ✅ |
| Requested permissions are within approved boundaries | ✅ |
| Required business owner approval exists | ✅ |
| MaatProof certificate validates | ✅ |

A failed mandatory requirement would prevent deployment under the proposed policy.

This would provide a much richer audit record than knowing simply who deployed the agent.

### 8. Where this integrates into the Microsoft ecosystem

| Microsoft technology | Proposed responsibility |
|---|---|
| **Agent 365 Blueprints** | Agent definition and identity foundation |
| **Microsoft Entra Agent ID** | Individual agent authentication and authorization |
| **Agent 365 Registry** | Agent discovery and inventory |
| **Microsoft Foundry Evaluations** | Capability and quality assessments |
| **Microsoft Purview** | Data governance and compliance |
| **Microsoft Defender** | Security monitoring |
| **Agent 365 Observability** | Runtime activity and behavioral signals |
| **GitHub Actions / Azure DevOps** | Deployment enforcement |
| **MaatProof** | Independent verification and deployment evidence |
| **PQC Credential Issuer** | Long-term credential authenticity |

The initial enforcement point I would choose is the deployment pipeline.

We should **not** assume that Microsoft Entra Conditional Access or Agent 365 currently supports arbitrary external capability credentials as native policy conditions. A custom verifier and deployment gate would provide that integration initially.

Runtime enforcement could subsequently be implemented through controlled tool gateways or application-level authorization services.

### 9. Why this could become an industry opportunity

Microsoft is establishing infrastructure for managing AI agents as enterprise identities.

Your proposed framework could establish infrastructure for managing AI agents as **evaluated, credentialed enterprise participants**.

There is a meaningful distinction.

| Question | Responsible layer |
|---|---|
| Who is this agent? | Entra Agent ID |
| Who created this kind of agent? | Agent Blueprint / Verified Publisher |
| Who is accountable for it? | Agent Sponsor |
| What resources can it access? | Entra permissions |
| What has it demonstrated it can do? | Agent Capability Credential |
| Which configuration was evaluated? | Signed evaluation evidence |
| Why was it allowed into production? | MaatProof |
| Is it still operating as expected? | Observability and continuous evaluation |

The industry opportunity would be to make the capability credential independent of any particular agent platform.

A credential issued for a Microsoft-based agent could follow the same assurance model as a credential issued for an AWS Bedrock, Google Vertex AI, Salesforce Agentforce or custom agent, while retaining platform-specific identity bindings.

That would require common evaluation standards and independent issuer governance, but it is a credible direction for research.

### 10. AI recommendation for the research project

Expand MaatProof into four research areas:

| Research component | Proposed name |
|---|---|
| Human competency verification | **Proof of Competency — PoC** |
| AI agent capability verification | **Proof of Capability — PoCap** |
| Software deployment verification | **Proof of Deploy — PoD** |
| Human and agent accountability | **Proof of Accountability — PoA** |

The first experiment should be relatively narrow:

1. Register an Agent 365 Blueprint.
2. Create two individual agent identities from that blueprint.
3. Evaluate a specific agent implementation against a defined business capability.
4. Issue signed capability credentials.
5. Integrate the credential verifier into MaatProof.
6. Modify one instance's tool configuration.
7. Demonstrate that one instance remains eligible while the modified instance requires reevaluation.
8. Produce independently verifiable deployment decision receipts for both.

That would demonstrate the concept without requiring blockchain, production permissions or modifications to Microsoft's identity platform.

---

#### The central thesis

Microsoft Agent 365 provides a valuable foundation for **agent identity and governance**. Your research could complement it with **verifiable agent capability assurance**.

The distinction we could build the research around is:

> **An agent should not be trusted to perform a task merely because it has been granted permission to perform it. It should also have demonstrated the capability to perform that task under the conditions in which it will operate.**

That is the intersection of your competency badge initiative, Microsoft's Agent 365 Blueprints, post-quantum credentials and MaatProof.

### Microsoft references

- [Microsoft Agent 365 — Agent Identity](https://learn.microsoft.com/en-us/microsoft-agent-365/developer/identity)
- [Microsoft Agent 365 — Setup Agent Blueprint](https://learn.microsoft.com/en-us/microsoft-agent-365/developer/registration)
- [Microsoft Entra — Agent Identity Blueprints](https://learn.microsoft.com/en-us/entra/agent-id/agent-blueprint)
- [Microsoft Agent 365 — Governance and Observability](https://learn.microsoft.com/en-us/microsoft-agent-365/)
- [MaatProof — Proof of Deploy](https://github.com/dngoins/MaatProof)

## 7. What we could build first with parallel workstreams

### Spec naming convention

Name each competency spec `{proposed-name}-{badge-name}-spec.md`, using lowercase kebab case. Use `poc` for human Proof of Competency specs and `pocap` for AI-agent Proof of Capability specs, followed by a concise badge or use-case name. Examples: [`poc-prompting-foundations-spec.md`](specs/poc-prompting-foundations-spec.md) and `pocap-ai-agent-deployment-spec.md`.

| Workstream | First 30 days | Days 31–60 | Days 61–90 |
|---|---|---|---|
| **Enterprise competency pilot** | Define badges and rubrics | Run workshops and assessments | Evaluate outcomes |
| **MaatProof** | Define credential evidence model | Integrate sandbox deployment checks | Demonstrate replayable decisions |
| **PQC research** | Establish conventional baseline | Prototype ML-DSA signing | Compare performance and interoperability |

The most compelling demonstration would be two associates attempting to deploy the same application.

| Scenario | Expected decision |
|---|---|
| Qualified associate, valid evidence, authorized target | ✅ Allow |
| Associate without required competency | ⛔ Hold |
| Associate with expired credential | ⛔ Hold |
| Qualified associate, failed application evaluations | ⛔ Hold |
| Qualified associate, unauthorized production target | ⛔ Hold |

Then have an independent reviewer reconstruct exactly why each decision occurred without accessing private training records.

That demonstration would establish substantially more business value than simply minting a quantum-resistant badge.

---

## 8. AI strategic recommendation

Give the broader research initiative a working name:

# MaatProof — Proof of Competency

*Verifiable competence for the age of autonomous software.*

Position it around three complementary concepts:

- **Proof of Competency:** Verify demonstrated human capabilities.
- **Proof of Deploy:** Verify software deployment decisions.
- **Proof of Accountability:** Preserve the relationship between the responsible human, autonomous agent, organizational authority and resulting action.

The third concept is a proposed extension, not an existing repository capability.

Start with an enterprise pilot. Use existing credential standards as the foundation, MaatProof to test deployment verification, and PQC to explore long-term credential integrity.

The commercial opportunity is not selling quantum-resistant digital badges. It is helping enterprises answer a question that becomes increasingly important as AI takes on more responsibility:

> **Can you independently verify that the right person, with the right demonstrated skills, authorized the right AI system to perform the right action under the right policy?**