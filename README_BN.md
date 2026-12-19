![Software Reverse Engineering Studio](./assets/software-reverse-engineering-studio-banner.png)

<div align="center">

[![GitHub](https://img.shields.io/badge/GitHub-Repository-181717?logo=github)](https://github.com/TheMamunZx/software-reverse-engineering-studio)
[![Continuous Integration](https://github.com/TheMamunZx/software-reverse-engineering-studio/actions/workflows/ci.yml/badge.svg)](https://github.com/TheMamunZx/software-reverse-engineering-studio/actions/workflows/ci.yml)
[![Package Validation](https://github.com/TheMamunZx/software-reverse-engineering-studio/actions/workflows/package-validation.yml/badge.svg)](https://github.com/TheMamunZx/software-reverse-engineering-studio/actions/workflows/package-validation.yml)
[![Release](https://img.shields.io/badge/Release-v0.1.0--beta.1-blue.svg)](https://github.com/TheMamunZx/software-reverse-engineering-studio/releases)
[![License](https://img.shields.io/badge/License-Apache_2.0-green.svg)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude-Code-5A67D8)](https://claude.ai/code)
[![OpenCode](https://img.shields.io/badge/Open-Code-00A67E)](https://opencode.dev)

**অনুমোদিত সফটওয়্যারের আচরণ বিশ্লেষণ · পর্যবেক্ষণযোগ্য প্যাটার্ন নথিভুক্তকরণ · স্বাধীন ইমপ্লিমেন্টেশন তৈরি**

[English README](README.md) · [রিলিজ স্ট্যাটাস](#রিলিজ-স্ট্যাটাস-ও-সক্ষমতা) · [Quick Start](#quick-start) · [আর্কিটেকচার](#আর্কিটেকচার-ও-মনোরিপো-প্যাকেজ) · [ডকুমেন্টেশন](#গুরুত্বপূর্ণ-ফাইল-ও-ডকুমেন্টেশন) · [Changelog](CHANGELOG.md)

</div>

---

# Software Reverse Engineering Studio — বাংলা গাইড

যে সফটওয়্যার আপনার নিজের বা যা বিশ্লেষণের জন্য আপনার বৈধ অনুমতি রয়েছে, তার পর্যবেক্ষণযোগ্য আচরণ বিশ্লেষণ করুন, Evidence নথিভুক্ত করুন এবং সুরক্ষিত source code কপি বা access control বাইপাস না করেই স্বাধীন ইমপ্লিমেন্টেশন তৈরি করুন।

এই Repository-তে দুটি অংশ একসাথে রয়েছে:
1. একটি সম্পূর্ণ **TypeScript monorepo platform** (`v0.1.0-beta.1`) — যেখানে Core orchestration engine, normalized SQLite persistence, fail-closed authorization, `sre-studio` CLI, `sre-studio-mcp` stdio server এবং static analysis provider-সমূহ অন্তর্ভুক্ত।
2. একটি একক discoverable **Master Skill Pack** (`software-reverse-engineering-studio`) — যার `references/` ফোল্ডারে ৮টি internal specialist playbook রয়েছে।

---

## রিলিজ স্ট্যাটাস ও সক্ষমতা

> [!NOTE]
> **Release Classification: Beta (`v0.1.0-beta.1`)**
> SRE Studio বর্তমানে public Beta পর্যায়ে রয়েছে। Core engine, SQLite WAL persistence, fail-closed security, CLI, MCP stdio server এবং ৪টি report format সম্পূর্ণভাবে বাস্তবায়িত এবং ২৯টি test file-এ ৩০৬টি automated test দ্বারা যাচাইকৃত। `rizin`, `jadx`, `apktool`-এর মতো external disassembly/decompilation tool ব্যবহার করতে হলে সেগুলো আলাদাভাবে install করতে হবে; Windows-এ `aapt2` live যাচাই করা হয়েছে।

| সক্ষমতার ক্ষেত্র | অবস্থা | বিবরণ |
|---|---|---|
| **Core Orchestrator ও Sessions** | **বাস্তবায়িত** | Session lifecycle, targets, environments, evidence graph, foreign keys-সহ SQLite WAL persistence |
| **Fail-Closed Security** | **বাস্তবায়িত** | Strict boundary policy, empty-boundary rejection, path traversal প্রতিরোধ, symlink/junction resolution (`fs.realpathSync`), target SHA-256 allowlist |
| **MCP Server (`sre-studio-mcp`)** | **বাস্তবায়িত** | Draft 2020-12 JSON Schema validation-সহ ৮টি versioned JSON-RPC tool |
| **CLI (`sre-studio`)** | **বাস্তবায়িত** | `init`, `status`, `target`, `capabilities`, `analyze`, `evidence`, `report`, `doctor`, `provider`, `close` |
| **Multi-Format Reporting** | **বাস্তবায়িত** | Markdown, HTML, JSON এবং OASIS SARIF v2.1.0 report (১,০০০ finding-এ যাচাইকৃত) |
| **Native Binary Fallback** | **বাস্তবায়িত** | ELF, PE ও DEX header/section/string বিশ্লেষণের জন্য pure JS/TS parser |
| **Android Asset Analysis (`aapt2`)** | **বাস্তবায়িত ও লাইভ যাচাইকৃত** | Windows-এ live `aapt2.exe`-এর মাধ্যমে manifest, resources ও package তথ্য |
| **Binary Disassembly (`rizin` / `rabin2`)** | **External Tool নির্ভর** | Safe subprocess wrapper তৈরি আছে; আলাদাভাবে Rizin install করা প্রয়োজন |
| **Android Decompilation (`jadx` / `apktool`)** | **External Tool নির্ভর** | Safe subprocess wrapper তৈরি আছে; আলাদাভাবে JADX / Apktool install করা প্রয়োজন |

---

## আর্কিটেকচার ও মনোরিপো প্যাকেজ

```
software-reverse-engineering-studio/
├── packages/
│   ├── shared/                 # Domain types, errors, logger, ও JSON schemas (Draft 2020-12)
│   ├── core/                   # Investigation engine, sessions, evidence, SQLite, ও fail-closed auth
│   ├── mcp-server/             # ৮টি versioned tool-সহ MCP stdio server
│   ├── cli/                    # Interactive CLI (sre-studio)
│   ├── tsconfig/               # Shared TypeScript base configuration
│   └── providers/
│       ├── binary/             # Static binary provider (Rizin, rabin2)
│       └── android/            # Static Android provider (aapt2, apksigner, JADX, apktool)
├── .claude/skills/software-reverse-engineering-studio/
│   ├── SKILL.md                # একক discoverable master skill entry point
│   ├── references/             # ৮টি internal specialist playbook + INDEX.md
│   ├── scripts/                # Skill helper directory
│   ├── templates/              # Output templates
│   └── assets/                 # Skill assets
├── agent-configs/              # MCP configuration template (Claude Code, Codex CLI, Cursor)
├── docs/
│   ├── architecture/           # overview.md, ARCHITECTURE_PROPOSAL.md, CONSOLIDATION_MAP.md
│   ├── guides/                 # Setup, quick start, workflow, MCP, CLI, security, troubleshooting
│   └── reports/                # Milestone implementation ও release report (M4, M6, M7)
├── tests/fixtures/             # অনুমোদিত benign test fixture (sample.exe, sample.elf, sample.apk)
├── scripts/                    # Setup, fixture generation, benchmark, pack-audit.mjs, validate_pack.py
├── AGENTS.md                   # Agent operating guide
├── CHANGELOG.md                # Release history
├── CONTRIBUTING.md             # Contribution guidelines
├── README.md                   # সম্পূর্ণ ইংরেজি ডকুমেন্টেশন
└── skill-manifest.json         # Master skill ও module তালিকা
```

---

## Quick Start

### ১. CLI ও MCP Setup

#### Monorepo Build ও Test
```bash
# Windows automated setup
.\scripts\dev-setup.ps1

# অথবা ম্যানুয়াল setup ও যাচাইকরণ
git clone https://github.com/TheMamunZx/software-reverse-engineering-studio.git
cd software-reverse-engineering-studio
pnpm install
pnpm run build
pnpm run typecheck
pnpm run lint
pnpm run test
```

#### Interactive CLI (`sre-studio`) ব্যবহার
```bash
# নতুন investigation project তৈরি করুন
sre-studio init my-investigation --name "PE Sample Analysis" --scope "Authorized testing" --auth-type owner
cd my-investigation

# Target যুক্ত করুন
sre-studio target add ../tests/fixtures/sample-binaries/sample.exe --type binary

# স্ট্যাটাস দেখুন ও বিশ্লেষণ চালান
sre-studio status
sre-studio analyze binary.info

# Finding ও report বের করুন
sre-studio evidence summary
sre-studio report --format markdown --output report.md
```

#### MCP Server (`sre-studio-mcp`) সংযুক্ত করা
Stdio-তে MCP server চালু করুন:
```bash
node packages/mcp-server/dist/server.js
```

[`agent-configs/`](./agent-configs)-এ থাকা ready-to-use template ব্যবহার করে **Claude Code**, **Cursor** বা **Codex CLI**-এর সাথে সংযুক্ত করুন (বিস্তারিত: [MCP Client Integration Guide](docs/guides/mcp-configuration.md))।

### ২. Agent Skill Installation

একক discoverable master skill-টি আপনার target project-এ কপি করুন:
```bash
cp -r .claude/skills/software-reverse-engineering-studio /path/to/target/project/.claude/skills/
```

ব্যবহারের নিয়ম:
- **Claude Code**: `/software-reverse-engineering-studio`
- **OpenCode**: `@software-reverse-engineering-studio`
- **Codex CLI / Cursor**: [MCP Client Integration Guide](docs/guides/mcp-configuration.md) অনুসরণ করে `sre-studio-mcp` যুক্ত করুন।

প্রতিবার আলাদা আলাদা Specialist Module নির্বাচন করতে হবে না। প্রজেক্টের ফাইল, নির্দেশনা, Dependencies ও Tools পরীক্ষা করে Master Skill নিজেই প্রয়োজনীয় reference playbook (`references/` থেকে) নির্বাচন করবে।

---

## গুরুত্বপূর্ণ ফাইল ও ডকুমেন্টেশন

- [README.md](README.md) — সম্পূর্ণ ইংরেজি ডকুমেন্টেশন
- [Architecture Overview](docs/architecture/overview.md) · [Architecture Proposal](docs/architecture/ARCHITECTURE_PROPOSAL.md) · [Consolidation Map](docs/architecture/CONSOLIDATION_MAP.md)
- [Installation Guide](docs/guides/installation.md) · [Quick Start Guide](docs/guides/quick-start.md) · [Investigation Workflow](docs/guides/investigation-workflow.md)
- [CLI Reference](docs/guides/cli-reference.md) · [MCP Configuration](docs/guides/mcp-configuration.md) · [Provider Setup](docs/guides/provider-setup.md)
- [Security Model](docs/guides/security.md) · [Troubleshooting](docs/guides/troubleshooting.md)
- [Milestone Reports](docs/reports/MILESTONE_7_RELEASE_REPORT.md) ([M4](docs/reports/MILESTONE_4_IMPLEMENTATION_REPORT.md) · [M6](docs/reports/MILESTONE_6_IMPLEMENTATION_REPORT.md) · [M7](docs/reports/MILESTONE_7_RELEASE_REPORT.md))
- [SKILL.md](./.claude/skills/software-reverse-engineering-studio/SKILL.md) · [AGENTS.md](./AGENTS.md) · [CONTRIBUTING.md](./CONTRIBUTING.md) · [CHANGELOG.md](./CHANGELOG.md)
- [validate_pack.py](./scripts/validate_pack.py) · [pack-audit.mjs](./scripts/pack-audit.mjs) · [skill-manifest.json](./skill-manifest.json)

---

## গুরুত্বপূর্ণ নোট ও নিরাপত্তা

- এই Repository শুধুমাত্র অনুমোদিত সফটওয়্যার বিশ্লেষণ এবং স্বাধীন ইমপ্লিমেন্টেশনের জন্য। এটি কোনো legal advice বা system access authorization নয়।
- এই Repository নিজস্ব AI Model, API Key বা cloud runtime সরবরাহ করে না। বাইরের Provider, API Key, Tool (`rizin`, `jadx`, `apktool`, `aapt2`), Permission ও Dependency প্রয়োজন হলে সেগুলো আলাদাভাবে configure করতে হবে।
- Skill structure যাচাই করতে `python scripts/validate_pack.py` (Windows-এ `py scripts/validate_pack.py`) এবং package hygiene যাচাই করতে `node scripts/pack-audit.mjs` চালান।
- কোনো কাজ সত্যিই Build/Test/Generate না হলে Agent সেটি সম্পন্ন হয়েছে বলে দাবি করতে পারবে না।
