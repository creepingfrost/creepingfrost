<div align="center">

# h5n1.ps1 {nick name}

### Security Research · Threat Hunting · Open Source

I investigate how software fails, validate security findings, and build practical tools that make systems safer.

<p>
  <img src="https://img.shields.io/badge/Focus-Threat_Hunting-7c3aed?style=for-the-badge" alt="Threat Hunting" />
  <img src="https://img.shields.io/badge/Focus-Security_Research-2563eb?style=for-the-badge" alt="Security Research" />
  <img src="https://img.shields.io/badge/Focus-CTI-0f766e?style=for-the-badge" alt="Cyber Threat Intelligence" />
  <img src="https://img.shields.io/badge/Community-Open_Source-374151?style=for-the-badge" alt="Open Source" />
  <img src="https://img.shields.io/badge/Project-Private%20%7C%20Preparing%20for%20Open%20Source-6b7280?style=for-the-badge" alt="Private project preparing for open-source release" />
</p>

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/PowerShell-5391FE?style=flat-square&logo=powershell&logoColor=white" alt="PowerShell" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=222222" alt="JavaScript" />
  <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=222222" alt="Linux" />
  <img src="https://img.shields.io/badge/Windows-0078D4?style=flat-square&logo=windows&logoColor=white" alt="Windows" />
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git" />
</p>

<p>
  <img src="https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white" alt="Ollama" />
  <img src="https://img.shields.io/badge/ChatGPT-412991?style=flat-square&logo=openai&logoColor=white" alt="ChatGPT" />
  <img src="https://img.shields.io/badge/Qwen-AI%20Models-615EFF?style=flat-square" alt="Qwen" />
  <img src="https://img.shields.io/badge/pytest-Testing-0A9EDC?style=flat-square&logo=pytest&logoColor=white" alt="pytest" />
</p>

</div>

---

## About

My work sits at the intersection of **threat hunting, application security, and defensive engineering**.

I am interested in the details that are easy to overlook: weak trust boundaries, unsafe data flows, misleading security controls, exposed secrets, and vulnerabilities hidden behind apparently normal application behavior.

I value reproducible evidence over assumptions and useful fixes over noisy alerts.

## Current focus

| Area | What I work on |
|---|---|
| **Application Security** | Static analysis, source-code review, vulnerability triage, and secure design |
| **Threat Intelligence** | IOC analysis, evidence handling, enrichment, and MITRE ATT&CK knowledge |
| **Security Tooling** | Python and PowerShell utilities, repeatable workflows, and local-first analysis |
| **Open Source** | Reviewing projects, reproducing bugs, writing regression tests, and contributing focused fixes |
| **Responsible Disclosure** | Validating impact, respecting scope, and communicating findings clearly |

## Featured project

### 🧬 H5N1.Ps1

**Cyber Threat Intelligence & Repository Security Assessment**

H5N1.Ps1 is an independent, local-first research toolkit for analyzing public GitHub repositories and organizing security evidence.

> **Project status:** Currently private and being prepared for an open-source release.

- Deterministic analysis; no LLM or external AI API is required to make detection decisions.
- Public repository snapshots pinned to a specific commit.
- Bounded source scanning and defensive archive extraction.
- Heuristic SAST and limited Python AST data-flow analysis.
- Evidence validation kept separate from vulnerability confirmation.
- Human-reviewed severity and disclosure workflow.
- Structured findings intended to help developers understand and reproduce issues.

> **Research status:** Detection coverage is evolving. A candidate is not automatically a confirmed vulnerability, and a clean scan does not prove that a repository is secure. Findings require manual validation.

## Research principles

- 🔎 **Evidence first** — every meaningful finding should have a traceable reason.
- 🧪 **Reproducibility** — document how an issue was identified and how it can be verified.
- 🧭 **Scope matters** — test only systems where the activity is authorized.
- 🛡️ **Defensive by design** — inspect untrusted source code without executing it.
- ⚖️ **Honest confidence** — distinguish confirmed issues from likely or potential findings.
- 🔧 **Fix the cause** — prefer a precise remediation and regression test over a noisy alert.

## Toolbox

<p>
  <img src="https://img.shields.io/badge/Python-Analysis-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python analysis" />
  <img src="https://img.shields.io/badge/PowerShell-Automation-5391FE?style=flat-square&logo=powershell&logoColor=white" alt="PowerShell automation" />
  <img src="https://img.shields.io/badge/TypeScript-Development-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript development" />
  <img src="https://img.shields.io/badge/SQL-Data-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="SQL" />
  <img src="https://img.shields.io/badge/Git-Version_Control-F05032?style=flat-square&logo=git&logoColor=white" alt="Git" />
</p>

`Python` · `PowerShell` · `TypeScript` · `JavaScript` · `SQL` · `Git` · `Linux` · `Windows`

---

<div align="center">

### Build carefully. Verify everything. Share what you learn.

</div>

---

# Česká verze

## O mně

Věnuji se oblasti **threat huntingu, aplikační bezpečnosti a vývoji obranných nástrojů**.

Zajímá mě především to, co se snadno přehlédne: slabé hranice důvěry, nebezpečné datové toky, chybně navržené bezpečnostní kontroly, uniklá tajemství a zranitelnosti skryté v běžném chování aplikací.

Upřednostňuji ověřitelné důkazy před domněnkami a konkrétní opravy před množstvím falešných alertů.

## Na co se zaměřuji

- **Application Security:** statická analýza, code review, triage zranitelností a bezpečný návrh aplikací.
- **Threat Intelligence:** analýza IOC, práce s důkazy, enrichment a MITRE ATT&CK.
- **Vývoj nástrojů:** Python, PowerShell, automatizace a lokální analytické workflow.
- **Open source:** hledání chyb, reprodukce problémů, regresní testy a cílené opravy.
- **Responsible Disclosure:** ověřování dopadu, respektování rozsahu oprávnění a srozumitelná komunikace nálezů.

## Hlavní projekt – H5N1.Ps1

Nezávislý lokálně provozovaný nástroj pro Cyber Threat Intelligence a bezpečnostní analýzu veřejných GitHub repozitářů.

> **Stav projektu:** Projekt je aktuálně soukromý a připravuji ho na zveřejnění jako open source.

Projekt využívá deterministickou analýzu, bezpečné získávání snapshotů zdrojového kódu, heuristické SAST a omezenou Python AST analýzu datových toků.

Důležitý princip: **kandidátní nález není automaticky potvrzená zranitelnost**. Každý výsledek vyžaduje odpovídající validaci. Čistý scan není důkazem, že je software bezpečný.

## Principy

- 🔎 Důkazy místo domněnek.
- 🧪 Reprodukovatelnost místo nepodložených tvrzení.
- 🧭 Respektování autorizovaného rozsahu.
- 🛡️ Analýza nedůvěryhodného kódu bez jeho spouštění.
- ⚖️ Oddělení závažnosti, confidence a stavu validace.
- 🔧 Oprava skutečné příčiny a regresní test místo pouhého potlačení alertu.

<div align="center">

**Build real systems. Verify everything.**

</div>
