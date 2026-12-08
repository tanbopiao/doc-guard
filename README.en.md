# Doc Guard (校雠) · Engineering Documentation Review Engine

An intelligent review engine for engineering documents and materials: it runs compliance checks and risk probes on uploaded documents, and outputs verifiable self-test evidence. Previously used for the "Engineering Documentation Guard" entry in a youth innovation competition (创青春).

[中文](README.md) | English

## Directory Structure

```
doc_guard/
├── agent_docs.py        # Review agent
├── policy_docs.py       # Review policies
├── run_selftest_docs.py # Self-test entry point
└── results/             # Self-test and gate-probe evidence (JSON)
```

## Quick Start

```bash
python run_selftest_docs.py
```

Requires: Python 3.10+.

## Design Notes

- Policies and the agent are separated, so review rules are configurable;
- Every self-test and probe result is written to `results/` as evidence — reviewable and replayable.

## License

The code is open-sourced under the MIT license.

## Skill Packaging

The repository root ships with a `SKILL.md` (Agent Skills format): a name/description front matter plus usage and output notes, ready to plug into any agent runtime that supports skills.

<!-- PORTAL:START (auto portal links, do not remove) -->

---

<p align="center">
  🌐 <a href="https://www.huodouai.com">Huodou Cloud AIOS · Official Site</a> ｜
  🧩 <a href="https://www.modelscope.cn/profile/zongyuanroot">ModelScope · Profile</a> ｜
  🧭 <a href="https://github.com/tanbopiao#start-here--从这里开始">More works · Portal</a>
</p>

<p align="center"><sub>Portal links auto-appended · append-only · Powered by YUANSHU</sub></p>
<!-- PORTAL:END -->
